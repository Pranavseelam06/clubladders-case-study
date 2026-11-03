# ClubLadders Case Study

Built and deployed ClubLadders, a full-stack sports club platform for match tracking, player Elo ratings, tournament operations, and club-versus-club challenges. Extended it with a documentation-grounded AI assistant and an authenticated MCP integration that lets ChatGPT retrieve account data and prepare tournament drafts through permission-checked backend tools.

## Status

- Live site: [clubladders.com](https://www.clubladders.com)
- ChatGPT MCP integration: pending approval, as reported by the creator on November 3, 2026
- Production source code is private; this repository documents the product and engineering decisions

## Tech Stack

- Frontend: Next.js App Router, React, TypeScript, Tailwind CSS
- Backend: FastAPI, Python, SQLAlchemy
- Database: PostgreSQL, Alembic migrations, pgvector
- Cache and usage controls: Redis
- Authentication: Google OAuth and signed session cookies; scoped OAuth authorization for MCP
- AI: OpenAI embeddings, structured responses, retrieval, and authenticated tool calling
- MCP: Python SDK, stateless Streamable HTTP, authorization-code flow with S256 PKCE
- Testing and delivery: pytest, GitHub Actions, PostgreSQL integration tests, frontend checks
- Deployment: Vercel frontend and Render backend

## Product Workflows

Clubs can record singles and doubles matches, track Elo history, manage seasons, and add named players before those players register. Claiming a player profile preserves existing ratings and match history. Club owners can delegate administration, while backend permissions and plan limits govern sensitive operations.

Tournament formats include single elimination, double elimination, round robin, Swiss, groups-to-knockout, and main/first-match consolation. Organizers can prepare participants, manage courts, review qualifiers, correct results, and share public spectator views. Squads and club challenges extend competition beyond an individual club, with separate ratings for individual players, general club challenges, and squad-season challenges.

## Engineering Highlights

### Keeping tournaments consistent as organizers make changes

Tournament setup stays editable until the first match starts or a result is recorded. Fixture rebuilding is atomic, and the first-play cutoff remains permanent even if later results or court assignments change. Result corrections recalculate affected downstream fixtures and ratings; controlled reopening allows further result edits without reopening initial setup.

Court assignment checks for overlapping participants, including doubles partners. Concurrent edits distinguish a stale result for the same match from valid changes to different matches. Public views poll every 12 seconds and the organizer board every 10 seconds, with immediate refresh after local changes.

### Grounding an assistant in documentation and account data

The website assistant uses pgvector retrieval for product guidance and authenticated tools for personal ratings and matches. Backend authentication supplies identity; application code supplies club context. The model does not select the account it acts for.

The assistant uses structured responses, a final refinement call, and bounded model/tool calls. Evaluation cases and request metadata help investigate retrieval, tool selection, latency, and failures. These safeguards support review and debugging; they do not establish perfect grounding or resistance to prompt injection.

### Extending the backend through MCP

The ChatGPT integration exposes five tools: read personal ratings, search documentation, create tournament drafts, add existing players to drafts, and create named club player profiles. Shared backend helpers enforce club permissions, capacity limits, and tournament rules. Draft creation and roster additions use one transaction.

OAuth consent binds access to the signed-in account and requested scopes. S256 PKCE protects the code exchange; stored authorization codes and bearer tokens are hashed. Requests check token validity, revocation, scope, and current permissions. Write tools support preview and confirmation, but backend authorization remains the enforcement boundary.

The integration cannot build brackets, start tournaments, assign courts, record results, delete players, or send invitations. Its public-submission package and restricted reviewer login were prepared; approval is pending.

## Outcomes and Evidence

The creator confirmed 200 players whose games have been recorded. This counts players, including those without login accounts; it is not a registered-user or active-user count. The measurement date remains unconfirmed.

A historical focused implementation run reported 84 passing tests covering reviewer login, MCP authentication, tournament tools, club-player tools, and quotas, plus a passing TypeScript check. These are supplied development results, not checks rerun in this case-study repository or a production certification.

## Learning

The central engineering challenge grew from storing match results into preserving consistent rules across organizer workflows, an in-app assistant, and an external assistant connection. Reusing backend operations kept permission and tournament logic in one place. Separating documentation retrieval from authenticated account tools made identity and data boundaries explicit, while evaluation and request measurements made assistant behavior easier to inspect.

## Further Detail

- [Database design and transaction boundaries](docs/database-design.md)
- [AI assistant and MCP architecture](docs/ai-and-mcp.md)
- [Testing and evidence](docs/testing-and-ci.md)
- [Performance and observability](docs/performance.md)
- [Product metrics and counting definitions](docs/product-metrics.md)

This update is based on the creator's November 3, 2026 development handoff and follow-up confirmations. The private application source and production deployment were not independently audited for this update.
