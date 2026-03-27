# Speakefy Sprint Plan

## Planning Assumptions
- Sprint length: 2 weeks
- Team focus: Frontend delivery aligned with an existing production backend
- Priority model: MVP first, then retention, then optimization and platform hardening

## MVP Definition
The MVP for Jira migration and delivery planning should cover:
- Authentication and session handling
- Course discovery and course detail
- Pricing, checkout, and payment callback
- Core learning access with progress tracking
- Essential account/settings visibility
- SEO-critical public pages

## Sprint 1
Goal: Stabilize access, route protection, and core public acquisition flows.

Scope:
- EPIC-01 Authentication and Access Management
- EPIC-08 SEO, SSR, and Content Delivery
- EPIC-09 Support, Legal, and Informational Content

Primary outcomes:
- Login, signup, Google OAuth handoff, password recovery
- Middleware route protection and locale behavior
- Metadata, sitemap, robots, and public content readiness

## Sprint 2
Goal: Deliver course discovery and conversion entry points.

Scope:
- EPIC-02 Course Discovery and Search
- EPIC-04 Subscription, Checkout, and Payments part 1

Primary outcomes:
- Search, categories, interest-based suggestions, course detail
- Pricing page and plan-selection entry into checkout

## Sprint 3
Goal: Complete paid conversion flow and subscription outcome handling.

Scope:
- EPIC-04 Subscription, Checkout, and Payments part 2
- EPIC-07 Realtime Notifications and Engagement part 1

Primary outcomes:
- Checkout methods, coupon preview, uploads, callback states
- Payment approval banner and order-status synchronization

## Sprint 4
Goal: Deliver core learner consumption experience.

Scope:
- EPIC-03 Learning Experience and Progress

Primary outcomes:
- Course sessions and content tabs
- Video player progress persistence
- Quiz flow
- Notes workflow

## Sprint 5
Goal: Deliver learner self-service and retention features.

Scope:
- EPIC-05 Learner Dashboard and Account Management
- EPIC-07 Realtime Notifications and Engagement part 2

Primary outcomes:
- Settings, profile editing, devices, payment history
- Progress page, saved courses page
- Realtime notification center

## Sprint 6
Goal: Complete achievement and post-MVP polish.

Scope:
- EPIC-06 Certificates and Achievement Access
- Hardening tasks from prior epics

Primary outcomes:
- Certificate listing and viewing
- QA closure, responsiveness fixes, SEO verification, performance tuning

## Priority Order
1. Authentication and route protection
2. SEO/public acquisition pages
3. Course discovery and course detail
4. Pricing and checkout
5. Learning consumption and progress
6. Account dashboard and retention features
7. Certificates and hardening

## Jira Usage Recommendation
- Create one Epic per document entry in `02-epics.md`.
- Create Stories from `03-user-stories.md` and assign them to the sprint above.
- Create subtasks from `04-tasks-breakdown.md` under each Story.
- Keep cross-cutting QA, localization, and performance tasks visible as sprint tasks, not hidden implementation notes.
