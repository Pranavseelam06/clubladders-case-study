# Performance

ClubLadders is deployed as a production web application with a Next.js frontend, FastAPI backend, PostgreSQL database, and Redis-backed caching/session infrastructure.

## Production Web Performance

Initial production analytics showed:

* 67 visitors
* 1,441 page views
* 99 desktop Real Experience Score
* 1.92s Largest Contentful Paint
* 64ms Interaction to Next Paint
* 0 Cumulative Layout Shift

These numbers were measured during the first tracked week after launch while preparing for the August 2026 club pilot rollout.

## Frontend Performance Goals

The frontend is designed to keep common user flows fast:

* landing page load
* login flow
* club dashboard navigation
* leaderboard viewing
* match recording
* tournament navigation

## Backend Performance Goals

The backend is designed around:

* fast authentication checks
* efficient club and membership queries
* consistent match submission
* reliable leaderboard updates
* safe transaction handling
* low-latency API responses

## Redis Usage

Redis is used for caching/session-related infrastructure to reduce unnecessary database load and improve request performance.

## Areas Measured

Current or planned performance metrics include:

* page views
* visitors
* bounce rate
* frontend loading metrics
* API latency
* database query latency
* error rate
* cache hit rate
* match submission time
* leaderboard query time

## Future Improvements

Planned performance improvements:

* Add backend API p95 and p99 latency tracking
* Add structured product analytics events
* Add query indexes for leaderboard and match-history queries
* Add Redis cache metrics
* Add uptime and error-rate monitoring
* Add load testing for common authenticated user flows