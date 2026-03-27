# Speakefy Project Overview

## Product Summary
Speakefy is a production English-learning and LMS web platform that helps learners discover courses, subscribe to learning plans, consume course content, track progress, and receive completion certificates. The frontend is built with Next.js App Router and is optimized for server-rendered, SEO-friendly delivery across public acquisition pages and authenticated learning flows.

From a business perspective, the platform combines marketing, conversion, subscription, and learning operations in one experience. Public pages support acquisition and discovery, while authenticated areas support retention, engagement, and monetization.

## Target Users
### Students
- Discover courses, plans, and instructors.
- Register, log in, and recover access.
- Subscribe to plans and complete payment.
- Enroll in courses, watch lessons, take quizzes, save notes, and track progress.
- View saved courses, notifications, and earned certificates.

### Admins / Operations
- Manage SEO content and public content surfaced through backend APIs.
- Monitor subscription and payment outcomes through integrated frontend workflows.
- Support learners through support and contact channels.

### Instructors / Content Contributors
- Appear in instructor/team listings and course associations.
- Contribute to learning credibility through profile and course presence.

## Core Business Goals
- Acquire users through SEO-optimized public pages.
- Convert visitors into registered users and paid subscribers.
- Increase learner retention through progress tracking, saved courses, notifications, and personalized recommendations.
- Support completion outcomes through quizzes, notes, certificates, and account insights.
- Reduce payment friction through multiple payment methods and callback/reconciliation flows.

## Frontend Scope
The current frontend includes these major domains:
- Authentication: login, signup, OTP, password recovery, Google OAuth, auth success handoff.
- Course discovery: home, categories, search, instructor courses, suggested courses.
- Learning experience: course details, enroll/subscribe CTA, lesson progress, notes, quizzes, video player.
- Subscription and checkout: pricing, plan selection, coupon preview, Visa gateway, wallet, Instapay, callback handling.
- Learner account area: progress, saved courses, settings, payment history, devices, profile management.
- Completion and engagement: certificates, notifications, payment approval banners, support.
- Content and SEO: blog, legal pages, about, contact, sitemap, robots, metadata generation.

## High-Level Frontend Architecture
### Rendering Model
- Next.js App Router with SSR-heavy page delivery.
- Dynamic metadata generation per route for SEO pages.
- Force-dynamic rendering used for user-sensitive course flows where caching is not safe.
- Client components used for interactive workflows such as auth forms, notifications, payment forms, filters, and account editing.

### Integration Model
- Backend access goes through an API Gateway using Axios-based request wrappers.
- Authentication relies on JWT stored in cookies and user hydration into client-side Zustand stores.
- Real-time updates are handled through Socket.IO for notifications and order approval events.
- Media and uploaded assets are resolved through backend media endpoints.

### State Management
- Zustand stores manage cross-page client state such as user profile, course progress, filters, payment selection, and auth form state.
- Server-side page components fetch initial data for route-level rendering.
- Client components handle local interaction state, validation feedback, and optimistic updates.

### Internationalization
- Locale-aware routing is implemented with `next-intl`.
- Middleware injects locale handling and route protection logic.
- Public and authenticated pages are both localized.

## Architecture Diagram Narrative
- Public entry routes drive SEO traffic into home, pricing, categories, blog, and course detail pages.
- Authenticated users pass through cookie-based route handling and user-store hydration.
- Learning pages consume course, notes, quiz, and progress APIs.
- Checkout pages consume plans, coupon, payment, upload, and callback APIs.
- Realtime sockets update notification state and payment approval banners without full page refresh.
