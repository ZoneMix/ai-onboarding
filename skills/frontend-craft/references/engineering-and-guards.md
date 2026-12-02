# Frontend engineering patterns and mechanical guards

Good design rules decay silently over months unless client state stays deterministic and automated tests enforce every invariant in CI.

## Resilient client state and UX patterns

### Attempt-numbered optimistic saves (`useOptimisticSave`)

For inline controls that persist immediately on change (status toggles, selectors, verdicts):

- Show the chosen value immediately and increment a monotonically increasing `attempt` counter.
- Hold the override while `pending` is true, ignoring stale parent re-renders carrying older server values.
- When an earlier request resolves after a newer attempt started (`mine !== attempt.current`), discard its response so out-of-order network arrivals never revert or flash a newer user choice.
- On failure of the latest attempt, clear the override, set `status: "error"`, and retain the failed value in a ref so a single `retry()` call re-submits it.
- Once settled, record the committed `base` value; the moment `committed` changes from `base` (server refresh or remote collaborator edit), clear the override so authoritative server state wins.

### Zero-flash mount and exit presence (`usePresence` + `useIsClient`)

- **Render-phase mount**: when keeping an overlay out of the DOM while closed, flip `present` to `true` during render (`if (open && !present) setPresent(true)`) instead of inside `useEffect`. Mounting inside `useEffect` paints one empty frame before appearing. On close, hold `present = true` for `exitDurationMs(exitMs)` via `setTimeout` so the CSS exit transition finishes before unmount.
- **Hydration-safe client detection**: implement `useIsClient()` with `useSyncExternalStore(subscribeNever, () => true, () => false)` rather than `useState(false)` + `useEffect`. Avoids hydration mismatches on portals without redundant client re-renders.

### Intent-only route prefetching (`IntentLink`)

In high-density lists or tables (50 to 500 rows), framework viewport prefetching floods the server by prefetching dozens of detail routes on scroll. Disable viewport prefetch (`prefetch={false}`) and call `router.prefetch(href)` strictly on `onPointerEnter` and `onFocus`. Users get instant navigation on hover or keyboard focus without scroll-triggered request storms.

### Unsaved draft protection

Track dirty editors in a central autosave registry and bind two browser lifecycle events:
- `beforeunload`: call `event.preventDefault()` and set `event.returnValue = ""` only while at least one resource has pending unsaved edits.
- `pagehide`: trigger an immediate best-effort flush of pending edits (avoid relying on `unload`, which blocks bfcache).

### Scroll-driven overflow cues without contrast bugs

When a wide table or horizontal strip overflows inside a container whose OS overlay scrollbar hides at rest, attach a CSS scroll-timeline (`animation-timeline: scroll(self inline)` inside `@supports (animation-timeline: scroll())`) that paints an inset right-edge `box-shadow` fading out at `100%` scroll. Use `box-shadow` rather than a background gradient: gradients behind text cells make automated WCAG contrast analyzers report contrast as "incomplete / undecidable".

## Mechanical regression guards

Design systems rot in the cracks that human review and single-page browser scans miss: hover-only surfaces, conditionally rendered badges, dark-vs-light drift, literal durations escaping `prefers-reduced-motion`, and accidental CSS layer moves. Add fast static unit tests (milliseconds to run) alongside browser baselines.

### Three rules for trustworthy guard tests

Every static guard must include three meta-checks so it can never degrade into a vacuous green check:

1. **Anti-vacuity floor**: assert the scanner walked a realistic minimum number of files, tokens, or rules (e.g. `expect(sources.length).toBeGreaterThan(100)` and `expect(evaluatedPairs.length).toBeGreaterThanOrEqual(60)`). Also assert known real modules with class maps are matched.
2. **Failing premise check**: verify the evaluator actually fails on a known bad fixture (e.g. a border hex known to measure `2.80:1` on white must fail `>= 3.0`, or an inline fixture with `var(--never-declared)` must be flagged). For conditional constraints (like banning `--text-muted` on raised surfaces), re-measure the premise in code so if a palette refresh later fixes the contrast, the test tells you to retire the rule instead of policing a dead constraint.
3. **Shrinking-only allowlists**: if a guard temporarily excuses legacy files or tokens during a migration, assert that EVERY allowlist entry still matches a real violation. Once fixed, stale entries fail the build until deleted, so allowlists can only shrink toward zero.

### Six high-leverage guards to implement

| Guard test | What it parses | What it prevents |
| --- | --- | --- |
| **1. Design-token contrast ledger** | `:root` and light-theme token blocks in CSS + WCAG relative luminance math | Palette tweaks silently breaking 4.5:1 text or 3:1 border/focus/selection contrast in either theme; verifies recorded ratios match actual computed ratios so reviews see real numbers; bans deleted legacy tokens from creeping back. |
| **2. Undeclared CSS custom property ratchet** | All stylesheets (comments stripped) + `var(--*)` references in `.ts`/`.tsx`/`.js` | Typos like `var(--surface-hover)` silently falling back to transparent/inherited with zero browser errors. |
| **3. Muted-text surface pairing guard** | Rest-state (non-variant-prefixed) utility strings across `.tsx` AND plain `.ts` class maps | Painting tertiary muted text on raised, elevated, selected, or tinted surfaces where dark-mode contrast falls under 4.5:1 (catches overlays and conditional badges that axe page sweeps miss). |
| **4. Motion-drift guard** | All component class strings, inline styles, stylesheets, and JS duration constants | Hard-coded `duration-200`, `ease-in-out`, or literal CSS transition times bypassing `prefers-reduced-motion`; JS/CSS duration mismatch; overlay modifiers used without base `.motion-overlay`; flex/grid utilities on `.motion-overlay` missing a display modifier; state-driven classes missing `data-state`; write-only unused motion/component CSS classes. |
| **5. CSS cascade layer membership guard** | Brace-matched `@layer` ranges in CSS | Moving defaults (`* { border-color }`) out of `@layer base` (breaks utilities) or moving overlays/focus-inset/unlayered responsive token overrides into a layer (silently loses to utilities or `:root`). |
| **6. AST copy-glyph guard** | TypeScript/JSX AST string literals, template parts, JSX text, JSX attributes, and decoded HTML entities | Em-dashes, en-dashes, middle dots, or separator bullets sneaking into any user-visible string (ignores code comments; verifies dev-only exempt modules are never imported by production code). |

### Browser baselines and viewport sweeps

Complement fast unit guards with two Playwright harnesses storing artifacts outside git:

- **UI baseline (`ui:baseline`)**: capture every primary route in BOTH dark and light themes after expanding viewport height to fit inner shell scrollers. Record `firstContentY` (how much vertical chrome sits above primary content before growing viewport), console error count, `axe-core` violations, incomplete checks, and decided contrast node counts into a Markdown diff table.
- **Viewport sweep (`viewport:sweep`)**: load each route per user role and step through widths (`320px` to `2560px` at `900px` and `600px` heights), browser zoom equivalents (`640x450` at 200%, `320x225` at 400%), coarse-pointer touch presets (`360x800`, `390x844`, `768x1024`), and open overlay states at key widths (`320` to `1280`). Flag horizontal overflow, clipped interactive controls, overlapping labels, and undersized touch targets automatically.
