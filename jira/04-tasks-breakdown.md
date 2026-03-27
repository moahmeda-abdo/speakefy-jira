# Speakefy Frontend Tasks Breakdown

## EPIC-01 Authentication and Access Management
### Story: Login with Email and Password
- Build and maintain login page composition and localized copy.
- Implement login form fields, field-level validation mapping, and submit states.
- Integrate `POST /auth/login`.
- Persist JWT and user payload in cookies.
- Refresh global user state after login.
- Handle backend validation errors and generic failures.
- Add redirect behavior for already authenticated users.

### Story: Register a New Account
- Build signup page and reusable signup field components.
- Implement terms/privacy consent controls and disabled submit logic.
- Integrate `POST /auth/email-signup`.
- Handle country/phone capture and store synchronization.
- Persist post-signup session cookies and refresh user state.
- Redirect successful signup to interest onboarding.
- Surface field and non-field backend validation errors.

### Story: Sign In with Google
- Maintain social auth trigger buttons and popup flow.
- Handle provider callback through `auth/success`.
- Integrate `/auth/me-token` reconciliation call.
- Write cookie/session handoff logic and user-updated events.
- Provide failure state and recovery link to login.

### Story: Recover Password
- Build forget-password and reset-password screens.
- Integrate recovery and reset API endpoints.
- Validate reset form fields and token context.
- Handle success messaging and redirect path.
- Handle expired/invalid reset state errors.

### Story: Route Protection
- Maintain locale-aware middleware rules.
- Validate public/private route behavior against cookie presence.
- Ensure login/signup redirect rules work for active sessions.
- Verify protected pages do not leak unauthenticated access.

## EPIC-02 Course Discovery and Search
### Story: Search for Courses
- Build search page SSR shell and client search module.
- Integrate course search API calls with query params.
- Implement category and level filter state.
- Map API responses into reusable course card props.
- Handle loading, empty, and error states.

### Story: Browse by Category or Interest
- Build category detail page rendering and metadata.
- Integrate category and suggested-courses APIs.
- Connect user-interest state to recommendation fetches.
- Reuse course card and loading components.
- Handle unavailable category content gracefully.

### Story: Review Course Details
- Maintain course detail SSR page and metadata generation.
- Integrate `GET /courses/slug/:slug`.
- Map course, instructor, and user-course info into page sections.
- Handle enrolled and non-enrolled content branching.
- Implement share actions and CTA routing.
- Handle missing course or fetch failure state.

## EPIC-03 Learning Experience and Progress
### Story: Continue Learning from My Last Progress
- Maintain course content tabs, sessions, and lecture cards.
- Integrate progress APIs and persisted progress stores.
- Synchronize video player progress and resume behavior.
- Update lesson state indicators and progress bars.
- Handle partial progress and completed status transitions.

### Story: Take Course Quizzes
- Build quiz panel, result view, and question navigation.
- Integrate quiz start and answer endpoints.
- Track active question state, progress bar state, and result state.
- Handle invalid quiz state, failed submissions, and completion cases.

### Story: Save Learning Notes
- Build note list, note editor, and note filtering behaviors.
- Integrate create, read, update, and delete note APIs.
- Restrict note actions to supported lesson contexts.
- Handle empty note state, mutation success, and failure notifications.

### Story: Save Courses for Later
- Maintain reusable wishlist hook and card integrations.
- Integrate favorite add/remove endpoints.
- Update saved state optimistically on course cards.
- Remove unsaved items from saved-courses listing.
- Handle auth-related failures and backend duplicate/save conflicts.

## EPIC-04 Subscription, Checkout, and Payments
### Story: Compare Subscription Plans
- Maintain pricing page SSR composition and metadata.
- Integrate plans fetcher.
- Map plans into comparison and CTA components.
- Route selected plan into subscribe page query context.
- Handle empty plans or unavailable pricing data.

### Story: Complete Checkout with Available Payment Methods
- Build subscribe page with selected plan summary and payment tabs.
- Maintain payment forms for gateway, wallet, and Instapay.
- Integrate payment submission service methods.
- Integrate proof-of-payment upload flow for manual payments.
- Handle per-method validation and disabled submit states.
- Redirect users to provider URL when returned by backend.

### Story: Apply a Coupon
- Integrate coupon preview endpoint.
- Recalculate displayed totals from coupon response.
- Handle invalid coupon states and reset behavior.

### Story: Understand Payment Outcome
- Maintain callback page SSR shell, status mapping, and support panel.
- Refresh user state after successful or approved payments.
- Handle success, pending, failed, and malformed callback states.
- Integrate real-time order approval socket events into banner/UI messaging.

## EPIC-05 Learner Dashboard and Account Management
### Story: Manage My Profile
- Maintain settings page SSR profile fetch.
- Build account overview and account settings sections.
- Integrate profile update API.
- Integrate profile photo upload/update and visibility toggle APIs.
- Integrate in-account password reset.
- Handle form validation, loading states, and API errors.

### Story: Review My Learning Dashboard
- Build progress page and saved page client lists.
- Integrate progress and saved-courses APIs.
- Reuse search input and filter dropdown components.
- Handle optimistic save/remove state updates.
- Handle empty, loading, and request-failure states.

### Story: Review My Devices and Payment History
- Integrate user devices API and render device cards.
- Integrate payment history API and render status-aware payment records.
- Normalize gateway/payment-type display rules.
- Handle unavailable data and partial backend responses.

## EPIC-06 Certificates and Achievement Access
### Story: Access My Certificates
- Build certificates page SSR fetch.
- Integrate certificate list rendering.
- Integrate PDF/certificate viewer component.
- Handle no-certificate and fetch-error states.

## EPIC-07 Realtime Notifications and Engagement
### Story: Receive Realtime Notifications
- Initialize notification socket connection after user session availability.
- Sync notification list and unread counts.
- Implement single-item and bulk mark-as-read actions.
- Route notifications with deep links when provided.
- Reset socket-driven state on logout/session removal.

### Story: Receive Realtime Payment Approval Feedback
- Subscribe to order approval socket channel.
- Show/hide approval banner based on socket events.
- Refresh user data after approval synchronization.
- Handle reconnect and resync logic.

## EPIC-08 SEO, SSR, and Content Delivery
### Story: Discover Speakefy Through Search Engines
- Maintain central SEO metadata builder and page rules.
- Integrate backend SEO-page content fetcher.
- Generate canonical, OG, and robots metadata per route.
- Maintain sitemap and robots route handlers.
- Maintain schema generators for organization, blog, course, and website.

### Story: Read Public Content Quickly
- Review SSR suitability for public routes.
- Mark user-sensitive routes as dynamic where caching is unsafe.
- Minimize client-only rendering on SEO-critical pages.
- Validate locale-aware canonical URLs and metadata.

## Cross-Cutting Frontend Technical Tasks
- Standardize loading, empty, and error components across major route domains.
- Review Zustand store ownership and persistence boundaries.
- Review Axios interceptor behavior for auth failures and silent requests.
- Validate responsive behavior for mobile and desktop layouts.
- Validate localization coverage for primary public and authenticated flows.
