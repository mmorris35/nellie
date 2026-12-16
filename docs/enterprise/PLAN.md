# Nellie Enterprise: design

Planning document, 2026-12-16. Baseline: mmorris35/Nellie main @ 5ef45cf (see CURRENT.md).
Works on any Microsoft Entra tenant: each organisation deploys its own copy into its own tenant and Azure subscription; the tenant id,
app registration ids and policy rows are configuration, never code. `<org>` and `<tenant>.onmicrosoft.com` below are placeholders.
Everything below is a plan; no code was written.
"Verified" means I read the Microsoft Learn page on 2026-12-16 and the URL is given. "Not verified" means I could not fetch the
page and the claim should be checked before anyone relies on it.

## 0. Shape of the product

Keep Nellie as it is: one Rust binary, hooks on the client, MCP + REST on the server. Change three things:
1. **Every request carries an Entra identity** (user, agent or service). No shared key.
2. **Every stored item carries an owner and a scope**, and every read goes through one visibility predicate.
3. **The store moves from a single SQLite file to Azure Database for PostgreSQL with pgvector**, so visibility can be enforced
   inside the query (and by row-level security), the server can run as more than one replica, and backups/encryption/keys are
   Azure-managed. The existing SQLite backend stays for the local single-user mode (one storage trait, two backends; never two
   servers).

Where each kind of decision lives, per the project rule (data / engine / page):
| Decision | Home |
|---|---|
| default write scope per user, org floor/ceiling, retention days, which groups may be shared to | **data** (policy tables, editable by Nellie.Admin in the UI) |
| visibility predicate, token validation, scope on write, audit write | **engine** (Rust, one path) |
| what the dashboard shows | **page** (display, filter, sort only) |

## 1. Identity: Entra ID

### 1.1 App registrations (three, in the <org> tenant)

| Registration | Type | Purpose |
|---|---|---|
| **Nellie API** | confidential (web API) | The server. Exposes delegated scope `access_as_user`; declares app roles (§4); emits `groups` claim for groups assigned to the application. Holds the Graph application permissions the server needs (§5). |
| **Nellie CLI** | public client | `nellie` on a developer's machine (hooks, sync, inject, ingest). Device-code or auth-code+PKCE sign-in; requests `api://<nellie-api>/access_as_user`. Listed in Nellie API's `knownClientApplications` so consent is combined. |
| **Nellie Teams** | confidential (Azure Bot) | Bot + message extension + tab. Application ID URI `api://botid-<id>`, scope `access_as_user`, Teams SSO, then OBO to Nellie API (and to Graph where needed). |

Why three and not one: the CLI is a public client (no secret), the API is the audience, and the bot has its own Bot Framework
identity with a different attack surface. One registration per trust boundary. Verified: app roles and the `roles` claim
(https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps, updated 2026-12-05): "App roles can be
assigned to a user or a group of users"; "Currently, if you add a service principal to a group, and then assign an app role to
that group, Microsoft Entra ID doesn't add the roles claim" (so agents get roles directly, not via groups).

### 1.2 Flows

| Caller | Flow | Verified |
|---|---|---|
| Human at a terminal (`nellie hooks`, `sync`, `inject`, `ingest`, MCP from Claude Code) | **Device authorization grant** (RFC 8628) on first use; refresh token stored in the OS keychain; `offline_access` so hooks run without prompts. Auth-code+PKCE with a localhost redirect where a browser is available. | https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-device-code: "allows users to sign in to input-constrained devices"; polling `/token` with `grant_type=urn:ietf:params:oauth:grant-type:device_code`; refresh token issued if `offline_access` requested. |
| Human in the web dashboard | Auth code + PKCE (SPA/BFF). | standard; same doc family |
| Human in Teams | Teams SSO -> token for `api://botid-…` -> **OBO** exchange for Nellie API, and for Graph scopes the user consented to. | https://learn.microsoft.com/en-us/microsoftteams/platform/bots/how-to/authentication/bot-sso-overview (2026-11-30); OBO: https://learn.microsoft.com/en-us/entra/identity-platform/v2-oauth2-on-behalf-of-flow, `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer`, `requested_token_use=on_behalf_of`; "OBO flow only works for user principals". Note: "SSO for a bot app in Teams is supported in one-on-one and group chat scope, and not supported in channel scope." |
| Fleet agent / CI job (no human) | **Client credentials** against Nellie API with an app role `Nellie.Agent` (one registration per agent, or one per fleet with the agent name as a claim is NOT acceptable: identity must be per agent so audit is honest). Later: **Entra Agent ID** agent identities from a blueprint. | Agent ID: https://learn.microsoft.com/en-us/entra/agent-id/agent-identities (2026-11-17): "An agent identity is a special service principal"; "can request application tokens for autonomous work or delegated tokens for a signed-in user"; "Agent identities can only be issued tokens in the Microsoft Entra tenant where they're created." It also carries a **sponsor** (accountable human), which is exactly what an agent fleet needs. Mark v1 = client credentials, later = Agent ID, because the SDK path (Microsoft.Identity.Web.AgentIdentities) is .NET-first and the Rust path is raw protocol. |
| Server -> Graph as itself | **Managed identity** of the Container App, federated to the Nellie API app (no client secret anywhere). | https://learn.microsoft.com/en-us/azure/container-apps/managed-identity (2026-02-13): system- and user-assigned identities; token from `IDENTITY_ENDPOINT`. |
| Server -> Graph as the user | OBO with the user's Nellie API token (the token's `aud` must be Nellie API). | OBO doc above. |

### 1.3 What the server checks on every request (engine)
`iss`/`tid` = <org> tenant; `aud` = Nellie API; signature against the tenant's JWKS; `scp` contains `access_as_user` (user) or
`roles` contains `Nellie.Agent` (app); `oid` is the principal. Groups: from the `groups` claim configured as **"Groups assigned to the
application"** (verified: https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims: limit "200 for JWT", option
"Groups assigned to the application… recommended for large organizations"). If the overage marker appears, fall back to Graph
`GET /me/memberOf` via OBO, which needs only `User.Read` (verified: https://learn.microsoft.com/en-us/graph/api/user-list-memberof,
"Delegated… Least privileged: User.Read"). Group membership is cached per principal for 5 minutes; a change notification on
`/groups/{id}/members` (verified supported: https://learn.microsoft.com/en-us/graph/change-notifications-overview) invalidates it.

Assignment required = Yes on the Nellie API enterprise app, so only assigned users/groups can get a token at all (an earlier deployment lesson).

## 2. Tenancy and isolation

### 2.1 Scopes
Three scope kinds, one table:
```
scope(id, kind ∈ {personal, group, org}, principal_id, display_name, created_at)
  personal: principal_id = user oid      (one per user, created on first sign-in)
  group:    principal_id = Entra group oid (created when an admin enables that group for Nellie)
  org:      principal_id = tenant id      (exactly one)
```
Every item (lesson, checkpoint, graph node, graph edge, code chunk, indexed file) gets `owner_oid`, `created_by_oid`,
`home_scope_id`, `created_via ∈ {explicit, auto_ingest, import}`. `home_scope` is the one scope the item lives in.

### 2.2 Grants
```
grant(id, item_id | collection_id, principal_kind ∈ {user, group, org}, principal_id,
      level ∈ {read, contribute, admin}, granted_by_oid, granted_at, revoked_at NULL, reason)
```
Sharing never copies an item; it adds a grant. Revocation sets `revoked_at` (kept for audit).

### 2.3 The one visibility predicate (engine)
```
visible(item, caller) :=
     item.owner_oid = caller.oid
  OR item.home_scope.kind = 'org' AND caller.is_member_of_org
  OR item.home_scope.kind = 'group' AND item.home_scope.principal_id ∈ caller.groups
  OR EXISTS grant g ON item (or on a collection containing item)
        WHERE g.revoked_at IS NULL
          AND (g.principal_kind='user' AND g.principal_id = caller.oid
            OR g.principal_kind='group' AND g.principal_id ∈ caller.groups
            OR g.principal_kind='org')
```
It is written once, as a SQL function `nellie.visible(item_id, caller_oid, caller_groups[])`, and:
* **Storage**: Postgres **row-level security** policies on every item table call it, with the caller set per connection
  (`SET LOCAL app.caller_oid`, `app.caller_groups`) at the start of each request's transaction. A query that forgets the
  predicate still cannot leak, because RLS is on. The app connects as a role that is **not** the table owner and has no BYPASSRLS.
* **Query**: every storage function takes a `Caller` and composes the predicate anyway (belt and braces, and the SQLite backend
  has no RLS).
* **Vector search**: pgvector `ORDER BY embedding <=> $q` with the predicate in the `WHERE`. pgvector's HNSW does filtered search
  (iterative index scans since 0.8); for small visible sets the planner falls back to exact scan, which is correct. Top-k is
  therefore k *visible* items, not k items then filtered. (pgvector on Azure verified:
  https://learn.microsoft.com/en-us/azure/postgresql/extensions/how-to-use-pgvector, 2026-07-13: allowlist `vector`,
  `CREATE EXTENSION vector`, `<->`, `<=>` operators. Iterative scan behaviour is pgvector upstream, not an Azure doc: not verified
  on Learn.)
* **Keyword search**: Postgres FTS (`tsvector`) replaces FTS5; same `WHERE`.
* **Graph traversal**: nodes are keyed by `(home_scope_id, label_normalized)` instead of `label_normalized` alone, so "postgres"
  in Alice's personal scope and "postgres" in the Eng group scope are two nodes. Edges can only join nodes the *writer* could see
  at write time. Traversal applies `visible()` at every hop and never returns an edge whose far node is invisible, so a neighbourhood
  is always a sub-graph of what the caller may see. The in-memory petgraph becomes per-request (load the caller's visible
  sub-graph up to the depth asked) or is dropped for a recursive CTE; decide in the phase that measures it.
* **Code index**: a repo is an item with a scope (org by default, group for restricted repos); chunks and symbols inherit it.
  Indexing paths come from a server-side allow-list (data), never from the caller.
* **Hooks**: `sync` and `inject` receive only visible items because they call the same API as everyone else. Client-side files
  under `~/.claude` are the user's own machine; they contain only what that user may see.
* **Embeddings**: vectors carry no ACL and are never queried without the row filter. The embedding worker runs in the same process,
  so text never leaves the service boundary (local ONNX MiniLM, as today). If Azure OpenAI embeddings are adopted later
  (`text-embedding-3-small`, 1,536 dims, 8,192 tokens; verified
  https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure), that is a spec change
  handled by the existing `embedding_meta`/`reembed` machinery.

**How a search can never return what the caller can't see:** there is exactly one predicate; it is enforced by RLS even when
application code is wrong; the test suite has a "twin" for every read endpoint: create an item as A, call the endpoint as B, assert
zero hits; mutate the predicate (drop one disjunct) and the twin must fail.

### 2.4 Agents
A fleet agent is a principal like a user, with its own personal scope. "user/project" naming goes away: `agent` becomes the
caller's `oid` (display name kept for humans). Metrics labels use the oid's display name; nothing is self-declared.

## 3. Sharing (builds on the 2026-07-24 scopes design)

* **Default is personal.** Every write, explicit or auto-captured, lands in the writer's personal scope unless the per-user
  default says otherwise (§3.1). Nothing is shared on capture. Auto-captured items (`created_via = auto_ingest`) are *always*
  personal regardless of the user default (the capture-transparency rule from the 2026-07-24 design).
* **Per-user default write scope** (data): a user preference `default_scopes = {personal} ∪ chosen groups ∪ {org}?`, a set, not a
  slider; bounded by an **org policy** row (data) with floor/ceiling (e.g. "personal allowed", "org requires Nellie.Admin").
  Per-write override allowed through an explicit `scope` argument on `add_lesson`/`add_checkpoint`.
* **What Nellie recorded** (page over the API): everything captured for me, with when, source (explicit/auto/import), current
  scope and grants; promote, re-scope, delete, bulk-select. CLI twin: `nellie recorded`, `nellie share`.
* **Share an item**: grant on the item to a user, an Entra group, or the org.
* **Share a neighbourhood**: a **collection** = a saved rule plus optional pinned items: `tag in (...)`, `repo = ...`, or
  `graph: node X within N hops`. A grant on a collection applies to items matching the rule *at query time*, so new items the owner
  adds later are shared automatically, and items that leave the rule stop being shared. The rule is evaluated under the
  **owner's** visibility, never the recipient's, so a collection cannot be used to see more than its owner can see.
* **Levels**: `read` (see, search, inject); `contribute` (add items into the collection / annotate, no re-share); `admin`
  (re-share, revoke, delete, change rule). Owner is implicit admin.
* **Revocation**: `revoked_at` set; takes effect on the next query (seconds). Client memory files refresh at the next SessionStart;
  `nellie sync` removes files for items no longer visible (it already deletes stale entries, `src/claude_code/sync.rs:10-22`).
  For an immediate purge, an admin can flag the user's client as "resync required" which the next hook call honours.
* **Audit**: every grant/revoke/promote writes an audit row (who, what, to whom, level, when, reason).
* **Reclassification**: user can move personal -> group/org; admin can move anything; both audited.
* Guests (B2B) are users like any other; whether they may be granted anything is an org policy row (default: no).

## 4. RBAC

App roles on Nellie API (values are the `roles` claim):
| Role | Who | Can |
|---|---|---|
| `Nellie.User` | every assigned employee | read/write own scope; search what is visible; share what they own or admin; manage own preferences |
| `Nellie.Agent` | each fleet agent/service principal | as User but no sharing to org, no UI; writes are marked `created_via=agent` |
| `Nellie.GroupOwner` | assigned per group via Entra group -> role | enable a group scope, set group policy, see group audit; cannot read personal scopes |
| `Nellie.Admin` | small group | org policy (floor/ceiling, retention, allowed repos, guest rule), reindex, reembed, user lifecycle actions, view all audit; **cannot** read personal items without an explicit, audited "break-glass" grant that notifies the owner |
| `Nellie.Auditor` | compliance | read audit log and metadata of all items; export for eDiscovery; cannot write |
| `Nellie.Indexer` | the indexing service identity | write chunks/symbols for allow-listed repos only |

Assignment is Entra: security groups assigned to app roles on the enterprise app (verified in the app-roles doc). Roles are
coarse and stable; everything finer (which items, which groups) lives in grants and scopes (data), as the same doc recommends
("Use app roles for stable authorization categories… Keep finer-grained resource permissions in your application's authorization data").

## 5. Microsoft 365 integration

Principle: **delegated first.** Where Nellie reads M365 content on behalf of a person, use their token (OBO) so Microsoft does
the trimming. Application permissions only for the few things that have no user (connector publishing, lifecycle events).

| Surface | What Nellie does | Graph API | Permission (least) | Why that one | Verified |
|---|---|---|---|---|---|
| **OneDrive / SharePoint** (read) | "Remember this document" and "search my files" from the bot/CLI; link lessons to documents by driveItem id | `GET /me/drive/root/search(q=)`, `GET /drives/{id}/items/{id}` | Delegated `Files.Read` for own drive; `Files.Read.All` + `Sites.Read.All` for shared/sites. For a *service* that indexes a few known sites: application **`Sites.Selected`** with per-site `read` grant. | Delegated means Microsoft trims to what the user can see; `Sites.Selected` avoids tenant-wide `Sites.Read.All` for the server. Note: driveItem search "doesn't support the Sites.Selected application permission", so the server-side site reader uses list/delta, not search. | https://learn.microsoft.com/en-us/graph/api/driveitem-search ; https://learn.microsoft.com/en-us/graph/permissions-selected-overview (roles read/write/owner/fullcontrol; admin grants via `POST /sites/{id}/permissions`) |
| **SharePoint/OneDrive** (write) | Export a shared collection as a Markdown/Word file into a team site | `PUT /sites/{id}/drive/items/{id}/content` | Application `Sites.Selected` with `write` on that one site | one site, one role | same page |
| **Change notifications** | keep "document linked to lesson" fresh; detect deletions | `POST /subscriptions` on `/drives/{id}/root`, `/sites/{id}/lists/{id}` | same read permissions as above | driveItem/list subscriptions last "under 30 days", renew weekly | https://learn.microsoft.com/en-us/graph/change-notifications-overview |
| **Teams bot** (1:1 and group chat) | ask Nellie, save a lesson, "share this with Eng", "what did I record today" | Bot Framework; SSO; OBO to Nellie API | `access_as_user` on Nellie API; `User.Read` | no Graph content permission needed for the bot itself | bot-sso-overview page |
| **Teams message extension** | from a message: "save as lesson" (the message content comes in the invoke payload, no Graph read needed); search Nellie and insert a card | message extension, SSO | as bot | the invoke carries the message | message extension docs (Teams capabilities page lists tabs/bots/message extensions/meeting extensions; verified https://learn.microsoft.com/en-us/microsoftteams/platform/concepts/design/understand-use-cases) |
| **Teams tab** | the Nellie web UI inside Teams (personal tab: "What Nellie recorded"; channel tab: the group's collection) | tab SSO | as bot | one shared renderer, no second UI | same |
| **Teams channel capture** (later) | auto-capture decisions from a channel the team opts in | `GET /teams/{id}/channels/{id}/messages` | Application **`ChannelMessage.Read.Group`** (RSC, team owner consents on install) | least privileged per the API page; the tenant-wide `ChannelMessage.Read.All` application permission is a *protected API* that needs a Microsoft request form, so avoid it | https://learn.microsoft.com/en-us/graph/api/channel-list-messages (2026-04-10): "Application: ChannelMessage.Read.Group… uses resource-specific consent"; RSC: https://learn.microsoft.com/en-us/microsoftteams/platform/graph-api/rsc/resource-specific-consent. The protected-API form itself: **not verified** (page 404 for me; Microsoft Q&A answers confirm the requirement). Note also Teams subscriptions: "per-organization limit of 10,000 total subscriptions" and chatMessage subscriptions last 3 days. |
| **Outlook** | "save this email thread as a lesson" from an Outlook add-in (later); link a lesson to a message id | `GET /me/messages/{id}` | Delegated `Mail.ReadBasic` for metadata; `Mail.Read` only if body is needed | least-privileged per API page | https://learn.microsoft.com/en-us/graph/api/user-list-messages: "Delegated… Least privileged: Mail.ReadBasic" |
| **Calendar** (later) | meeting-aware checkpoints ("what was I working on before the 2pm") | `GET /me/calendarView` | Delegated `Calendars.Read` (no admin consent) | | permissions-reference (partial fetch) shows `Calendars.Read` delegated, admin consent "No" |
| **Planner / Loop** | Loop has no public Graph write API I could verify; Planner tasks are `Tasks.Read`/`Tasks.ReadWrite`. **Later**, and only Planner. | `/planner/tasks` | Delegated `Tasks.ReadWrite` | | **not verified** this job (did not fetch the Planner API page) |
| **Microsoft Search / Copilot connector** | publish *org- and group-scoped* lessons as external items so they show in Microsoft Search and Copilot, with an ACL that mirrors Nellie's grants | `POST /external/connections`, `PUT /external/connections/{id}/items/{id}` with `acl: [{type: group, value: <oid>, accessType: grant}]` | Application `ExternalConnection.ReadWrite.OwnedBy`, `ExternalItem.ReadWrite.OwnedBy` | `OwnedBy` limits the app to connections it created; the item ACL carries Entra user/group object ids so Microsoft trims | ACL resource verified: https://learn.microsoft.com/en-us/graph/api/resources/externalconnectors-acl (types user/group/everyone/everyoneExceptGuests/externalGroup; grant/deny; value = Entra object id). The `OwnedBy` permission names: confirmed in the Learn training module "Configure an external connection and deploy schema"; the API-reference page for create-connection returned 404 to me, so **permission names are second-source verified only**. Personal-scope items are **never** published. |
| **Copilot declarative agent** | a "Nellie" agent in M365 Copilot whose knowledge is the Copilot connector above and whose actions are Nellie's MCP server (search, add_lesson, share) | declarative agent manifest `capabilities: [CopilotConnectors]`, actions = MCP plugin | user's own Copilot licence; MCP plugin auth = OAuth to Nellie API | Microsoft's docs now list MCP servers as a first-class action type with dynamic tool discovery | declarative agents overview https://learn.microsoft.com/en-us/plugins/overview-declarative-agent (2026-11-16) lists "MCP-based capabilities"; MCP plugins: https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/plugin-mcp-apps (search result; page not fetched, so **manifest details not verified**) |
| **Copilot Retrieval API** (later) | ground a Nellie answer in the user's SharePoint/OneDrive without indexing M365 content into Nellie | `POST /v1.0/copilot/retrieval` | Delegated `Files.Read.All` + `Sites.Read.All` (both required); `ExternalItem.Read.All` for connectors | "security trims content for the calling user"; application permissions not supported; needs Copilot licence; max 25 results | https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/api/ai-services/retrieval/copilotroot-retrieval (2026-11-30) |
| **Directory** | resolve names for the UI; group membership overage; user lifecycle | `/me/memberOf` (delegated `User.Read`); `/users/{id}/transitiveMemberOf` (application `GroupMember.Read.All`, admin consent); change notifications on `/users` and `/groups/{id}/members` | one application permission for the lifecycle job only | https://learn.microsoft.com/en-us/graph/api/user-list-memberof ; change-notifications-overview |
| **Sensitivity labels** | read the tenant's label list so items can carry a label id; copy a linked document's label onto the lesson | `GET /security/informationProtection/sensitivityLabels` (delegated `InformationProtectionPolicy.Read`; application `.Read.All`) | labels are data, not a new policy engine | https://learn.microsoft.com/en-us/graph/api/security-informationprotection-list-sensitivitylabels (search result; permission names from the search summary, page **not fetched**) |

Permissions the plan deliberately does **not** request: `Directory.Read.All`, `Sites.Read.All` as application, `ChannelMessage.Read.All`
application, `Chat.Read.All`, `Mail.Read` application, `User.Read.All`. Each is tenant-wide and none is needed.

## 6. Hosting in <org>'s Azure

| Option | Fit | Verdict |
|---|---|---|
| **A. Azure Container Apps + Azure Database for PostgreSQL Flexible Server (pgvector) + Key Vault + Blob (backups/exports) + Log Analytics** | Rust binary in a container; managed identity to Postgres (no password) and Key Vault; Postgres gives RLS, pgvector, PITR, CMK; Container Apps scales to zero for dev and to N for prod; private endpoints keep the DB off the internet | **Recommended** |
| B. One VM (today's shape) + Postgres | cheapest to migrate but no HA, patching is ours | dev/fixture only |
| C. AKS | more knobs than the team needs for one service | no |
| D. Azure AI Search (Foundry IQ) as the vector store with native ACL filtering | it has document-level ACLs with Entra tokens (`x-ms-query-source-authorization`, GA with REST 2026-10-01 for push ACLs) and would do the trimming for us, but it is a second store beside Postgres, a second ACL model to keep in sync, and the graph still needs Postgres | not v1; reconsider if pgvector filtered search is too slow at scale (verified: https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview, 2026-12-08) |

Details for A:
* **Postgres**: Flexible Server, zone-redundant HA in prod, `vector` allow-listed, **Entra authentication only** (password auth
  off), app connects with the Container App's managed identity (verified: https://learn.microsoft.com/en-us/azure/postgresql/security/security-entra-concepts,
  "Managed identity" is a supported connection method; "You can deactivate password authentication"). App role has no BYPASSRLS.
* **Encryption at rest**: always on with service-managed keys; **CMK** via Key Vault with a user-assigned managed identity if
  <org>'s compliance posture wants it, chosen at server creation ("You can select the mode only at server creation time"),
  RSA 2048-4096, soft-delete + purge protection on the vault (verified: https://learn.microsoft.com/en-us/azure/postgresql/security/security-data-encryption, 2026-11-17).
  Recommendation: CMK from day one in prod because it cannot be added later without a restore.
* **Key management**: Key Vault holds the CMK and nothing else secret; there are no app secrets (managed identity + federated
  credential). The only secrets are the bot's Bot Framework credential (prefer the Bot's own managed identity) and any Graph
  certificate if MI federation is not possible for a given flow.
* **Data residency**: all resources in one region of <org>'s choosing (US); geo-redundant backup to the paired region only if
  <org> accepts a second region; otherwise zone-redundant + locally redundant backup. Embeddings are computed in-process, so no
  text goes to a third-party AI service.
* **Backup**: Postgres automated backups with PITR (7-35 days) plus a nightly logical dump to Blob (immutable, 90 days) for
  "restore one user's items" cases. Restore rehearsal is a phase gate.
* **Network**: Container App behind an internal ingress + Azure Front Door or App Gateway with WAF for the UI/API; Postgres on a
  private endpoint; Teams bot endpoint public (required) but only accepting Bot Framework tokens.
* **Observability**: existing Prometheus metrics scraped by Azure Monitor managed Prometheus; tracing to Log Analytics; audit
  table also streamed to Log Analytics (immutable copy).
* **Embeddings compute**: MiniLM on CPU, ~8-18 items/s per core (README). A dedicated embedding worker container (same binary,
  `--role embed`) keeps request latency flat; reembed runs as a Container Apps job.

## 7. Compliance

| Need | Design | Verified |
|---|---|---|
| **Audit log** | Append-only `audit` table: actor oid, actor kind, action, item/collection/scope id, before/after scope, grant level, source (CLI/MCP/Teams/UI/job), ip, request id, ts. Written in the same transaction as the change (one path). Streamed to Log Analytics with a retention policy; Auditor role can query and export. | our design |
| **Sensitivity labels** | Items carry an optional `sensitivity_label_id` (data). Linked documents' labels are copied on. Org policy (data) can say "label X may not be shared to org". Label list read from Graph. | label API as in §5 (page not fetched) |
| **DLP** | Purview DLP policies cover M365 locations, not a custom app's database. What we can do: (1) the mention guard already exists; add a **secret/PII scanner at insert** (same place as the guard, `src/guard.rs`), refusing tokens/keys/credit-card shapes by default (org policy decides refuse vs flag); (2) items published to the Copilot connector *are* in Microsoft Search and so are covered by Purview search/eDiscovery; (3) Azure AI Search's Purview label enforcement is preview and not in v1. | Purview third-party archiving is through partner connectors (TeleMessage, 17a-4, CellTrust) into mailboxes; there is **no self-serve custom connector** on that page, so "bring Nellie into Purview retention/eDiscovery" means either a partner or the connector route (verified: https://learn.microsoft.com/en-us/purview/archive-third-party-data, 2026-12-08) |
| **Retention** | Org policy rows (data): retention days per item kind and scope; auto-captured personal items expire sooner by default (e.g. 90 days unreviewed); legal hold flag blocks deletion. A nightly job applies it and writes audit rows. | our design |
| **eDiscovery** | Auditor role `nellie export --principal <oid> --since --until` producing a signed JSON/Markdown bundle with audit trail; also the Copilot connector makes org/group items searchable in Microsoft Search. Native Purview eDiscovery over Nellie's own DB: **not available** without a partner connector (see DLP row). | archive-third-party-data page |
| **Deletion on leave** | Subscribe to `/users` change notifications (verified supported). On user disable/delete: tokens stop (assignment required), personal scope is frozen; org policy chooses **delete after N days** or **transfer to manager/group owner** (audited). Grants they gave stay (the items are still owned by them until transferred), grants they received are revoked. Client memory files are on their machine and are handled by device offboarding, outside Nellie. | change-notifications-overview |
| **Right to see what is stored** | "What Nellie recorded" is the subject-access view; export is the same bundle as eDiscovery, scoped to self. | |

## 8. Things not in the original ask

| Item | v1 / later | Reason |
|---|---|---|
| **Capture transparency + review queue** (what was auto-captured, hold-for-review, daily digest) | **v1** | The maintainer called it non-negotiable on 2026-07-24; without it default-personal is not enough because users don't know what exists |
| **Secret/PII scanner at insert** | **v1** | a real credential leak reached every agent's context once; cheap to add beside the mention guard |
| **Per-principal rate limits and result caps** | **v1** | today one key = unlimited; with real principals, abuse and runaway agents are attributable and limitable |
| **Audit log + export** | **v1** | prerequisite for sharing to be trusted and for any compliance story |
| **User lifecycle (joiner/leaver)** | **v1** (leaver: freeze; delete/transfer policy) | leaver without a plan is an immediate compliance gap |
| **Migration from today's single pool** | **v1** | the existing ~2,400 lessons import as `org` scope with `created_via=import` and owner = the maintainer's oid; checkpoints map by agent name -> agent principal |
| **Local/offline mode preserved** (SQLite, no Entra) | **v1** | the open-source product keeps working; enterprise is a backend + auth layer, not a fork |
| **Dedup across scopes** | **v1 rule, later tooling** | dedup (`src/claude_code/dedup.rs`) must run only within what the writer can see, or it leaks existence |
| **Teams channel auto-capture** | later | needs RSC consent per team and a review flow; do explicit capture first |
| **Copilot connector + declarative agent** | later (after sharing is stable) | publishing to Microsoft Search is irreversible-ish exposure; only org/group items, only after grants are proven |
| **Entra Agent ID for fleet agents** | later | protocol is young and .NET-first; client credentials + app roles give the same audit value now |
| **Azure OpenAI embeddings** | later, opt-in | MiniLM keeps text in-process; a better model is a `reembed` away when wanted |
| **Azure AI Search backend** | later, if needed | second store and second ACL model; only if pgvector filtered search is too slow |
| **Outlook add-in, Planner** | later | low leverage versus Teams + CLI |
| **Loop** | not planned | no public write API found |
| **Customer (B2B guest) access** | later, policy off by default | an earlier project chose guests in the organisation's own tenant; the same pattern would apply, but there is no customer use case for Nellie yet |
| **Shared multi-tenant SaaS** (one hosted instance serving many companies) | not in this plan | any tenant can run its own deployment (single-tenant per deployment); scopes are tenant-local by design (Agent IDs are too). A SaaS version is a different hosting and billing design, not a data-model change, because `scope.org` already keys on tenant id |
| **Key rotation runbook, restore rehearsal, DR test** | v1 gates | ops, not features; each is a done-when in PHASES.md |
| **Fix the open findings in CURRENT.md §7** (CORS any, UI without auth, non-constant-time key compare, hook client sends no auth) | v1 (they disappear with Entra, but the CORS and UI-bypass paths must be removed, not left behind) | |
