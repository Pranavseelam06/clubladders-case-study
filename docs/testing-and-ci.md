# Testing and CI

ClubLadders uses pytest and GitHub Actions CI to validate backend workflows against PostgreSQL 16 and Alembic migrations.

## Testing Goals

The test suite is designed to catch issues in core product flows, including:

* authentication/session behavior
* club creation
* club membership
* invite-link onboarding
* match submission
* Elo rating updates
* unclaimed-player claiming
* database migrations

## Integration Testing

Integration tests are especially important because ClubLadders depends heavily on database-backed workflows.

Important flows include:

1. A user joins or creates a club.
2. A club owner adds members.
3. A match is submitted.
4. Elo ratings update.
5. The leaderboard reflects the updated ratings.
6. An unclaimed player later creates an account and claims their history.

## CI Pipeline

GitHub Actions is used to run automated checks.

The CI workflow validates:

* backend tests
* PostgreSQL 16 compatibility
* Alembic migration behavior
* database-backed application logic

## Why This Matters

For a product like ClubLadders, small database bugs can create serious user-facing issues:

* wrong leaderboard rankings
* duplicate match records
* lost player history
* invalid club membership state
* broken tournament state

Testing helps protect the most important product workflows before deployment.

## Future Improvements

Planned testing improvements:

* Add more tests for tournament workflows
* Add tests for invite-link expiration and regeneration
* Add tests for race conditions in match submission
* Add frontend smoke tests
* Add test coverage reporting
* Add load tests for authenticated API routes

