# Speakefy User Stories

## EPIC-01 Authentication and Access Management
### US-01 Login with Email and Password
As a student, I want to log in with my email and password, so that I can access my courses and account.

Acceptance Criteria:
- Given I am on the login page, when I submit valid credentials, then I am authenticated and redirected to the platform.
- Given backend validation returns field errors, when login fails, then the related fields show the correct error messages.
- Given login succeeds, when the response includes token and user data, then the frontend stores the session and refreshes user state.

### US-02 Register a New Account
As a visitor, I want to create an account, so that I can start using Speakefy.

Acceptance Criteria:
- Given I am on the signup page, when I complete all required fields and accept legal consents, then my account is created successfully.
- Given required fields are missing or invalid, when I submit the form, then I see validation feedback.
- Given signup succeeds, when the account is created, then I am signed in and redirected to onboarding or interest selection.

### US-03 Sign In with Google
As a visitor, I want to sign in with Google, so that I can access the platform faster.

Acceptance Criteria:
- Given I choose Google sign-in, when provider authentication succeeds, then the auth-success page finalizes my session.
- Given the provider flow does not return valid session data, when the handoff fails, then I see an error state and a path back to login.

### US-04 Recover a Forgotten Password
As a student, I want to recover my password, so that I can regain account access without support intervention.

Acceptance Criteria:
- Given I request password recovery, when I submit a valid identifier, then the recovery request is sent successfully.
- Given I open the reset flow with a valid context, when I submit a new password, then my password is updated.

## EPIC-02 Course Discovery and Search
### US-05 Search for Courses
As a student, I want to search and filter courses, so that I can quickly find relevant learning content.

Acceptance Criteria:
- Given I am on the search page, when I enter a keyword, then matching courses are shown.
- Given filters are selected, when results load, then the results reflect the selected category and level.

### US-06 Browse Courses by Category or Interest
As a student, I want to browse curated course groups, so that I can discover content aligned with my goals.

Acceptance Criteria:
- Given I visit a category page, when it loads, then category-relevant courses are displayed.
- Given I have selected interests, when suggested courses load, then the content reflects those interests where backend data exists.

### US-07 Review Course Details Before Enrollment
As a student, I want to view a course detail page, so that I can decide whether to enroll or subscribe.

Acceptance Criteria:
- Given I open a course page, when data exists, then I can view course overview, instructor, and key stats.
- Given I am not eligible to access content, when I review the page, then I see the correct subscribe or enroll CTA.

## EPIC-03 Learning Experience and Progress
### US-08 Continue Learning from My Last Progress
As a student, I want my course progress to be tracked, so that I can resume learning without losing my place.

Acceptance Criteria:
- Given I am enrolled in a course, when I complete or partially watch lessons, then progress is updated.
- Given I return to a course, when prior progress exists, then the frontend restores the relevant state where supported.

### US-09 Take Course Quizzes
As a student, I want to complete quizzes, so that I can validate my understanding.

Acceptance Criteria:
- Given a course has a quiz, when I start it, then the quiz session initializes successfully.
- Given I answer questions, when I proceed, then my answers are submitted and progress moves forward.
- Given I finish the quiz, when it completes, then I can see the result state.

### US-10 Save Learning Notes
As a student, I want to save notes while studying, so that I can revisit key information later.

Acceptance Criteria:
- Given I am in a supported lesson context, when I add a note, then it is saved and shown in my notes list.
- Given I edit or delete a note, when the action succeeds, then the UI reflects the updated state.

### US-11 Save Courses for Later
As a student, I want to save courses to my list, so that I can revisit them later.

Acceptance Criteria:
- Given I toggle save on a course card, when the request succeeds, then the saved state updates immediately.
- Given I am on the saved courses page, when I remove a saved item, then it disappears from the list.

## EPIC-04 Subscription, Checkout, and Payments
### US-12 Compare Subscription Plans
As a visitor, I want to compare plans, so that I can choose the right subscription.

Acceptance Criteria:
- Given I visit pricing, when plans load, then I can review available plan options and features.
- Given I select a plan, when I proceed, then the chosen plan is carried into checkout.

### US-13 Complete Checkout with Available Payment Methods
As a student, I want to pay using a supported method, so that I can activate my subscription.

Acceptance Criteria:
- Given I am on checkout, when I choose a supported payment method, then the form adapts to that method.
- Given I submit valid payment data, when the backend accepts the request, then I am redirected or shown the next required step.

### US-14 Apply a Coupon
As a student, I want to apply a coupon code, so that I can receive the correct promotional price.

Acceptance Criteria:
- Given I enter a valid coupon, when the preview call succeeds, then the updated pricing is shown.
- Given the coupon is invalid, when I apply it, then I receive a clear error response.

### US-15 Understand My Payment Outcome
As a student, I want to see the result of my payment attempt, so that I know what to do next.

Acceptance Criteria:
- Given I return from a payment provider, when callback status is resolved, then I see the correct success, pending, or failure message.
- Given payment affects my subscription, when reconciliation completes, then my user state refreshes.

## EPIC-05 Learner Dashboard and Account Management
### US-16 Manage My Profile
As a student, I want to update my account information, so that my profile stays accurate.

Acceptance Criteria:
- Given I open settings, when profile data loads, then I can view my current account information.
- Given I edit supported fields, when I save, then the backend update is reflected in the UI.

### US-17 Review My Learning Dashboard
As a student, I want to review my progress and saved content, so that I can continue learning efficiently.

Acceptance Criteria:
- Given I open progress, when data exists, then I can search and filter in-progress courses.
- Given I open saved courses, when data exists, then I can search and filter saved items.

### US-18 Review My Devices and Payment History
As a student, I want to see device and payment records, so that I can monitor my account activity.

Acceptance Criteria:
- Given I open settings, when device or payment data is available, then it is displayed in the correct section.

## EPIC-06 Certificates and Achievement Access
### US-19 Access My Certificates
As a student, I want to view my earned certificates, so that I can verify my achievements.

Acceptance Criteria:
- Given I have certificates, when I open the certificates page, then my certificate list is displayed.
- Given a certificate can be viewed as a document, when I select it, then the viewer opens correctly.

## EPIC-07 Realtime Notifications and Engagement
### US-20 Receive Realtime Notifications
As a student, I want to receive notifications in real time, so that I stay aware of important updates.

Acceptance Criteria:
- Given I am logged in, when new notifications arrive, then the unread indicator updates.
- Given I open the notification panel, when data syncs, then I see the latest notification items.
- Given I mark notifications as read, when the action completes, then unread counters are updated.

### US-21 Receive Realtime Payment Approval Feedback
As a student, I want payment approval feedback after submitting manual or delayed payment methods, so that I know when my subscription is active.

Acceptance Criteria:
- Given an order approval event is emitted, when the frontend receives it, then the payment approval UI updates without a full page reload.

## EPIC-08 SEO, SSR, and Content Delivery
### US-22 Discover Speakefy Through Search Engines
As a prospective learner, I want public pages to be searchable and informative, so that I can find and evaluate the platform.

Acceptance Criteria:
- Given a public SEO page is requested, when it renders, then route metadata is present.
- Given sitemap and robots routes are requested, when the backend is available, then valid content is returned.

### US-23 Read Public Content Quickly
As a visitor, I want public pages to load with meaningful server-rendered content, so that I can browse without waiting for client hydration.

Acceptance Criteria:
- Given I open a public content page, when the response is rendered, then core content is available on first response.
