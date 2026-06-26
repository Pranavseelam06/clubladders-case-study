# ClubLadders Case Study

ClubLadders is a multi-sport club platform for match tracking, Elo ratings, leaderboards, and tournament workflows.

## Status

- Live site: https://clubladders.com
- 4 clubs committed to pilot starting August 2026
- Source code is private while the pilot rollout is in progress

## Tech Stack

- Frontend: Next.js, React, TypeScript
- Backend: FastAPI, Python
- Database: PostgreSQL, SQLAlchemy, Alembic
- Caching/Auth: Redis
- Testing: pytest, GitHub Actions
- Deployment: Vercel, Render, Neon
- ML/Data: scikit-learn, pandas

## Key Features

- Google OAuth login
- Invite-link onboarding
- Multi-sport club management
- Match recording
- Elo leaderboard updates
- Tournament workflows
- Unclaimed-player claiming system
- Rating-history graphs
- Logistic-regression win-probability feature

## Engineering Highlights

- Designed PostgreSQL schema with Alembic migrations
- Used XOR CHECK constraints for data integrity
- Implemented atomic claim transactions to preserve Elo and match history
- Added pytest integration tests with PostgreSQL 16 in GitHub Actions CI
- Used Redis-backed caching/session infrastructure

## Early Traction

- 4 clubs committed to pilot starting August 2026
- 67 visitors and 1,441 page views in the first measured week
- 99 desktop Real Experience Score
- 1.92s LCP, 64ms INP, 0 CLS