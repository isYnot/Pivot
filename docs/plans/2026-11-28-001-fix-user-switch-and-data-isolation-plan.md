---
title: Fix desktop user switching and data isolation
type: fix
status: active
date: 2026-11-28
---

# Fix desktop user switching and data isolation

## Summary

Make desktop user switching affect the backend request identity, then enforce the existing ownership model consistently for ordinary users. Administrators retain organization-wide visibility; ordinary users see their own personal scope plus explicitly shared scopes. Existing data keeps its current owner unless an administrator explicitly transfers it.

## Problem Frame

The desktop Gateway is started with `EVOFLOW_APP_SERVER_STDIO=1`, and its startup path skips the WebUI JWT middleware. The frontend sends a new token after switching, but the backend does not attach that token to the request state, so authorization falls back to the local administrator. The current database also grants `org_admin` to both `admin` and `gongzi`, which independently makes both accounts see all organization data.

## Assumptions

- The intended policy is admin-wide visibility and ordinary-user isolation by default.
- Organization or team sharing must be explicit through existing scopes/ACLs.
- Existing rows owned by `admin` are not automatically reassigned during this fix.
- The current `gongzi` account should be an ordinary user unless the product owner explicitly promotes it again.

## Requirements

- R1. After desktop user switching, `/identity/me` returns the newly authenticated principal and its role.
- R2. A non-admin cannot list, read, update, or delete another principal's sessions, tasks, apps, workspaces, or owned knowledge bases.
- R3. Admin behavior remains organization-wide, including access to legacy rows owned by the administrator.
- R4. Authorization failures fail closed; they must not silently disable an ACL filter or fall back to an unrelated administrator.
- R5. User-management data clearly distinguishes ordinary users from organization administrators.
- R6. API-token management cannot be performed by an unauthenticated or ordinary user.

## Scope Boundaries

- No automatic migration of existing administrator-owned conversations or applications to another user.
- No redesign of groups, departments, or sharing UX beyond the permissions needed to verify isolation.
- No change to the local single-user fallback when no authenticated user signal is present.
- No change to the product rename or packaging work already present in the working tree.

### Deferred to Follow-Up Work

- A dedicated data-transfer workflow for moving legacy administrator-owned data to another principal.
- Full resource-by-resource audit of every historical table that does not yet carry an ownership field.

## Context & Research

### Relevant Code and Patterns

- `backend/app/gateway/gateway_shell.py`: startup middleware installation and the desktop stdio branch.
- `backend/packages/harness/evoflow/webui/middleware.py`: JWT extraction and `request.state.webui_user` population.
- `backend/packages/harness/evoflow/authz/context.py`: principal resolution and local-admin fallback.
- `backend/packages/harness/evoflow/authz/http_guard.py`: request visibility guards.
- `backend/packages/harness/evoflow/authz/session_ownership.py`: session ACL SQL and ownership stamping.
- `backend/app/gateway/routers/chat_sessions.py`: session-list ACL construction.
- `backend/app/gateway/routers/tasks.py` and `backend/app/gateway/routers/apps.py`: task/app list and detail visibility.
- `backend/app/gateway/routers/identity.py` and `evopanel/src/pages/settings/users.js`: role and user-management behavior.
- `backend/app/gateway/routers/auth.py`: API-token lifecycle endpoints.

### Institutional Learnings

- The current project already stamps `created_by`, `scope_id`, and `owner_scope_id` on several resource families; the fix should strengthen the shared request boundary instead of adding per-page identity state.
- Frontend account switching already clears local caches and reloads after saving the new token; the missing boundary is backend identity attachment in desktop mode.

## Key Technical Decisions

- **Attach JWT identity in desktop stdio mode:** install the WebUI JWT identity middleware for the desktop Gateway as well as remote mode. Keep the existing localhost bypass for authentication enforcement, but always parse a valid bearer token before routing.
- **Keep the local fallback only for no-token requests:** a request carrying an invalid or unparseable user token must return an authorization error or an empty, fail-closed result; it must never become the local administrator.
- **Preserve owner-based visibility:** use personal, organization, and membership scopes already represented by the authz package. Do not introduce a second frontend-only filtering model.
- **Fail closed on ACL construction errors:** list endpoints should return a structured authorization/database error or no rows when ACL resolution fails, rather than passing an empty SQL filter that exposes all rows.
- **Treat `org_admin` as a deliberate capability:** ordinary-user creation stays the default; the existing `gongzi` grant must be revoked as data/configuration before isolation can be verified.
- **Protect API-token lifecycle:** mint, list, and revoke operations require an authenticated organization administrator; token identity binding must be validated against the allowed identity types.

## Open Questions

### Resolved During Planning

- **Should ordinary users see current administrator data?** No. Existing administrator-owned rows remain private to the admin unless explicitly shared.
- **Should desktop local requests still work without login?** Yes. No-token local requests retain the existing single-user fallback; authenticated desktop requests must use the JWT principal.

### Deferred to Implementation

- Whether the middleware import cost in stdio mode needs a lightweight split after correctness is restored. Measure startup before optimizing this path.
- Whether API-token identity types should be limited to principals only or continue supporting agent identities under an explicit admin-only policy.

## High-Level Technical Design

> This illustrates the intended approach and is directional guidance for review, not implementation specification.

```mermaid
sequenceDiagram
    participant UI as Pivot desktop UI
    participant Proxy as app-server/gateway proxy
    participant GW as Gateway
    participant Auth as JWT + authz context
    participant DB as SQLite

    UI->>Proxy: request with Bearer(new user token)
    Proxy->>GW: forward Authorization header
    GW->>Auth: verify token and resolve principal
    Auth->>DB: load principal and admin grants
    Auth-->>GW: principal + scopes + role
    GW->>DB: query with owner/scope ACL
    DB-->>GW: visible rows only
    GW-->>UI: response for current user
```

## Implementation Units

### U1. Make desktop Gateway requests carry the switched principal

**Goal:** Ensure a valid JWT sent by Tauri is attached to `request.state.webui_user` before authz resolution.

**Requirements:** R1, R3, R4

**Dependencies:** None

**Files:**
- Modify: `backend/app/gateway/gateway_shell.py`
- Modify: `backend/packages/harness/evoflow/webui/middleware.py` if a small identity-only path is needed
- Modify: `backend/packages/harness/evoflow/authz/context.py`
- Test: `backend/tests/test_webui_login.py`
- Test: `backend/tests/test_local_admin_identity.py`

**Approach:**
- Keep installing JWT parsing middleware when `EVOFLOW_APP_SERVER_STDIO=1`; only retain localhost bypass for the remote-login gate.
- Preserve the app-server and Rust proxy header forwarding already present.
- Add a defense-in-depth check so a request with a bearer/cookie token cannot silently resolve to the local admin when the token is invalid or the JWT state is missing.
- Keep no-token local requests mapped to the existing local administrator for single-user installs.

**Test scenarios:**
- Happy path — two valid JWTs sent through desktop-style requests produce two different `/identity/me` principals.
- Error path — an invalid bearer token does not resolve to `admin`.
- Edge case — a no-token localhost request still resolves to the local administrator.
- Integration — app-server proxy and direct gateway HTTP both preserve the Authorization header.

**Verification:** The account chip and `/identity/me` change after switching from `admin` to an ordinary principal without restarting Gateway.

### U2. Make resource listing and detail authorization fail closed

**Goal:** Ensure authz errors or missing principals cannot disable visibility filters.

**Requirements:** R2, R3, R4

**Dependencies:** U1

**Files:**
- Modify: `backend/packages/harness/evoflow/authz/http_guard.py`
- Modify: `backend/app/gateway/routers/chat_sessions.py`
- Review/modify as needed: `backend/app/gateway/routers/tasks.py`
- Review/modify as needed: `backend/app/gateway/routers/apps.py`
- Review/modify as needed: `backend/app/gateway/routers/knowledge_owned.py`
- Test: `backend/tests/test_authz_context.py` (create if absent)
- Test: `backend/tests/test_chat_sessions_acl.py` (create if absent)

**Approach:**
- Replace broad “return empty authz context” behavior on authorization failures with a structured fail-closed response.
- Remove list-path fallbacks that turn ACL-construction exceptions into an empty filter; return an authorization/database error or an empty result according to endpoint contract.
- Keep admin short-circuits explicit and preserve existing personal/org/group visibility semantics.
- Verify session detail, task detail, app detail, workspace paths, and owned knowledge-base routes all use the same principal context.

**Test scenarios:**
- Happy path — an ordinary user lists only personal or explicitly shared sessions/tasks/apps.
- Error path — forced authz resolution failure returns 401/403/503 or zero rows, never the unfiltered catalog.
- Error path — a known foreign session/task/app ID returns 404 to an ordinary user.
- Happy path — an organization administrator can still list and open legacy administrator-owned rows.

**Verification:** No endpoint in the changed resource families returns another user's row solely because authz resolution failed.

### U3. Correct current user roles and preserve ownership data

**Goal:** Make the live account state match the intended isolation policy without reassigning existing content.

**Requirements:** R2, R3, R5

**Dependencies:** U1, U2

**Files:**
- Review/modify: `backend/app/gateway/routers/identity.py`
- Review/modify: `evopanel/src/pages/settings/users.js`
- Review/modify: `backend/packages/harness/evoflow/authz/admin_grants.py`
- Test: `backend/tests/test_webui_user_credentials.py`

**Approach:**
- Keep `promoteAdmin` defaulting to false and make the role label/warning explicit in the UI.
- Revoke the current `gongzi` `org_admin` grant through the supported admin endpoint or an explicit one-time maintenance action before verification.
- Do not rewrite the eight existing sessions or the existing app; they remain owned by `admin/personal:admin`.
- Verify new sessions, tasks, apps, and knowledge bases created after switching are stamped with the active principal's personal scope.

**Test scenarios:**
- Happy path — creating a user without the checkbox produces a non-admin principal.
- Happy path — promoting/revoking admin changes `/identity/me` and `/identity/principals` role fields.
- Integration — ordinary `gongzi` sees no administrator-owned rows until an explicit share exists.
- Edge case — revoking the last extra admin does not remove the primary administrator.

**Verification:** The live database contains one primary administrator and `gongzi` is ordinary unless explicitly re-promoted.

### U4. Lock down API-token lifecycle permissions

**Goal:** Prevent unauthenticated or ordinary users from minting, listing, or revoking API tokens.

**Requirements:** R6

**Dependencies:** U1, U2

**Files:**
- Modify: `backend/app/gateway/routers/auth.py`
- Review/modify: `backend/app/gateway/auth.py`
- Test: `backend/tests/test_api_auth_permissions.py` (create if absent)

**Approach:**
- Require the resolved organization-admin context for token creation, listing, and revocation.
- Keep `/whoami` bearer validation unchanged.
- Add authorization checks for identity binding so a caller cannot mint a token for an arbitrary principal or agent outside the permitted policy.

**Test scenarios:**
- Error path — anonymous token creation/list/revoke is rejected.
- Error path — ordinary user cannot mint a token for another identity.
- Happy path — organization administrator can manage tokens and `/whoami` resolves the bound identity.

**Verification:** The current empty token table remains empty until an administrator intentionally creates a token.

### U5. Add cross-layer regression coverage and rollout checks

**Goal:** Prove the switch and isolation behavior through the same paths used by the desktop app.

**Requirements:** R1-R6

**Dependencies:** U1-U4

**Files:**
- Modify: `backend/tests/test_webui_login.py`
- Modify: `backend/tests/test_webui_user_credentials.py`
- Create/modify: `backend/tests/test_desktop_user_switch_isolation.py`
- Create/modify: `backend/tests/test_resource_visibility_isolation.py`
- Review: `evopanel/src/lib/account-session.js`
- Review: `evopanel/src/lib/tauri-api.js`

**Approach:**
- Build a fixture with an admin and ordinary user, one private resource per user, and one explicitly shared resource.
- Exercise both direct gateway HTTP and app-server `resources/call` transport.
- Assert identity, list filtering, detail 404 behavior, admin visibility, local cache reset, and role changes.

**Test scenarios:**
- Integration — switch admin → user → admin and verify `/identity/me` changes on each transition.
- Integration — private session/task/app data never crosses users.
- Integration — shared scope data is visible only to its members.
- Regression — logout returns to local admin and clears client session state.

**Verification:** Targeted backend tests, TypeScript check, Rust check, and a final desktop build all pass; the final manual check uses two accounts and records the returned principal IDs.

## System-Wide Impact

- **Interaction graph:** Tauri/app-server proxy → Gateway middleware → authz context → resource routers → SQLite ownership filters.
- **Error propagation:** Invalid tokens become authentication/authorization errors; database/authz failures become structured 401/403/503 responses or empty results according to endpoint contract.
- **State lifecycle risks:** Switching must invalidate local session caches, in-flight identity requests, and IndexedDB state before the new token is used.
- **API surface parity:** Direct web fetch, Tauri `gateway_proxy`, and app-server `resources/call` must all preserve the same Authorization semantics.
- **Integration coverage:** A passing `/identity/me` check is insufficient; list and detail requests must be verified under both principals.
- **Unchanged invariants:** Admin-wide access, primary-admin protection, existing owner fields, and the current local no-token fallback remain intact.

## Risks & Dependencies

| Risk | Mitigation |
|------|------------|
| Enabling JWT middleware in stdio mode increases startup cost | Measure startup after correctness fix; split identity attachment from remote gate only if the measured regression is material. |
| Existing data is all owned by `admin` | Do not migrate it implicitly; verify ordinary-user empty/private views and add explicit transfer later. |
| Broad fail-closed changes break internal no-token bridges | Keep the no-token localhost fallback explicit and cover bridge requests in tests. |
| A second admin grant is mistaken for an identity-switch bug | Revoke `gongzi`'s current grant before acceptance testing and show the role in the UI. |

## Documentation / Operational Notes

- Document the distinction between “切换用户” and “切换管理员权限” in the user-management page.
- Before release, record the active principal ID and `isOrgAdmin` value for both test accounts.
- Treat `gongzi` role correction as a data/configuration operation, separate from code deployment.

## Sources & References

- Related code: `backend/app/gateway/gateway_shell.py`
- Related code: `backend/packages/harness/evoflow/webui/middleware.py`
- Related code: `backend/packages/harness/evoflow/authz/context.py`
- Related code: `backend/packages/harness/evoflow/authz/http_guard.py`
- Related code: `backend/app/gateway/routers/chat_sessions.py`
- Related code: `backend/app/gateway/routers/identity.py`
- Related code: `evopanel/src/lib/account-session.js`
- Related code: `evopanel/src/lib/tauri-api.js`
