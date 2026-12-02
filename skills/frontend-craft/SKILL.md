---
name: frontend-craft
description: Design and engineer calm, high-density, accessible web frontends with disciplined visual tokens, WCAG contrast ledgers, non-spring CSS motion, modal/popover focus systems, clean UI copy, and mechanical regression guards. Use when designing a new frontend, refreshing an existing UI, building a design system or component kit, adding animations and overlays, auditing light/dark mode contrast, or hardening UI quality gates across React, Next.js, Vue, Svelte, or vanilla HTML/CSS/JS.
---

# Frontend craft

Build quiet, durable, high-density web interfaces where every visual choice carries meaning, every color pairing passes WCAG numerically, every transition respects reduced motion, and every design rule is backed by an automated guard test.

## Core design laws

Apply these six rules across every view, theme, and framework:

1. **Planes and hairlines define depth in light mode, not heavy shadows.** Put resting cards on a distinct surface plane (`#ffffff`) over a cool tinted page canvas (`#f5f7fb`) separated by crisp 1px borders. Keep resting shadows minimal or absent (`rgb(15 23 42 / <= 0.06)`). Reserve deeper slate-tinted shadows (`<= 0.18`) for floating layers (menus, popovers, dialogs, drawers, toasts).
2. **Shape declares function.** Interactive controls (buttons, inputs, selects, filter toggles, segmented controls) are crisp rectangles with a small radius (`0.375rem`) and an explicit border. Information (status badges, counts, tags) uses borderless full pills (`9999px`). Metadata is plain text separated by space. Never style an informational badge like a button or a button like a pill.
3. **Say the exception, not the default.** Normal, healthy, and empty states stay quiet text or disappear entirely. Reserve saturated color for items that need action or call attention to an anomaly. Separate semantic UI tones (`danger`, `warning`, `info`, `success`, `neutral`) from domain scales (such as severity or priority) so the brand accent stays dedicated to links, focus rings, and active selection.
4. **Measure contrast in code, not by eye.** Enforce `>= 4.5:1` for normal text and `>= 3:1` for interactive boundaries, focus indicators, and selection bars across every surface plane in both light and dark themes. Never convey meaning by color alone: pair every status or category hue with a text label, icon, bar, or shape.
5. **One canonical recipe per job.** Standardize one button system (at most one primary button per view, solid muted fill on disabled primary instead of 50% pastel opacity), one input/select metric, one badge/swatch family, and one overlay primitive. Delete dead tokens and unused CSS classes instead of archiving them.
6. **Hierarchy by size and weight, separation by space.** Use sentence case everywhere except table headers, board lane headers, and sidebar group eyebrows. Set numbers, counts, dates, and table cells in `font-variant-numeric: tabular-nums`. Separate inline metadata facts with flex `column-gap` and visually hidden commas for screen readers instead of middots, em-dashes, or bullets.

## Workflow

Execute frontend work in this order so structure, accessibility, and motion reinforce each other:

1. **Establish tokens and surface planes.** Define dark and light palettes, semantic tones, elevation shadows, radii, control heights, z-index ladder, and typography floor (`>= 13px` minimum text). Read `references/tokens-and-contrast.md`.
2. **Design layout, controls, and copy.** Choose canonical primitives for buttons, fields, repeated-row labels, selected states, empty states, and metadata rows. Enforce plain UI copy free of separator glyphs and lone-dash empty placeholders. Read `references/components-and-ux.md`.
3. **Wire motion and overlay infrastructure.** Use a single tokenized timing scale (`120ms` / `160ms` / `200ms`), asymmetric enter/exit easing, `1ms` reduced-motion collapse, kept-mounted `@starting-style` + `allow-discrete` overlays, `0fr -> 1fr` disclosures with delayed `visibility`, and an `inert`-based modal stack with focus return. Read `references/motion-system.md` and `references/components-and-ux.md`.
4. **Harden client state and install mechanical guards.** Add attempt-numbered optimistic saves, intent-only prefetching, and automated static/DOM guards so tokens, contrast, cascade layers, motion, and copy cannot drift later. Read `references/engineering-and-guards.md`.

## Reference map

Load only the reference files needed for the current task:

- **[references/tokens-and-contrast.md](references/tokens-and-contrast.md)**: Surface plane hierarchy (page, surface, raised, elevated, well, item), light vs dark depth rules, WCAG 4.5:1 / 3:1 contrast pairings, tone vs domain scale separation, optical light-mode font weight tuning, CSS `@layer` membership rules, root scale lever, and z-index ladder. Read when creating or auditing palettes, themes, typography, or Tailwind v4 CSS layers.
- **[references/motion-system.md](references/motion-system.md)**: Three-tier non-spring duration scale (`120ms`/`160ms`/`200ms`), asymmetric enter/exit cubic-beziers, tokenized travel distances, `1ms` reduced-motion collapse (preserving `allow-discrete` and `transitionend`), preserved `150ms` pending delay, `@starting-style` overlays, `0fr -> 1fr` intrinsic disclosures with tab-order-safe `visibility`, sticky width-animated side panels (`overflow: clip`), travelling tab indicators, and print kill-switches. Read when building animations, dialogs, drawers, accordions, or side panels.
- **[references/components-and-ux.md](references/components-and-ux.md)**: Shape-equals-function matrix, button hierarchy and disabled/focus-line rules, input/select/checkbox recipes (including `forced-colors` and coarse-pointer 44px hit targets), repeated-row swatch labels, selected-row 2px inset bars, `align-items: start` card grids, modal overlay portal + `inert` stack + dirty-close guard + scrim drag protection + focus return, viewport-bounded popovers, `EmptyState` variants, `MetaRow`, UI copy rules, and floating capsule scrollbars. Read when building UI kits, forms, tables, menus, or modals.
- **[references/engineering-and-guards.md](references/engineering-and-guards.md)**: Attempt-numbered optimistic saves, render-phase `usePresence`, hydration-safe `useIsClient`, intent-only route prefetching, draft `beforeunload`/`pagehide` flushing, scroll-driven overflow shades, and six automated regression guard patterns with anti-vacuity, failing-premise, and shrinking-allowlist checks. Read when wiring stateful interactions, CI test suites, or Playwright layout/visual baselines.
