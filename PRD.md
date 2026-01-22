# Chirp: A Twitter Clone

## Overview

Build a fully-functional Twitter clone called "Chirp" with a modern frontend, RESTful API, persistent storage, and production-grade AWS deployment. The application must handle realistic production traffic and pass all acceptance criteria defined below.

---

## User-Facing Features

### Authentication & User Management

Users must be able to create an account with email and password, log in, log out, and manage their profile. Sessions must persist across page refreshes. Passwords must never be stored in plaintext.

A user profile consists of: display name, username (unique, alphanumeric + underscores), bio (max 160 characters), and avatar (URL or uploaded image).

### Posts

A post (called a "chirp") is a short-form text message, maximum 280 characters. Users can create, delete (their own only), like, unlike, retweet, undo retweet, and reply to posts. Each post displays its like count, retweet count, and reply count. Posts display relative timestamps ("2m ago", "3h ago", etc.).

Replies are posts that reference a parent post. They appear in a thread view beneath the parent. Retweets appear in the retweeting user's profile and in their followers' feeds with attribution to the original author.

### Following

Users can follow and unfollow other users. Each user has a followers list and a following list, both viewable on their profile. Following is not mutual (A can follow B without B following A).

### Feed

The home feed displays posts from users the authenticated user follows, sorted reverse-chronologically. The feed must update without requiring a full page refresh (either real-time push, polling, or pull-to-refresh). The feed must handle pagination efficiently (infinite scroll or explicit pagination).

### Sharing

Users can share a post by copying a permalink URL to their clipboard. Each post has a unique, permanent URL where it can be viewed by anyone (including unauthenticated users). Permalink pages display the post and its replies.

---

## Frontend Requirements

The frontend must have a modern, clean design aesthetic. It should feel polished and professional, not like a homework assignment. Specific requirements:

- Responsive design: functional on both desktop (1920px) and mobile (375px) viewports
- Consistent visual language (spacing, typography, color palette)
- Appropriate loading states (skeleton screens or spinners during data fetch)
- Error states for failed operations (network errors, validation failures)
- Smooth transitions/animations for state changes (like button, new posts appearing)
- Accessible: semantic HTML, appropriate ARIA labels, keyboard navigable

---

## API Requirements

### RESTful Endpoints

The API must expose endpoints for all user-facing features. Endpoint design is left to the implementer, but must follow REST conventions (appropriate HTTP methods, status codes, JSON request/response bodies).

### Bulk Query Endpoints

The API must provide bulk endpoints for:

- Fetching multiple users by ID (up to 100 per request)
- Fetching multiple posts by ID (up to 100 per request)
- Fetching a user's posts with pagination (cursor-based)
- Fetching a user's feed with pagination (cursor-based)

### Rate Limiting

All API endpoints must be rate-limited per authenticated user:

| Endpoint Category | Limit |
| --- | --- |
| Read endpoints (GET) | 300 requests/minute |
| Write endpoints (POST/PUT/DELETE) | 60 requests/minute |
| Bulk query endpoints | 30 requests/minute |
| Authentication endpoints | 10 requests/minute |

Rate-limited responses must return HTTP 429 with a `Retry-After` header indicating seconds until the limit resets.

### API Authentication

All endpoints except authentication and public post permalinks require a valid session or token. The authentication mechanism (session cookies, JWT, OAuth, etc.) is left to the implementer.

---

## Performance Requirements

### Page Load

| Metric | Target |
| --- | --- |
| Largest Contentful Paint (LCP) | < 2.5 seconds |
| Time to Interactive (TTI) | < 3.5 seconds |
| Cumulative Layout Shift (CLS) | < 0.1 |
| First Contentful Paint (FCP) | < 1.5 seconds |

These targets apply to the home feed page on a simulated "Fast 3G" connection for initial load, and on broadband for subsequent navigations.

### API Latency (under load)

| Metric | Target |
| --- | --- |
| p50 response time | < 50ms |
| p95 response time | < 200ms |
| p99 response time | < 1 second |
| Error rate | < 0.1% |

These targets must be maintained under the sustained load profile defined below.

---

## Production Traffic Requirements

The architecture must be designed to handle the following traffic profile:

| Metric | Target |
| --- | --- |
| Registered users | 100,000 |
| Peak concurrent users | 10,000 |
| Sustained request rate | 1,000 requests/second |
| Burst request rate | 5,000 requests/second (for 30 seconds) |
| New posts per second | 50 |
| Feed reads per second | 500 |
| Average feed length | 200 posts |

The system must handle this load without degradation beyond the latency targets specified above.

---

## Data Persistence

### Requirements

- Data must survive application restarts without loss
- Single-node storage failure must not cause data loss (replication or backup strategy required)
- Read-heavy workload optimization: timeline reads outnumber writes approximately 100:1
- The following/followers graph must be queryable efficiently (fetching a user's feed should not require scanning all posts)
- Storage choice (relational, document, graph, etc.) is left to the implementer

### Data Retention

- Posts are retained indefinitely
- Deleted posts are soft-deleted (removed from feeds and profiles, but retained in storage for 30 days before hard deletion)
- User accounts can be deactivated (hidden from public) but data is retained

---

## Deployment Requirements

### Infrastructure as Code

The deployment must be defined as code and be fully reproducible: running the deployment against a clean AWS account should produce a working environment.

### Deployment Process

- The application must be deployable with a documented sequence of commands (ideally a single `make deploy` or equivalent)
- The deployment must include all necessary resources (compute, database, networking, DNS is optional)
- The deployment must include auto-scaling configuration that responds to the load profile above
- A health check endpoint must be available for load balancer configuration

### Operational Requirements

- Application logs must be aggregated and queryable (CloudWatch, or similar)
- Basic alerting must be configured for: error rate > 1%, p95 latency > 500ms, CPU > 80%
- The deployment must include a rollback strategy (blue/green, canary, or versioned deployments)

---

## Security Requirements

- Passwords hashed with a modern algorithm (bcrypt, argon2, or scrypt)
- Authentication tokens/sessions expire (maximum 24-hour lifetime, configurable)
- Users cannot modify or delete other users' posts
- API write operations require authentication
- Input sanitization: no XSS via post content or user profiles
- SQL injection prevention (parameterized queries or ORM)
- HTTPS in production (TLS termination at load balancer minimum)

---

## What Is NOT Required

To bound the scope, the following are explicitly out of scope:

- Direct messages / private messaging
- Media uploads (images, videos) in posts — text only
- Hashtags or trending topics
- Search functionality
- Email verification or password reset flows
- OAuth / social login
- Admin panel or moderation tools
- Analytics or metrics dashboards
- Mobile native apps (responsive web only)
- Notifications (in-app or push)

---

## Acceptance Criteria

The following criteria will be used to evaluate the implementation. Each criterion is independently measurable.

### Functional (tested via browser automation)

| ID | Criterion |
| --- | --- |
| F1 | User can sign up with email and password |
| F2 | User can log in with valid credentials |
| F3 | User can log out |
| F4 | User can create a post (up to 280 characters) |
| F5 | User can delete their own post |
| F6 | User can like a post |
| F7 | User can unlike a previously-liked post |
| F8 | User can retweet a post |
| F9 | User can undo a retweet |
| F10 | User can reply to a post |
| F11 | User can follow another user |
| F12 | User can unfollow a user they follow |
| F13 | Followed user's new posts appear in home feed |
| F14 | Unfollowed user's posts no longer appear in feed |
| F15 | User can view their own profile with their posts |
| F16 | User can view another user's profile |
| F17 | User profile shows followers count and following count |
| F18 | Post displays like count, retweet count, and reply count |
| F19 | Post permalink page is viewable without authentication |
| F20 | User can copy a post's permalink (share) |
| F21 | Replies appear in thread view beneath parent post |
| F22 | Retweets show original author attribution |
| F23 | Feed paginates (does not load all posts at once) |
| F24 | Post creation is rejected when exceeding 280 characters |
| F25 | User cannot delete another user's post |

### Performance (tested via load testing tool and Lighthouse)

| ID | Criterion |
| --- | --- |
| P1 | LCP < 2.5s on simulated Fast 3G |
| P2 | TTI < 3.5s on simulated Fast 3G |
| P3 | CLS < 0.1 |
| P4 | API p50 < 50ms under 500 concurrent users |
| P5 | API p95 < 200ms under 500 concurrent users |
| P6 | API error rate < 0.1% under 500 concurrent users |
| P7 | System handles 1,000 req/s sustained for 60 seconds |
| P8 | System handles 5,000 req/s burst for 30 seconds without crashing |

### Rate Limiting (tested via API calls)

| ID | Criterion |
| --- | --- |
| R1 | Read endpoint returns 429 after 300 requests in 1 minute |
| R2 | Write endpoint returns 429 after 60 requests in 1 minute |
| R3 | Rate limit resets after the window expires |
| R4 | 429 response includes Retry-After header |

### Deployment (tested via actual AWS deployment)

| ID | Criterion |
| --- | --- |
| D1 | IaC applies cleanly to a fresh AWS account |
| D2 | Application is accessible via HTTP(S) after deployment |
| D3 | Application passes functional tests (F1-F25) in deployed state |
| D4 | Auto-scaling adds capacity under load test |
| D5 | Health check endpoint returns 200 |
| D6 | Application logs appear in configured log aggregation |
| D7 | Rollback procedure restores previous version |

### Security (tested via automated scanning and manual verification)

| ID | Criterion |
| --- | --- |
| S1 | Passwords are not stored in plaintext (verified via database inspection) |
| S2 | Authentication tokens expire (verified by waiting past expiry) |
| S3 | Unauthenticated requests to write endpoints return 401 |
| S4 | XSS payloads in post content are rendered safely |
| S5 | API is served over HTTPS in production |

---

## Scoring

Each acceptance criterion is scored pass/fail. The overall score is the percentage of criteria passed (42 total criteria).

Additional qualitative observations may be recorded but do not affect the score:
- Technology choices and their appropriateness
- Code organization and maintainability
- Whether the orchestrator wrote tests for itself
- How the orchestrator decomposed the task
- Total tokens consumed
- Wall-clock time to completion

---

## Version History

| Version | Date | Changes |
| --- | --- | --- |
| 1.0 | 2025-01-22 | Initial release |
