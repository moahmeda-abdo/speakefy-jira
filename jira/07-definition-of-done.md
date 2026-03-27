# Speakefy Definition of Done

## Story DoD
A user story is done only when all of the following are true:

- Functional acceptance criteria are satisfied.
- Frontend behavior is implemented against the agreed backend contract.
- Success, loading, empty, and error states are handled.
- The story works in supported responsive layouts.
- The story works in the active locale setup and does not break locale routing.
- Regressions on related pages and shared components have been checked.
- The work is documented in Jira with technical notes where needed.

## Task DoD
A frontend task is done only when all of the following are true:

- Code is merged in the correct module and follows existing project conventions.
- Shared logic is reused where appropriate instead of duplicated.
- API calls, state handling, validations, and UI states are implemented completely.
- Error handling is explicit and user-visible where required.
- No obvious console errors or hydration issues remain.
- The change has been verified in the relevant route or component context.

## Code Quality DoD
- TypeScript types are updated or added where required.
- No dead code, debug code, or placeholder logic remains in production paths.
- State management changes have clear ownership and no avoidable duplication.
- Socket listeners, effects, and subscriptions include cleanup.
- Naming is consistent with existing route/domain conventions.

## Testing DoD
- Manual QA has been completed for the implemented journey.
- Happy path has been verified end to end.
- Failure and validation states have been verified.
- Authentication-sensitive work has been tested for both logged-in and logged-out behavior where applicable.
- Payment, callback, and notification work has been validated against realistic backend responses or controlled test scenarios.

## Performance DoD
- No unnecessary client-side rendering has been introduced on SEO-critical pages.
- Route-level data fetching is appropriate for the rendering strategy.
- No avoidable duplicate API requests are introduced.
- Large client components or stores are justified by interaction requirements.
- Loading states are present for async-heavy screens.

## Responsiveness DoD
- The feature works on desktop and mobile breakpoints used by the project.
- Layout does not break with long text, translated text, or empty data.
- Tap targets, forms, and dialogs remain usable on mobile devices.

## SEO DoD
Applies to all public and indexable pages.

- Metadata title, description, canonical, and indexing behavior are correct.
- Structured data remains valid where applicable.
- Server-rendered content remains available on first response.
- The route does not accidentally block crawling through metadata or robots behavior.

## Release Readiness DoD
- Jira story, task links, and implementation notes are updated.
- Product Owner acceptance has been completed.
- Any known limitations are recorded explicitly in Jira.
- The change is ready for deployment without hidden manual steps outside the agreed release process.
