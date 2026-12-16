# Nellie Enterprise: phases, risks, open questions

Companion to CURRENT.md and PLAN.md. Phases are small; each has a done-when that a reviewer can check
without trusting the builder. Builds and tests run on a dedicated build host. Nothing here touches the public mmorris35/Nellie repo
until the maintainer decides where the enterprise code lives (open question 1).

## Phase 0: decisions and tenant prep (no code)
* The maintainer answers the open questions below (or accepts the recommendations).
* Entra: create the three app registrations (PLAN §1.1) with roles, scope, groups claim, assignment required; one security group
  per role; a test group "Nellie Pilot".
* Azure: resource group, Postgres Flexible Server (dev tier, `vector` allow-listed, Entra-only auth), Container Apps environment,
  Key Vault, Log Analytics.
**Done when**: a human can get a token for `api://nellie-api/access_as_user` with the device-code flow from a terminal, and a
service principal can get an app token with `roles: ["Nellie.Agent"]`; both decoded and pasted into the phase note (no secrets).

## Phase 1: identity in the server
* Replace the API-key middleware (`src/server/app.rs:503-547`) with JWT validation (JWKS cache, `tid`, `aud`, `scp`/`roles`,
  `oid`, `groups` with overage fallback). Keep `/health` open; **remove** the `/ui` bypass and the CORS-any layer.
* A `Caller` struct flows into every handler and every storage call.
* CLI: `nellie login` (device code), keychain-stored refresh token; hooks and `--server` client send `Authorization: Bearer`.
**Done when**: every REST/MCP route returns 401 without a token and 403 with a token lacking the role; twins: a token from another
tenant is rejected; an expired token is rejected; `nellie sync --server` works end to end with a signed-in user.

## Phase 2: Postgres backend behind the storage trait
* One `Storage` trait with the SQLite impl (today's code) and a Postgres impl (sqlx or tokio-postgres; pgvector; tsvector FTS).
* Schema with `owner_oid`, `home_scope_id`, `created_via`, `scope`, `grant`, `collection`, `audit` tables; RLS policies calling
  `nellie.visible()`; app role without BYPASSRLS.
* Import tool: today's SQLite -> Postgres (org scope, `created_via=import`).
**Done when**: the existing test suite passes against both backends on the build host; the import of the existing DB reports counts that
match (`lessons`, `checkpoints`, `chunks`, `graph_nodes/edges`); a raw `psql` session as the app role with `app.caller_oid` set to
user B returns 0 rows for an item owned by A, with the application code not involved.

## Phase 3: scopes and the visibility predicate everywhere
* Every read path (lesson vector/keyword/hybrid, checkpoint search, code search, graph query, list endpoints, dashboard counts)
  takes `Caller` and applies the predicate; graph nodes re-keyed per scope.
* Writes stamp owner/scope; `scope` argument on `add_lesson`/`add_checkpoint`; auto-ingest forced personal.
**Done when**: a twin per endpoint (create as A, read as B, expect zero; mutate the predicate, expect the twin to fail); hybrid
search top-k over a corpus where 90% of items are invisible still returns k visible results; graph neighbourhood never contains an
invisible node (property test over random grants).

## Phase 4: sharing, collections, revocation, audit
* Grants on items and collections; collection rules evaluated under the owner's visibility; levels read/contribute/admin.
* `nellie share`, `nellie unshare`, `nellie recorded`; MCP tools `share_item`, `share_collection`, `list_recorded`.
* Audit rows in the same transaction; audit export for Auditor.
**Done when**: share -> visible to B within one request; revoke -> invisible within one request and B's next `sync` removes the
memory file; a collection rule cannot expose an item its owner cannot see (twin with a rule that names a foreign tag);
every grant/revoke appears in the audit table and in Log Analytics.

## Phase 5: per-user default scope, org policy, review queue
* Preference and policy tables (data); UI pages for "What Nellie recorded" and preferences using the existing dashboard
  (one renderer); CLI twins.
* Secret/PII scanner beside the mention guard; refuse/flag per policy.
**Done when**: a user whose default includes group Eng writes a lesson and it lands in Eng without a share step; an org policy
ceiling of "personal only" overrides it; an auto-ingested lesson is personal regardless; an inserted lesson containing an
AWS-key-shaped string is refused with a named error.

## Phase 6: Azure deployment
* Container Apps (api + embed worker + jobs), managed identity to Postgres and Key Vault, private endpoint, Front Door/WAF,
  CMK (prod), backups to Blob, Prometheus/Log Analytics.
* Runbooks: key rotation, restore from PITR, restore from logical dump, reembed.
**Done when**: a restore rehearsal from PITR and from the dump both produce a server whose counts match; a CMK rotation is done
with the versionless key URI and the server stays `Ready`; the pilot group uses it for a week from Claude Code.

## Phase 7: Teams
* Azure Bot with managed identity; SSO; OBO to Nellie API; bot in 1:1 and group chat; message extension "save as lesson" and
  "search Nellie"; personal tab = What Nellie recorded; channel tab = group collection.
**Done when**: from Teams, a pilot user saves a lesson (lands personal), shares it to a group, and a group member finds it via
the message extension; the audit row shows source=Teams and the user's oid.

## Phase 8: directory lifecycle and compliance
* `/users` and `/groups/{id}/members` change notifications; leaver freeze + delete/transfer policy; retention job; legal hold.
* Sensitivity label list from Graph; label on items; policy "label X not shareable to org".
**Done when**: disabling a pilot user in Entra freezes their scope within the notification latency and the policy action runs
after the configured days (tested with days=0 in a fixture); a retention run deletes only expired, unheld items and audits each.

## Phase 9 (later): Copilot connector and declarative agent
* Publish org/group items as external items with ACLs mirroring grants; a declarative agent with the connector as knowledge and
  Nellie's MCP server as actions.
**Done when**: a shared lesson appears in Microsoft Search for a group member and not for a non-member; revoking the grant
removes it from the index within the sync interval.

## Phase 10 (later): Teams channel capture (RSC), Outlook, Planner, Agent ID, Azure OpenAI embeddings, Azure AI Search
Each gated on a measured need; see PLAN §8.

## Risks
| Risk | Effect | Mitigation |
|---|---|---|
| pgvector filtered HNSW too slow when a caller sees a small slice of a big index | search latency | measure in Phase 3 with the existing DB size x10; fall back to per-scope partial indexes, or Azure AI Search later |
| Groups claim overage (users in >200 groups) | wrong visibility if the fallback is skipped | "groups assigned to the application" keeps the claim small; overage fallback via `/me/memberOf` is a Phase 1 twin |
| Group membership caching lag | a removed member sees group items for up to the cache TTL | TTL 5 min + change-notification invalidation; document the window |
| Client memory files outlive a revoke | stale lesson text on a laptop | `sync` deletes stale files; "resync required" flag; device offboarding covers the rest |
| Graph re-keying breaks today's bootstrap/enrichment assumptions | graph quality drops | property tests in Phase 3; keep the old label match within a scope |
| Teams bot SSO not supported in channel scope | channel tab/bot UX gaps | use message extension and tabs in channels; bot for chats |
| Protected-API or RSC consent friction for channel capture | feature delayed | it is Phase 10; explicit capture first |
| CMK misconfiguration makes the DB Inaccessible | outage | runbook + alert on key access failure (doc'd 60-minute window) |
| Migration mislabels old pool items | over-sharing of historical lessons | import as org scope only after the maintainer confirms today's pool is org-visible by intent (it is today) |
| Dedup across scopes leaks existence | privacy | dedup runs within the writer's visible set only (Phase 3 twin) |
| Rust Graph/MSAL ecosystem thinner than .NET | more raw-protocol code | device code, OBO and client credentials are plain HTTP; keep a single `graph.rs` client |

## Open questions for the maintainer (each with my recommendation)
1. **Where does the enterprise code live?** Options: (a) in mmorris35/Nellie behind a feature/backend flag (one codebase, public);
   (b) a private fork in <org>'s own GitHub organisation; (c) a private crate that depends on the public one. **Recommend (a)**: the Postgres backend
   and Entra auth are generic, nothing tenant-specific is in code (tenant id and app ids are config), and one path per job means no
   fork drift. Tenant-specific config and Bicep go in a private <org> repo.
2. **Vector store**: pgvector in Postgres vs Azure AI Search. **Recommend pgvector** for v1 (one store, RLS, simpler); revisit with
   Phase 3 measurements.
3. **CMK from day one in prod?** It cannot be added later without a restore. **Recommend yes** for prod, no for dev.
4. **Migration scope for today's pool**: import everything as org, or import and mark `needs_review`? **Recommend import as org**
   (that is what it is today) but exclude agent checkpoints older than 90 days.
5. **Agent identities**: one app registration per fleet agent now (recommended) vs waiting for Entra Agent ID. **Recommend per-agent
   registrations now**; move to Agent ID blueprints when the Rust path is clear.
6. **Org policy defaults**: personal allowed everywhere? auto-captured expire unreviewed after 90 days? guests never grantable?
   **Recommend yes to all three** as the initial policy rows.
7. **Who is Nellie.Admin and Nellie.Auditor at <org>?** Needs names (recommend: two named owners as Admin; a compliance owner as Auditor).
8. **Region and redundancy**: single US region, zone-redundant, no geo-backup? **Recommend that** unless a customer contract says otherwise.
9. **Copilot connector in scope for the first customer-visible milestone?** **Recommend no**: it is the most exposure for the
   least daily value until sharing is proven.
10. **Embeddings**: keep MiniLM in-process (text never leaves the service) or move to Azure OpenAI now? **Recommend keep MiniLM**.
