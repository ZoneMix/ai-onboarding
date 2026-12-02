# Components, interaction patterns, and UI copy

## Shape declares function

Keep visual silhouettes strictly mapped to behavior so users recognize interactive vs informational elements at a glance without hovering:

| Category | Shape and edge | Examples |
| --- | --- | --- |
| Interactive control | `0.375rem` rounded rectangle, explicit `1px` border | Buttons, inputs, selects, filter toggles, segmented controls |
| Informational token | Borderless `9999px` full pill, tinted fill | Status badges, counts, tags, chips |
| Repeated-row category | `8px` rounded-square swatch (`currentColor`) + plain word | Severity or priority inside dense table rows |
| Metadata | Plain text, space-separated (`column-gap`) | Owner, timestamp, count, secondary facts |

### Repeated-row swatches vs single pills

In dense tables or lists with 20+ rows, filled pill badges on every row turn the screen into visual confetti. Reserve filled pills for single-item headers or detail cards; inside repeated table rows, render a `.severity-label` (inline-flex text with an `8px` square `::before` swatch using `currentColor`) so hue, shape, and word reinforce each other quietly.

## Button hierarchy and states

Define one canonical button set (`.btn`, `.btn-sm`, `.btn-lg`, `.btn-icon`) with `min-height` rather than fixed `height` so wrapped labels never clip:

- **One `.btn-primary` per view**: the single highest-priority action. Uses `--primary-solid` fill, `--primary-foreground` text, `--primary-700` border.
- **Solid muted disabled primary (never `opacity: 0.5`)**: half-opacity blue reads like an enabled pastel button on white. Override `.btn-primary:disabled` to `opacity: 1` with solid `--primary-disabled-bg` and `--primary-disabled-fg` tokens.
- **Separate destructive triggers from destructive confirms**:
  - `.btn-danger-quiet` (trigger on page/toolbar): looks like `.btn-secondary` with `--tone-danger-text`; only shows `--tone-danger-bg` on hover. Prevents bright red noise in normal workflows.
  - `.btn-danger` (confirm inside a confirmation dialog only): solid `--danger-solid` fill with `#ffffff` label.
- **Touch targets on compact icon buttons**: desktop `.btn-icon` stays compact (`28px` to `32px`), while `@media (pointer: coarse)` adds a centered `::after` pseudo-element sized `max(100%, 44px)` so touch users hit WCAG 2.5.5 without bloating visual chrome.
- **Responsive control heights**: increase `--control-h-sm` and `--control-h` under `@media (width < 40rem)` so mobile buttons preserve comfortable tap height (`36px` to `44px`).

## Form controls, toggles, and selection

- **Inputs and selects share one metric**: `.input` and `.select` share identical padding, font size, radius, `--field-bg`, and `--field-border` (`>= 3:1` contrast). Replace native select arrows with `appearance: none` and an absolutely positioned chevron sibling whose disabled opacity tracks `.select:disabled + .select-chevron`.
- **Thin, crisp focus indicators**: avoid wide 3px to 4px fuzzy focus halos in dense tools. Use a global `:focus-visible { outline: 1px solid var(--ring); outline-offset: 1px; }` plus `.focus-inset:focus-visible { outline-offset: -1px; }` for `line-clamp` or clipped links. Inside rich-text or command-palette frames that draw a `focus-within` border, suppress only that inner field's redundant outline so you never draw a box within a box.
- **Custom checkboxes with high-contrast fallback**: draw checked and indeterminate states using CSS `clip-path` pseudo-elements so they scale with font/box size across themes, then restore native rendering under `@media (forced-colors: active)` (`appearance: auto` and `::before { display: none }`).
- **Segmented controls without width jitter**: keep option font-weight constant across selected/unselected states so selecting an option never shifts neighbor widths. Apply `border-radius: calc(var(--radius-control) - 1px)` to the outer corners of the first and last options, and draw focus outlines inset (`outline-offset: -3px`) so adjacent segments never clip them.
- **Selected rows and navigation items**: signal active selection with three coordinated cues, never color alone:
  1. A `2px` to `3px` inset left bar (`--primary` / `--nav-active-marker`, `>= 3:1` contrast) that survives collapsed icon rails and color-blindness.
  2. A subtle tinted fill (`--selected-row-bg` / `--nav-active-bg`) that hover states do not wash out.
  3. Heavier label weight or explicit `aria-current="page"` / `aria-selected="true"`.

## Layout, cards, scrollbars, and code chips

- **Card grids never stretch short cards**: set `align-items: start` on `.card-grid` so a short sibling never stretches into an empty white rectangle beside a tall card.
- **App shell scroll lock with standalone-page escape**: lock document scroll only when the main app shell exists (`html:has(#main-content), html:has(#main-content) body { overflow: hidden; }`). Sign-in, error, and standalone pages stay naturally scrollable even at 400% browser zoom.
- **Floating capsule scrollbars without layout shift**: keep a transparent `12px` track (`10px` for nested `.scrollbar-slim` panes) and paint the thumb as a `999px` pill inset via `border: 3px solid transparent; background-clip: padding-box;`. On hover, narrow the transparent border from `3px` to `2px` so the thumb visually thickens without changing track width or reflowing content. Pair with Firefox `scrollbar-width: thin; scrollbar-color: var(--border-default) transparent;`.
- **Inline code chips**: give inline `code` a quiet fill, `3:1` border, and `-webkit-box-decoration-break: clone; box-decoration-break: clone;` so chips wrapping across two lines close cleanly on both lines.
- **Multi-user presence carets**: always render the collaborator's name tag beside any colored caret and set `pointer-events: none` on both caret and remote selection so remote presence never steals clicks inside editable text.

## Overlays, modals, and popovers

Build dialogs, slide-over sheets, confirmations, and command palettes on a **single shared `Overlay` primitive**:

1. **Portal to `document.body`**: prevents `space-y-*` parent stack margins from clipping `fixed inset-0` scrims short of the viewport bottom, and escapes `transform`/`overflow` clipping ancestors. Keep a safety rule `[data-overlay-root] { margin: 0; }`.
2. **Native `inert` overlay stack**: when any modal opens, mark every other child of `document.body` `inert` except:
   - The active top modal root.
   - Any floating popover/menu owned by that top modal (when another modal covers its owner, mark the floating layer `inert` and hide it via `[data-floating-layer][inert] { visibility: hidden; }`).
   - Explicit `data-overlay-exempt` regions such as the toast stack (so "Undo" stays clickable while a dialog is open).
   - Elements already made `inert` by unrelated code (never remove `inert` you did not set).
   - A closing overlay root (`data-state="closed"`), so dismissing a confirm + parent dialog together never briefly re-enables the fading parent dialog.
3. **Top-only Escape routing**: listen on `window` in the bubble phase and ignore events where `defaultPrevented` or `isComposing` is true. Nearest open popover/combobox calls `preventDefault()`, so Escape closes strictly one layer at a time.
4. **Drag-safe scrim clicks**: track `pointerdown` outside the panel AND verify `click` also lands outside the panel. Listening for `click` alone closes dialogs accidentally when users drag a text selection out of an input and release over the backdrop.
5. **Built-in dirty-close guard**: accept a `dirty` boolean on `Overlay`. Clicking the scrim, pressing Escape, or clicking the header close `X` opens a confirm layer ("Discard changes?" with focus on "Keep editing" and focus returning to the last edited control if kept). An explicit footer Cancel button remains direct.
6. **Accessible focus trap and safe return**:
   - Capture `document.activeElement` in `useLayoutEffect` BEFORE applying `inert` (inerting an ancestor blurs the trigger).
   - Focus inside the panel on the next `requestAnimationFrame` (after `display: none` flips open). If a lazily loaded panel has no tabbable controls yet, focus `panel` (`tabIndex={-1}`) and observe DOM additions with a `MutationObserver` to hand focus to the first control that arrives.
   - Re-query tabbable descendants on every `Tab` press (never cache across async renders).
   - Accept an `afterClose` fallback for when the original trigger was deleted (such as after confirming row deletion) so focus lands on the list heading or next row instead of `document.body`.
7. **Viewport-bounded popovers without breaking animations**: clamp horizontal overflow against the nearest clipping scroll container AND `window.visualViewport` using the standalone CSS `translate` property (`panel.style.translate = "${shift}px 0"`), which composes cleanly with `.motion-pop`'s `transform` without clobbering enter/exit animations. Measure `panel.offsetWidth` / `panel.offsetTop` (which ignore transform) and publish `--popover-available-height` for zoom-safe inner scrolling.

## Empty states and metadata runs

- **Three explicit `EmptyState` variants**:
  - `block` (main view): quiet circular icon, title ("No items yet"), one-sentence description of what fills it, optional action (`btn-secondary` by default; `btn-primary` only when the page header does not already offer that primary action).
  - `inline` (inside a card, rail, or lane): left-aligned muted sentence plus optional `btn-ghost btn-sm`. Never drop a centered hero block inside a small card.
  - `filtered` (active search/filter yields zero matches): explicit "No <things> match these filters." plus a "Clear filters" escape button.
- **`MetaRow` for inline facts**: drop null/undefined/false/empty values automatically, separate rendered spans with `column-gap: 0.75rem`, apply `overflow-wrap: anywhere` on each item so unbroken strings never blow out narrow widths, and insert `<span class="sr-only">, </span>` before items after the first so screen readers pause naturally without painting middots.

## UI copy hygiene

Write crisp, plain, scannable interface text:

- **Ban separator and dash glyphs in user-facing copy**: never put em-dashes, en-dashes, middle dots, or separator bullets in UI labels, toasts, titles, or metadata runs. Use separate flex items (`MetaRow`), colons, commas, parentheses, or short complete sentences.
- **Never use a lone dash for an empty value**: write explicit domain text ("None", "Unassigned", "Not set") or omit the fact entirely in a `MetaRow`.
- **Sentence case everywhere**: capitalize only the first word and proper nouns on buttons, tabs, dialog titles, and field labels. Reserve uppercase tracking strictly for `.eyebrow` headers (table headers, board lane headers, sidebar group titles).
- **Direct action labels**: pair specific verbs on confirmations ("Discard changes" / "Keep editing", "Delete item" / "Cancel") instead of ambiguous "OK" / "Yes".
