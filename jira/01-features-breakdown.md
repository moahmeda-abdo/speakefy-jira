# Speakefy Frontend Features Breakdown

## Authentication
### Login
Description: Email/password login with field-level validation, backend error mapping, cookie persistence, and user-state refresh.
Business value: Enables secure access to paid and personalized learning areas.

### Signup
Description: Email signup with validation, country/phone capture, terms and privacy consent, cookie persistence, and onboarding redirection.
Business value: Converts visitors into registered users and prepares them for subscription and learning journeys.

### Google OAuth
Description: Social sign-in/sign-up via Google popup/provider flow with auth-success token reconciliation.
Business value: Reduces registration friction and improves conversion rate.

### OTP Login and OTP Signup
Description: Dedicated OTP flows for authentication continuation and verification.
Business value: Supports flexible authentication journeys and improves completion rates for multi-step auth.

### Password Recovery
Description: Forget-password and reset-password flows with guided user recovery screens.
Business value: Reduces churn caused by account access issues.

### Auth Route Protection
Description: Middleware-based route handling using locale-aware public/private navigation rules and JWT cookie checks.
Business value: Protects authenticated areas while preserving localized UX.

## Courses and Learning
### Home Course Discovery
Description: Homepage sections surface featured learning content, search, course cards, and CTA pathways.
Business value: Improves first-session engagement and course discovery.

### Course Search
Description: Search page with keyword, category, and level filters.
Business value: Helps users find relevant content faster, increasing course views and enrollments.

### Categories and Interest-Based Suggestions
Description: Category pages and suggested courses based on user interests.
Business value: Personalizes content discovery and increases conversion into course engagement.

### Course Details
Description: SSR course pages with SEO metadata, course overview, instructor info, stats, share actions, subscription CTA, and enrolled-state rendering.
Business value: Central conversion page for enrollment and subscription decisions.

### Enrollment and Access
Description: Course enroll action and subscription-aware access logic.
Business value: Connects monetization to content consumption.

### Learning Content Delivery
Description: Course content tabs, sessions, lecture cards, and video playback.
Business value: Delivers the core educational experience.

### Progress Tracking
Description: Progress persistence for courses and lectures, including resumed playback behavior and progress dashboards.
Business value: Increases learner retention and supports measurable learning outcomes.

### Quizzes
Description: Quiz start, answer submission, progression, and result display within course context.
Business value: Reinforces learning and supports completion signals.

### Notes
Description: In-course note creation, editing, listing, and deletion tied to lessons.
Business value: Improves learning effectiveness and perceived product value.

### Wishlist / Saved Courses
Description: Save/unsave course interactions across cards and saved-courses listing.
Business value: Creates a return path for undecided users and improves retention.

### Instructor Discovery
Description: Team/instructor pages and instructor-specific course listings.
Business value: Builds trust and helps users choose courses based on instructor profile.

## Payments and Plans
### Pricing and Plan Listing
Description: Pricing page with plan fetching, plan comparison, and subscribe CTA routing.
Business value: Primary monetization entry point.

### Checkout
Description: Subscribe flow with selected plan context, pricing summary, and payment method selection.
Business value: Converts plan intent into purchase completion.

### Coupon Preview
Description: Coupon validation and price recalculation before submission.
Business value: Supports promotions without backend-driven manual intervention in the UI.

### Paymob / Gateway Payments
Description: Gateway-based payment submission and redirect handling for card flows.
Business value: Supports scalable online payment processing.

### Wallet and Instapay Payments
Description: Alternate payment submission with sender details or proof-of-payment upload.
Business value: Expands payment coverage for local market constraints.

### Payment Callback and Order Reconciliation
Description: Callback page, status mapping, support prompts, user refresh, and real-time order approval banner handling.
Business value: Reduces payment uncertainty and improves trust after checkout.

## Dashboard and Account
### Settings / Account Overview
Description: Account overview page with profile snapshot and account settings sections.
Business value: Gives users control over account data and subscription context.

### Edit Account and Profile Photo
Description: Update personal info, upload/change profile photo, and toggle photo visibility.
Business value: Improves identity management and personalization.

### Reset Password from Settings
Description: In-account password reset flow.
Business value: Improves account security and self-service.

### Devices
Description: View logged devices and device metadata.
Business value: Supports account transparency and trust.

### User Insights
Description: Dashboard metrics such as saved courses and learning activity indicators.
Business value: Encourages continued engagement through visible progress.

### Payment History and Billing
Description: Historical payment records and billing-related views inside settings.
Business value: Reduces support dependency for payment questions.

### Progress Page
Description: Searchable and filterable in-progress courses listing.
Business value: Helps learners resume learning quickly.

### Saved Courses Page
Description: Searchable and filterable saved courses listing with removal behavior.
Business value: Supports deferred purchase/learning intent.

## Certificates
### Certificate Listing
Description: Authenticated list of earned certificates fetched from the backend.
Business value: Validates learner achievement and increases completion motivation.

### Certificate Viewing
Description: Client-side certificate display, including PDF viewing support.
Business value: Makes achievements accessible and shareable.

## Notifications
### Realtime Notifications
Description: Socket-based notification sync, unread counts, mark-as-read, and contextual links.
Business value: Increases engagement and keeps users informed about important learning and account events.

### Payment Approval Banner
Description: Real-time order approval visibility and user refresh after payment-related events.
Business value: Improves post-payment confidence and reduces support load.

## SEO and SSR
### Dynamic Metadata
Description: Page-level SEO metadata generated from backend SEO content and route-specific rules.
Business value: Improves discoverability and search result quality.

### Structured Data
Description: Organization, course, website, and blog schema generation.
Business value: Strengthens organic search presence and rich-result eligibility.

### Sitemap and Robots
Description: Sitemap and robots content fetched from backend SEO services.
Business value: Supports crawl management and index coverage.

### SSR-Optimized Public Content
Description: Server-rendered pages for home, pricing, blog, categories, contact, legal, and course detail pages.
Business value: Balances performance, SEO, and content discoverability.
