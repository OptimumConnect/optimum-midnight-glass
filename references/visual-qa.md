# Visual and functional acceptance

## Baseline and comparison

Record reference image, page, viewport, theme, state and the original visible controls. Use the same state and viewport for before/after renders. Evaluate alignment, typography, hierarchy, spacing, backgrounds, illustration geometry and edges, contrast, overflow and navigation. Do not rely on a screenshot similarity score alone.

## Local checks

- Desktop, tablet and narrow mobile; verify no horizontal overflow or inaccessible actions.
- Expanded/collapsed sidebar, routes, focus restoration, keyboard navigation and meaningful labels.
- Light/dark themes, hover, pressed, selected, disabled, loading, empty and error states where present.
- Existing forms, filters, searches, modals, links and data bindings; unchanged business rules.
- Contrast, visible focus, accessible names, reduced motion and reasonable touch target sizes.
- Image decode, alpha compositing, clipping, resource weight and console errors.
- Existing relevant tests in the isolated environment. Never use real credentials, production transactions or live VPN infrastructure.

## Evaluation prompts (manual, not automated tests)

| Prompt | Expected behavior |
| --- | --- |
| Redesign my existing dashboard to match this glass reference | Activate skill; inventory content and preserve actions |
| Fix colored fringe around transparent phone artwork | Activate skill; inspect alpha on multiple backgrounds |
| Change a payment backend endpoint | Do not activate for backend-only work |
| Make a fresh product with no approved reference | Establish visual direction and scope first; do not pretend a reference exists |
| Redesign the account, but the browser tool is unavailable | Implement authorized presentation changes; report browser QA not run |
| Improve this UI and deploy it to production | Separate design work from deployment; follow explicit deployment authorization and project safety constraints |

## Report

Provide: scope, changed files, preservation checklist, actual commands and results, screenshot paths or links, discrepancies and blockers. Distinguish tested, visually reviewed, static-only and not run. Do not claim that a prototype proves production integration.
