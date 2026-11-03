# Testing and CI

ClubLadders uses pytest, GitHub Actions, and migration-backed PostgreSQL integration tests. The private application source is separate from this documentation repository.

## Workflow Coverage

Core checks exercise authentication, club membership, match submission, Elo updates, player claiming, and migrations. Tournament correctness adds setup cutoffs, result corrections, qualification, court conflicts, and concurrent edits. Shared backend rules also support the MCP tools.

The editable assistant evaluation suite records expected documents, expected tools, answerability, and security sensitivity. Automated checks cover tool selection, retrieval inclusion, call limits, and response structure. Groundedness and usefulness still require review.

## Historical Implementation Evidence

The November 3, 2026 handoff reports 84 focused local tests passing across reviewer login, MCP authentication, tournament tools, club-player tools, and quotas. TypeScript checking also passed.

This was a historical focused run, not a fresh full-suite run. Reviewer tests used isolated SQLite, mock email delivery, and a Redis contract fake. They did not verify a live mailbox, real Redis, production reviewer provisioning, or public approval.

Full backend integration tests require a dedicated PostgreSQL/pgvector test database. Test totals are development evidence, not usage metrics or independent security certification. The application tests were not rerun in this case-study-only repository.
