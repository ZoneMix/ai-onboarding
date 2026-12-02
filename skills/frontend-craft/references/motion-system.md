# Motion system and animation architecture

Design UI motion to orient the user without slowing them down. Prefer short, non-spring, decelerating CSS transitions driven by semantic attributes (`data-state="open"`) and shared custom properties.

## Timing, easing, and distance tokens

Define all motion values in one dedicated stylesheet (`motion.css`) and forbid literal durations anywhere else in CSS or component code.

```css
:root {
  /* Three non-spring tiers */
  --motion-duration-fast: 120ms;    /* Paint-only: hover, color, border, opacity fade */
  --motion-duration-base: 160ms;    /* Small floating chrome: menus, popovers, toasts, docked panels */
  --motion-duration-slow: 200ms;    /* Large geometry: dialogs, drawers, disclosures */
  --motion-duration-shimmer: 1500ms; /* Indefinite skeleton sheen (hidden under reduced motion) */

  /* Asymmetric easing: fast start + clean settle on enter; accelerate away on exit */
  --motion-ease: cubic-bezier(0.32, 0.72, 0, 1);
  --motion-ease-exit: cubic-bezier(0.4, 0, 1, 1);

  /* Tokenized travel distances so reduced-motion zeroes them in one place */
  --motion-lift: 4px;         /* Popovers, dropdowns, tooltips */
  --motion-rise: 8px;         /* Dialogs, toasts */
  --motion-slide: 12px;       /* Sub-view transitions */
  --motion-panel-slide: 100%; /* Slide-over drawers */
  --motion-scale-from: 0.98;  /* Subtle dialog/popover scale-in */

  /* Anti-flicker delay before showing pending indicators (NOT collapsed by reduced motion) */
  --motion-delay-pending: 150ms;
}
```

### Default Tailwind / utility transitions

Point framework default transition tokens at the same system so every bare `transition-colors` or `transition-opacity` follows your timing and reduced-motion rules automatically:

```css
@theme {
  --default-transition-duration: var(--motion-duration-fast);
  --default-transition-timing-function: var(--motion-ease);
}
```

## Reduced motion: collapse to `1ms`, never `0s`

Under `@media (prefers-reduced-motion: reduce)`, collapse durations to `1ms` (not `0s`), zero every travel distance, reset scale to `1`, stop infinite animations, and disable smooth scrolling.

```css
@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-duration-fast: 1ms;
    --motion-duration-base: 1ms;
    --motion-duration-slow: 1ms;
    --motion-lift: 0px;
    --motion-rise: 0px;
    --motion-slide: 0px;
    --motion-panel-slide: 0px;
    --motion-scale-from: 1;
    /* Keep --motion-delay-pending at 150ms: suppressing flicker is not motion. */
  }

  /* Safety net for third-party keyframes; never blanket transition-duration on `*` */
  *, *::before, *::after {
    animation-duration: var(--motion-duration-fast) !important;
    animation-iteration-count: 1 !important;
    scroll-behavior: auto !important;
  }
}
```

Why `1ms` instead of `0s`:
- With `0s`, browsers skip running the transition altogether, so `transition-behavior: allow-discrete` does not defer `display: none` properly and JavaScript `transitionend` listeners never fire.
- `1ms` finishes inside a single animation frame (imperceptible) while keeping every state machine and JS listener intact.
- Never blanket `transition-duration` across `*`, because default `transition-property: all` can inadvertently animate unrelated layout changes.
- Keep JS exit timers synchronized by exporting matching constants (`MOTION_DURATION_BASE_MS`, `MOTION_DURATION_SLOW_MS`, `MOTION_DURATION_REDUCED_MS = 1`) and reading `window.matchMedia("(prefers-reduced-motion: reduce)").matches` dynamically at call time (the OS preference can toggle mid-session).

## Kept-mounted overlays (`@starting-style` + `allow-discrete`)

For overlays driven by `data-state="open"` / `"closed"` (popovers, menus, dialogs, drawers, scrims, toasts), use modern CSS discrete transitions so BOTH enter and exit animate smoothly with zero JavaScript animation libraries.

Keep these rules **unlayered** so they beat utility display classes:

```css
.motion-overlay {
  --motion-display: block;
  display: none;
  opacity: 0;
  transition:
    opacity var(--motion-duration-base) var(--motion-ease-exit),
    transform var(--motion-duration-base) var(--motion-ease-exit),
    display var(--motion-duration-base) allow-discrete,
    overlay var(--motion-duration-base) allow-discrete;
}

.motion-overlay[data-state="open"] {
  display: var(--motion-display);
  opacity: 1;
  transform: none;
  transition:
    opacity var(--motion-duration-base) var(--motion-ease),
    transform var(--motion-duration-base) var(--motion-ease),
    display var(--motion-duration-base) allow-discrete,
    overlay var(--motion-duration-base) allow-discrete;

  @starting-style {
    opacity: 0;
  }
}
```

### Critical overlay pitfalls to avoid

1. **Redeclare `--motion-display: block` on `.motion-overlay` itself**: custom properties inherit! If a scrim sets `--motion-display: grid` to center a dialog, a child dialog using `.motion-overlay` will inherit `grid` unless `.motion-overlay` resets `--motion-display: block` on every instance. Provide explicit display modifiers (`.motion-display-flex`, `.motion-display-grid`, `.motion-display-inline-flex`) for overlays that lay out children as flex or grid.
2. **Always pair modifiers with the base `.motion-overlay` class**: modifiers (`.motion-pop`, `.motion-dialog`, `.motion-scrim`, `.motion-panel-right`, `.motion-toast`) only configure transform and duration. Without `.motion-overlay`, exit transitions silently break. Enforce this pairing in `motion-drift.test.ts`.
3. **Repeat the closed transform inside `@starting-style`**: when `[data-state="open"]` resets `transform: none`, put the starting `translateY` / `scale` inside `@starting-style` so enter motion starts from the same offset exit returns to.
4. **Mount-only vs kept-mounted**: use `@keyframes` entry animations (`fade-in`, `dialog-in`, `drawer-in`) strictly for nodes that mount once and unmount without an exit transition. Use `.motion-overlay` + `data-state` (optionally with `usePresence`) whenever exit animation matters.

Example modifiers:
- **`.motion-pop` (menus/popovers)**: `transform: translateY(calc(-1 * var(--motion-lift))) scale(var(--motion-scale-from));` at `--motion-duration-base`.
- **`.motion-dialog` (centered modals)**: `transform: translateY(var(--motion-rise)) scale(var(--motion-scale-from));` at `--motion-duration-slow`.
- **`.motion-panel-right` (slide-over sheets)**: `transform: translateX(var(--motion-panel-slide));` at `--motion-duration-slow`.
- **`.motion-scrim`**: opacity only at `--motion-duration-slow`, zero transform.

## Intrinsic-height disclosures (`0fr -> 1fr`)

Never animate `max-height` (creates sluggish easing and clips tall content). Animate CSS Grid track sizing from `0fr` to `1fr`, and delay `visibility` asymmetrically so collapsed focusable controls leave the tab order and accessibility tree (WCAG 2.4.3 and 2.4.7):

```css
.motion-disclosure {
  display: grid;
  grid-template-rows: 0fr;
  opacity: 0;
  visibility: hidden;
  transition:
    grid-template-rows var(--motion-duration-slow) var(--motion-ease-exit),
    opacity var(--motion-duration-fast) var(--motion-ease-exit),
    visibility 0s linear var(--motion-duration-slow);
}

.motion-disclosure > * {
  overflow: hidden;
  min-height: 0;
}

.motion-disclosure[data-state="open"] {
  grid-template-rows: 1fr;
  opacity: 1;
  visibility: visible;
  transition:
    grid-template-rows var(--motion-duration-slow) var(--motion-ease),
    opacity var(--motion-duration-base) var(--motion-ease),
    visibility 0s linear 0s;
}
```

### Handling flex/grid gap on closed disclosures

A closed `0fr` grid still occupies a slot in a parent flex/grid container, so the parent's `gap` adds phantom whitespace. Cancel it with a negative margin matching the parent gap (`--motion-collapse-gap`) that animates back to `0` when `[data-state="open"]`. Apply the same pattern horizontally (`grid-template-columns: 0fr -> 1fr` + negative `margin-inline-start`) for collapsing sidebar labels.

## Sticky docked side panels without text reflow

When animating a docked column open/closed beside scrolling content:

- Animate `width` on the outer sticky shell from `0` to `var(--side-panel-width)` with **`overflow: clip`** (never `overflow: hidden`, which turns the element into a scroll container and breaks `position: sticky`).
- Give the inner `.side-panel__content` a fixed `width: var(--side-panel-width); max-width: 100vw;` and fade its opacity with `--motion-duration-fast`. Because the inner box keeps its full width while the outer shell clips it, prose inside never rewraps mid-animation.
- Toggle `visibility` asymmetrically (immediate on open, delayed by `--motion-duration-base` on close) so closed panels stay mounted without polluting keyboard focus.

## Progress, skeletons, and print

- **Pending route progress bar**: reveal only after `--motion-delay-pending` (`150ms`) so fast navigations stay silent. Creep smoothly toward `scaleX(0.9)` without overshooting, then snap to `scaleX(1)` and fade out on arrival.
- **Skeletons**: render a `--surface-raised` block with a composited pseudo-element sheen (`translate: -100% 0` -> `100% 0`). Under `prefers-reduced-motion: reduce`, set `.skeleton::after { display: none; }` so the static shape alone communicates loading.
- **Travelling tab indicator**: treat a sliding underline (`translateX` + `scaleX`) as progressive enhancement over a standard active border; hide the static border only when the indicator is measured and active.
- **Print kill-switch**: inside `@media print`, disable transitions and animations (`transition: none !important; animation: none !important;`) so PDF captures never freeze half-faded overlays or mid-sweep shimmers.
