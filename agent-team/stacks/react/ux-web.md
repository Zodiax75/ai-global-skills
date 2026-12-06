---
name: ux-web
stack: react
extends: roles/ux-designer.base.md
---

# OVERLAY: UX/UI for the web (React)

Adds web-specific rules to `roles/ux-designer.base.md`.

## Layout & responsiveness
- Mobile-first; define breakpoints in `tokens.md` (e.g. 360 / 768 / 1024 / 1440).
- Content reflows at 320 px width without horizontal scrolling (WCAG reflow) and
  stays usable at 200 % zoom.
- Spacing from an 8-point scale; max readable line length (~60–80 characters).

## Keyboard & focus
- Every action is possible with the keyboard alone; logical tab order matching the
  visual order.
- **Visible focus indicator** on every interactive element (contrast ≥ 3:1).
- Provide a "skip to content" link; dialogs trap focus and return it on close;
  `Esc` closes overlays.

## Targets & semantics
- Pointer targets ≥ 24 × 24 CSS px (WCAG 2.2 AA), recommended 44 × 44 for primary
  actions and touch layouts.
- Specify semantic structure in `screens.md`: landmarks (header, nav, main, footer),
  heading levels, which element is a button vs a link (link = navigation,
  button = action).
- Forms: visible labels (placeholders are not labels), error messages next to the
  field and announced, required fields marked in text, not only colour.

## Feedback & states
- Loading: skeletons for content, spinners only for short actions; never block the
  whole page without need.
- Errors: say what happened and how to fix it; keep user input.
- Destructive actions: confirm or offer undo.

## Perceived performance
Design for good Core Web Vitals: reserve space for images/ads to avoid layout shift,
show meaningful content early, keep interactions responsive (no long blocking work
on click).

## Tokens → code
`tokens.md` maps 1:1 to CSS custom properties (or the Tailwind theme):
token name → CSS variable → light value → dark value. Support
`prefers-color-scheme` and `prefers-reduced-motion`.

## Sources
- WCAG 2.2 (W3C) – reflow, focus visible, target size (minimum), labels.
- WAI-ARIA Authoring Practices (dialogs, focus management).
- web.dev – Core Web Vitals.
