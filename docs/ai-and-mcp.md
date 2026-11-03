# AI Assistant and MCP Architecture

ClubLadders has two assistant entry points: a website assistant and a ChatGPT MCP integration. They share backend capabilities but have separate authentication paths, scopes, and usage limits. This description reflects the November 3, 2026 development handoff.

## Website Assistant

Seven product guides cover ratings, match recording, membership, tournaments, authentication, match editing, and squads. Ingestion chunks documents and stores OpenAI `text-embedding-3-small` embeddings at 384 dimensions in PostgreSQL with pgvector. An owner interface supports ingestion, replacement, re-embedding, and deletion; changing a source file alone does not update stored embeddings.

Retrieval selects up to two chunks and truncates assembled documentation context to 12,000 characters. Authenticated tools supply personal and club-specific ratings, recent matches, and match statistics. Backend authentication determines identity, and application code determines club context.

Structured responses and a final refinement call aim to keep answers clear and grounded. Each request allows at most four model calls, including refinement, and six tool calls. Documents, history, and tool results are treated as untrusted reference material. Missing documentation should lead to an acknowledgment of uncertainty.

## History and Usage

Completed exchanges are stored per account. Follow-ups retrieve the last 10 messages plus the current question. Conversations expire after seven days of inactivity and are excluded from retrieval before cleanup removes them. This message window is not a fixed token budget.

Ordinary website users have a 500-character question limit, a 10-second cooldown, and 10 submitted questions per UTC day. Public beta access can be disabled while retaining superadmin access. Keyed email fingerprints with limited retention help prevent account deletion from resetting quotas.

## ChatGPT Tools

| Tool | Capability | Scope |
| --- | --- | --- |
| `get_my_ratings` | Read the connected account's club ratings | `ratings:read` |
| `search_clubladders_docs` | Retrieve public documentation passages | `docs:read` |
| `create_tournament` | Create an editable draft with optional participants | `tournaments:create` |
| `add_tournament_players` | Add existing club players to a draft | `tournaments:create` |
| `add_club_players` | Create named club player profiles | `players:create` |

The MCP server uses stateless Streamable HTTP mounted in FastAPI. ChatGPT initiates requests; there is no permanent per-user background connection. Shared backend helpers enforce website rules, with draft creation and roster additions committed in one transaction. Missing settings and ambiguous names produce follow-up information.

Write tools support preview and confirmed calls. This is an interaction convention, not proof of human approval. Scopes and current backend permissions enforce authorization. Player creation accepts up to 50 names, skips existing names case-insensitively, checks capacity, and creates no login accounts.

MCP roster editing is draft-only, even though the website supports setup edits after bracket creation until first play. The tools cannot build brackets, start play, assign courts, record results, delete players, or send invitations.

## Identity and Authorization

The authorization-code flow requires a registered client, exact approved callback, requested scopes, resource binding, and S256 PKCE. A browser-bound consent page connects the grant to the authenticated ClubLadders account. ChatGPT does not supply an account ID to impersonate.

One-time codes are exchanged using the original PKCE verifier. The server issues opaque bearer tokens and stores hashes of codes and tokens. Requests check expiration, revocation, client/resource binding, account eligibility, and tool scopes; writes also check current club permissions and plan limits. Tokens expire after one hour, and profile settings allow revocation. Refresh tokens and dynamic registration are not implemented.

PKCE and credential hashing serve different purposes. Normal browser sessions use signed cookies.

## Separate MCP Limits

Documentation search has a global 10-second cooldown and 50-request UTC-day budget while Redis is healthy. An atomic database fallback has an independent 50/day budget, so combined usage across both stores can reach 100/day.

Tournament and club-player mutations each have per-account Redis guards of five per minute. Writes fail closed when Redis is unavailable. These per-tool controls do not establish universal pre-authentication throttling for the mounted MCP application.

## Submission and Reviewer Access

The creator reports that the ChatGPT integration is pending approval. A portable plugin package, review cases, and domain-verification endpoint were prepared. A development connection does not make the integration publicly discoverable.

A restricted reviewer email-code login was implemented, disabled by default. Browser-bound, single-use codes expire after 10 minutes; only keyed hashes are stored in Redis. Attempt limits and sending limits constrain retries, and Redis failure blocks login. Signing in preserves a pending MCP request without automatically granting consent.

A separate setup script creates fictional demo data. Production provisioning and live email delivery were not verified in the handoff. Publication review also had an unresolved question about children's personal information in guest rosters; this case study makes no complete privacy-compliance claim.
