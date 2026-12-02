# Tokens, surfaces, typography, and contrast

## Surface plane hierarchy

Define explicit luminance steps so every element sits on a named plane rather than ad-hoc gray hex codes. Both dark and light themes follow one mental model: raised means closer to the user.

| Token | Role | Dark direction | Light direction |
| --- | --- | --- | --- |
| `--background` | Page canvas behind cards | Deepest neutral | Cool tinted canvas (e.g. `#f5f7fb`) |
| `--surface` | Primary resting card / panel | One step lighter than page | Crisp white (`#ffffff`) |
| `--surface-raised` | Hover fill, secondary block, table header | One step lighter than surface | Soft tinted neutral (`#eef1f7` / `#f1f5f9`) |
| `--surface-elevated` | Floating popovers, menus, tooltips | Lightest resting panel | White (`#ffffff`) + floating shadow |
| `--surface-sidebar` | Navigation rail / sidebar shell | Distinct quiet lane | Subtle cool neutral (`#f1f5f9`) |
| `--surface-well` | Inset track or grouped container | Deeper than surface | Soft inset gray (`#eef1f7`) |
| `--surface-item` | Card or chip sitting inside a well | Lighter than well | White (`#ffffff`) inside the well |

### Light vs dark depth

- **Light mode**: depth comes from planes (`#ffffff` card on `#f5f7fb` canvas) and hairlines (`--border`). Use slate-tinted shadows (`rgb(15 23 42 / ...)`) instead of pure black, which looks muddy on cool light surfaces. Keep resting cards `<= 0.06` alpha and reserve `0.08` to `0.18` alpha strictly for floating layers (menus, popovers, drawers, dialogs, toasts).
- **Dark mode**: borders can be subtle hairlines plus a faint top inset highlight (`--shadow-inset-highlight`) on raised surfaces; shadows remain deeper black/slate to separate floating layers from dark cards.
- **Theme-swappable utility shadows**: when using Tailwind v4 `@theme`, map `--shadow-sm: var(--elevation-sm)` rather than putting literal shadows inside `@theme`. Literals inline at build time and prevent `[data-theme="light"]` overrides from switching shadow values.

## Text hierarchy and surface pairing rules

Maintain three text tokens with clear contrast guarantees:

- `--foreground`: primary copy, headings, labels, active controls. Must clear `>= 7:1` on primary planes.
- `--muted`: secondary labels, metadata, ghost button labels, text on raised/elevated/selected surfaces. Must clear `>= 4.5:1` on every plane (including `--surface-raised`, `--surface-elevated`, `--surface-item`, `--selected-bg`, `--selected-row-bg`).
- `--text-muted`: tertiary hints and input placeholders on `--background`, `--surface`, and `--field-bg` only. If dark `--text-muted` drops below `4.5:1` on raised, elevated, selected, or tone fills, ban that rest-state pairing with a static test (see `references/engineering-and-guards.md`). Hover transitions that change surface and text together (`hover:bg-surface-raised hover:text-foreground`) remain valid.

## Semantic tones vs domain scales

Never reuse status colors for unrelated domain categories, and never reuse the primary accent for severity or destructive states:

- **Primary accent (`--primary`, `--primary-solid`, `--ring`)**: links, focus rings, active nav bar, checked boxes, selected segments, and the single primary action.
- **Semantic UI tones (`--tone-{danger,warning,info,success,neutral}` + `-bg` + `-text`)**: alerts, toasts, validation states, banner notices, and neutral pills/counts.
- **Domain scales (e.g. severity, priority, calendar categories)**: separate token families (`--severity-*-text`, `--severity-*-bg`) so tuning a domain palette never mutates UI alerts or primary buttons.
- **Theme-adjusted text hues**: raw bright green (`#22c55e`) and yellow (`#eab308`) fail WCAG AA badly on light backgrounds (~2:1). Map light `--success` and `--warning` text tokens to 700/900 steps (`#166534`, `#854d0e`) so worst-case contrast exceeds `6:1`.

## Contrast requirements (WCAG AA + 1.4.11)

Enforce these numeric minimums in both themes across every surface the token can touch:

- **Normal text (`< 18pt`)**: `>= 4.5:1` (never rely on large-text relief for console labels, pills, or table cells).
- **Interactive boundaries (`--field-border`, `--code-chip-border`)**: `>= 3.0:1` against `--background`, `--surface`, `--surface-raised`, `--surface-elevated`, `--surface-sidebar`, and `--selected-row-bg`.
- **Focus rings (`--ring`)**: `>= 3.0:1` against every surface plane, including `--selected-bg` and `--selected-row-bg`.
- **Focused primary button separator line**: on a blue-bordered primary button surrounded by a blue `:focus-visible` outline (`outline: 1px solid var(--ring); outline-offset: 1px`), paint a `1px` `box-shadow` separator in `--primary-foreground` (white) inside the offset gap. Verify that separator clears `3.0:1` against BOTH `--ring` and the button's border color in both themes.
- **Active navigation and row selection markers**: do not rely on a faint background tint alone. Pair the tint with a `2px` to `3px` inset left bar (`--nav-active-marker` / `--primary`) that clears `>= 3.0:1` against the sidebar/row background so active state remains unambiguous for color-blind users and in collapsed icon rails.

## Typography and optical scaling

- **Minimum readable floor (`13px` / `0.8125rem`)**: never render sub-13px UI text. If legacy size tokens (`text-2xs`, `text-xs`, `text-sm`) remain in the codebase, pin them to `--text-min` and carry visual hierarchy through line-height, weight, tracking, and `--muted` color instead of shrinking font size.
- **Optical font-weight compensation in light mode**: dark text on bright white surfaces reads optically heavier than light text on dark backgrounds. With variable sans fonts (like Geist or Inter), step light-mode weights down 50 units (`--font-weight-normal: 450`, `--font-weight-medium: 550`, `--font-weight-semibold: 600`) while keeping dark mode at `500` / `600`. Also drop inline light-mode monospace body code back to `400` unless inside a heading, bold run, or medium/semibold component class.
- **Set `font-weight: var(--font-weight-normal)` on `body`**: plain prose and native form controls (`input`, `button`) otherwise stay at browser default `400` and look thinner than surrounding utility-styled text.
- **Tabular figures globally on numeric elements**: apply `font-variant-numeric: tabular-nums` in `@layer base` to `:where(time, data, td, th, kbd, output)` and on `.badge`, `.chip`, `.count`, `.meta-row`, and `.stat-value` so columns align and live counters never jitter horizontally.
- **Root scale lever**: if a dense console needs global scaling (e.g. `html { font-size: 115%; }`), set it on `html` rather than a wrapper `div` so all `rem` type sizes and `rem` spacing/padding/sidebar widths scale together proportionally. Exempt fixed-layout subtrees (such as print deliverables) by re-anchoring their custom properties to explicit `px` values on the wrapper (remembering that CSS custom properties substitute at declaration time, so alias tokens must be shadowed individually).

## CSS Cascade Layer discipline (Tailwind v4 and modern CSS)

In CSS Cascade Layers, **any unlayered rule beats every `@layer` rule regardless of selector specificity**. Treat layer placement as an architectural contract:

- **Put defaults INSIDE `@layer base`**: `* { border-color: var(--border); }`, prose spacing, tabular-nums defaults, and light-mode mono weight overrides MUST live inside `@layer base`. If `* { border-color: var(--border); }` sits unlayered, a zero-specificity `*` silently overrides every `border-primary` and `border-transparent` utility across the entire app.
- **Keep motion, focus overrides, and pre-hydration geometry UNLAYERED**:
  - `.motion-overlay` and its modifiers set `display` and transitions alongside utility classes; unlayered rules win without `!important`.
  - `.focus-inset:focus-visible { outline-offset: -1px; }` and scoped `:focus-visible { outline: none; }` exceptions (for frames that draw their own `focus-within` border) must match the unlayered global `:focus-visible` rule.
  - Responsive overrides for tokens declared in an unlayered `:root` block (such as phone touch control heights `--control-h` under `@media (width < 40rem)`) must also be unlayered, or they lose to the unlayered `:root` declaration regardless of source order.
- **Put reusable component classes inside `@layer components`**: keeps specificity low so per-instance utilities (`w-64`, `mt-4`) override them cleanly.

## Semantic z-index ladder

Centralize all stacking contexts in `:root` tokens rather than arbitrary `z-50` or `z-[9999]` values:

```css
:root {
  --z-sticky: 20;
  --z-header: 30;
  --z-sheet: 40;
  --z-dialog: 50;
  --z-confirm: 60;
  --z-palette: 65;
  --z-popover: 67; /* Opens from whichever modal is on top; hides when its owner becomes inert */
  --z-toast: 70;   /* Reports outcomes of actions inside modals; stays interactive under scrims */
}
```
