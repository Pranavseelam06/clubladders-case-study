# Database Design

ClubLadders uses PostgreSQL with SQLAlchemy and Alembic migrations to support multi-sport club management, match tracking, Elo ratings, leaderboards, tournaments, and player history.

The production source code is private.

## Design Goals

The database was designed around five goals:

1. Support multiple sports and club formats.
2. Allow clubs to add players before every player has registered.
3. Preserve Elo ratings and match history across account creation.
4. Keep match submission and rating updates consistent.
5. Make leaderboard, rating-history, and tournament queries efficient enough for real club usage.

## Core Entities

The main entities are:

* **Users**: registered users authenticated through Google OAuth.
* **Clubs**: sports clubs or groups using ClubLadders.
* **Memberships**: player records within a club.
* **Matches**: recorded match results.
* **Rating History**: historical Elo changes over time.
* **Invite Links**: club onboarding links.
* **Tournaments**: single-elimination, round-robin, or other tournament workflows.
* **Tournament Entries**: players or teams participating in tournaments.
* **Unclaimed Players**: placeholder players created before a real user registers.


## Unclaimed Player System

A key design challenge was supporting real club workflows where a club owner may need to add players before every player has created an account.

For example, a club may want to record matches for a player who has not signed in yet. ClubLadders supports this through an unclaimed-player system.

A membership can represent either:

* a registered user, or
* an unclaimed player name

This allows clubs to start recording matches immediately while still preserving future account ownership.

## XOR CHECK Constraint

To prevent invalid membership states, the membership table uses an XOR-style constraint.

A membership should have either:

* `user_id` set and `unclaimed_name` empty, or
* `unclaimed_name` set and `user_id` empty

but not both.

Conceptually:

```sql
CHECK (
    (user_id IS NOT NULL AND unclaimed_name IS NULL)
    OR
    (user_id IS NULL AND unclaimed_name IS NOT NULL)
)
```

This keeps the data model consistent and prevents a player record from being both claimed and unclaimed at the same time.

## Atomic Claim Transaction

When an unclaimed player creates an account, the claim process must preserve the player’s existing club history.

The claim transaction updates the membership from an unclaimed player to a registered user while preserving:

* current Elo rating
* wins and losses
* match history
* rating-history records
* leaderboard position

This update is handled atomically so the system does not end up in a partial state where an account is linked but historical data is lost or inconsistent.

## Match Submission and Elo Updates

Match submission is one of the most important database workflows.

A typical match submission must:

1. Validate that all players belong to the club.
2. Store the match result.
3. Calculate Elo changes.
4. Update player ratings.
5. Add rating-history records.
6. Refresh leaderboard data through updated membership records.

Because a single match affects multiple players, the rating update should be handled as one consistent database operation.

## Rating History

ClubLadders stores rating history separately from the current membership rating.

This makes it possible to show:

* player rating graphs
* match-by-match rating changes
* historical performance trends
* win-probability features based on prior match data

The current rating is stored on the membership for fast leaderboard queries, while historical ratings are stored in rating-history records for analytics and visualization.

## Tournament Data

The database supports tournament-related records such as:

* tournament format
* tournament status
* entries
* seeds
* tournament match results

## Migrations

Alembic is used to manage schema changes over time.

This is important because ClubLadders has grown from basic club/match tracking into a broader platform with:

* invite links
* unclaimed players
* rating history
* tournaments
* owner controls
* privacy settings
* match-submission controls
* analytics features

Using migrations makes database changes versioned, repeatable, and safer to deploy.

## Future Improvements

Potential future database improvements include:

* analytics event tracking
* stricter tournament state constraints
* archived seasons
* audit logs for match edits or deletions
* background jobs for heavier analytics
* more detailed query performance monitoring
