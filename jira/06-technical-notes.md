# Speakefy Technical Notes

## Rendering Strategy
### SSR
SSR should remain the default for public, SEO-sensitive, and content-first pages such as home, pricing, blog, categories, contact, legal, and course detail pages. This supports first-response content availability, metadata generation, and crawlability.

### CSR
CSR should be used for interaction-heavy modules where browser APIs, optimistic updates, or high-frequency state changes matter, including:
- Auth forms
- Search filters
- Saved/progress course lists
- Notifications
- Payment forms
- Notes and quizzes

### ISR
ISR is appropriate only for public content that changes predictably and does not depend on user session or fast-moving backend state. It should not be used on user-sensitive routes such as course access, checkout, settings, progress, or certificates without explicit cache rules.

## API Gateway Usage
- The frontend is integrated against a centralized API Gateway through Axios wrappers.
- Route concerns are separated by domain in `src/shared/config/apis.ts`.
- Frontend tasks should keep API consumption centralized and avoid endpoint duplication inside components.
- Request wrappers and interceptors should remain the single place for token, locale, and error normalization behavior.

## Authentication Handling
- Session management is cookie-based on the frontend using JWT and user cookies.
- Middleware reads the token cookie to enforce route access.
- Client-side user hydration is handled through persisted Zustand state.
- OAuth relies on provider authentication followed by a frontend reconciliation step that fetches the effective token and user payload.

## SEO Considerations
- Metadata is generated per page using a centralized SEO builder plus backend-provided SEO content.
- Canonical URLs must remain locale-aware.
- Structured data is already part of the architecture and should be preserved in any refactor.
- Sitemap and robots are frontend routes backed by backend SEO services.
- Public pages should minimize client-only blank states on first render.

## Performance Considerations
- Keep SSR payloads focused and avoid unnecessary client hydration on public pages.
- Avoid over-fetching in route-level components; fetch only data required for initial render.
- Use client state stores only for cross-page or persistence-worthy data.
- Socket subscriptions must clean up correctly to prevent duplicate listeners.
- Media and uploaded files should be handled through a controlled upload path and not kept in heavy transient state longer than needed.

## Known Frontend Risks
### SSR CPU Load
SSR-heavy routes can create server compute pressure, especially on high-traffic SEO pages or user-specific pages with uncached backend calls.

### Dynamic Route Latency
Course pages, settings, certificates, and payment callback flows rely on live backend responses. If backend latency increases, time-to-first-byte and perceived responsiveness degrade.

### Cookie and Middleware Drift
If cookie naming or token behavior changes in the backend without synchronized frontend updates, route protection and session continuity can break.

### Realtime State Duplication
Notification and order-approval sockets require careful listener lifecycle management. Duplicate mounts or missing cleanup can produce repeated events or stale state.

### Payment State Ambiguity
Manual payment methods and delayed approval flows can leave users in pending states unless callback and socket reconciliation remain consistent.

### SEO Data Dependency
Metadata, sitemap, and robots depend on backend SEO services. Backend failure can reduce search readiness even if page rendering still works.

### Store Persistence Risk
Persisted Zustand state is useful for UX but can become stale if backend state changes significantly between sessions. Critical account data should always support refresh after key mutations.

## Technical Guidance for Jira Execution
- Separate route-shell work from client interaction work in tickets.
- Keep payment, auth, and socket work isolated enough for regression testing.
- Tag stories that affect both middleware and client session handling as high regression risk.
- Treat metadata and canonical validation as part of feature delivery, not post-delivery polish.
