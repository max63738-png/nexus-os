# Contributing to NEXUS OS

1. Create a fork or a feature branch.
2. Keep the application dependency-free unless a dependency is clearly justified.
3. Put shared logic in `src/core` or `src/utils`, not inside page templates.
4. Use `data-action` attributes for delegated UI actions.
5. Escape user-controlled strings before inserting them into HTML.
6. Add tests for pure utility functions.
7. Run `npm test` and `npm run check` before opening a pull request.
8. Describe the visible change and include screenshots for substantial UI work.
