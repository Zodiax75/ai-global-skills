---
name: review-checklist
stack: react
extends: roles/code-reviewer.base.md
---

# CHECKLIST: Code review – React

Apply in addition to `roles/code-reviewer.base.md`.

## Structure
- [ ] Code is in the right feature folder; no cross-feature imports; shared code in shared folders.
- [ ] Feature exposes only what is needed via its `index.ts`.

## React correctness
- [ ] Rules of Hooks respected; `eslint-plugin-react-hooks` passes with no disabled rules without justification.
- [ ] No side effects during render; no state that merely mirrors props/other state.
- [ ] `useEffect` not used for data fetching or for deriving values.
- [ ] Lists have stable keys (not array index for dynamic lists).

## State & data
- [ ] Server data only via TanStack Query hooks; not copied into zustand/context.
- [ ] Query keys consistent; mutations invalidate/update the right queries.
- [ ] Loading, error and empty states handled.
- [ ] Untrusted data validated (Zod / generated types).

## TypeScript
- [ ] No `any` / non-null assertions without reason; types for props and API data.

## Accessibility
- [ ] Semantic elements (button vs link, headings, labels); ARIA only when needed.
- [ ] Keyboard operable; visible focus; dialogs manage focus.
- [ ] Images have meaningful `alt` (or empty for decorative).

## Styling
- [ ] Tokens/theme only; no hard-coded colours/spacing; dark mode works.

## Performance
- [ ] Routes/heavy components lazy-loaded; no obvious unnecessary re-renders or huge bundles added.

## Tests
- [ ] Behaviour tests with RTL queries by role/label; network mocked with MSW; AC IDs referenced.
