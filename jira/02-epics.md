# Speakefy Jira Epics

## EPIC-01 Authentication and Access Management
Description: Deliver secure, localized user authentication covering login, signup, Google OAuth, OTP continuation, password recovery, and route protection.

Acceptance Criteria:
- Users can register and log in with email/password.
- Users can authenticate through Google OAuth and complete the auth-success handoff.
- OTP login/signup flows are available where required by the backend journey.
- Password recovery and reset flows work end to end.
- Authenticated and unauthenticated routing behaves correctly across localized routes.
- User session state is persisted and refreshed after auth changes.

## EPIC-02 Course Discovery and Search
Description: Provide SEO-friendly discovery journeys for courses, categories, interests, instructors, and search results.

Acceptance Criteria:
- Users can browse home, category, instructor, and search pages.
- Search results support keyword and filter-based refinement.
- Suggested courses can be shown based on user interests.
- Course listings render consistent data cards and support saved-state indicators.
- Public discovery pages are crawlable and metadata-enabled where applicable.

## EPIC-03 Learning Experience and Progress
Description: Deliver the enrolled learning journey including course details, sessions, video consumption, progress tracking, notes, and quizzes.

Acceptance Criteria:
- Enrolled users can access course content and lesson structure.
- Course pages reflect user enrollment and progress state.
- Progress is updated and resumed correctly.
- Users can create, edit, and delete notes in supported contexts.
- Users can start quizzes, answer questions, and view results.

## EPIC-04 Subscription, Checkout, and Payments
Description: Enable plan discovery, checkout initiation, coupon handling, payment execution, and callback-based payment outcome handling.

Acceptance Criteria:
- Users can view plans and select a plan for checkout.
- Checkout supports configured payment methods.
- Coupon application updates pricing preview correctly.
- Payment submission handles success, failure, and pending states.
- Callback pages communicate outcome clearly and refresh user state when needed.
- Payment-related status updates can surface in real time.

## EPIC-05 Learner Dashboard and Account Management
Description: Provide authenticated self-service areas for settings, profile management, devices, payment history, saved courses, and progress.

Acceptance Criteria:
- Users can view and edit account data.
- Users can manage profile image and password updates.
- Users can view device information and payment history.
- Users can access progress and saved-courses areas with search/filter support.
- Dashboard components reflect current backend data accurately.

## EPIC-06 Certificates and Achievement Access
Description: Expose earned certificates and certificate viewing capabilities to authenticated learners.

Acceptance Criteria:
- Users can access a list of available certificates.
- Certificate records load from backend services.
- Certificate viewing works on supported client devices.
- Certificate-related notifications route users correctly when applicable.

## EPIC-07 Realtime Notifications and Engagement
Description: Deliver realtime notifications and payment/order status updates using Socket.IO integration.

Acceptance Criteria:
- Notification dropdown syncs current items and unread counts.
- Users can mark single or all notifications as read.
- Notification links open the relevant destination.
- Payment/order approval events can update the UI without full reload.

## EPIC-08 SEO, SSR, and Content Delivery
Description: Maintain a high-performing, SEO-ready frontend for public pages and dynamic metadata generation.

Acceptance Criteria:
- Public pages expose route-level metadata and canonical URLs.
- Sitemap and robots output are available through frontend routes.
- Structured data is generated for supported content types.
- SSR is applied on pages where SEO and first-render content matter.
- User-sensitive pages avoid unsafe caching.

## EPIC-09 Support, Legal, and Informational Content
Description: Deliver non-learning but business-critical pages such as contact, support submission, legal pages, about content, and blog experiences.

Acceptance Criteria:
- Contact and support flows are accessible and submit valid payloads.
- Terms and privacy pages are available and localized.
- Blog listing and blog detail pages are browsable and metadata-enabled.
- Informational pages support acquisition and trust-building goals.
