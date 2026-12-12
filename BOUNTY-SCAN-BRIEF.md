# Bounty scan brief (fork-local, not upstream)

This fork exists for a security scan against the Puter bug bounty program.
The authoritative rules are in `BUG-BOUNTY.md` and `SECURITY.md` in this
repository. This brief tells the scanner what to prioritize and what to
suppress so findings map to reward-eligible issues. The operator cannot
answer follow-up questions during the scan, so apply this brief as written.

## Scope

In scope: this open-source repository, `puter.com`, `api.puter.com`.
Out of scope: third-party services/apps/libraries, social engineering,
DoS/spam/volumetric attacks, physical security.

## Eligibility gate (apply before reporting)

Report only issues where an attacker can directly act against another
account or the system, with a working reproducible exploit and real impact.
Suppress a finding if it:

- is hardening, a correctness bug, or a best-practice suggestion;
- starts from access the attacker should not have (stolen session/token,
  victim password, root/full-access token, script execution on puter.com);
- needs the victim to do more than ordinary use (opening a link or an app);
- gives the attacker nothing beyond a supported API;
- only reproduces in a non-default or development setup (SQLite, custom
  OIDC provider, unset outbound proxy, hand-planted cookies/config).
  Code findings must affect puter.com or a default self-hosted install.

## Known non-issues: do not report these

From `BUG-BOUNTY.md`, already reviewed and ineligible even with new code
references. Suppress unless the finding is a genuinely new chain that
defeats the stated rationale, and say so explicitly:

- XSS/CORS/token issues scoped to api.puter.com, including missing
  `Content-Security-Policy: sandbox` on inline file endpoints
  (`/token-read`, `/file`, `/fs/read`, WebDAV, uncovered MIME types).
  Exception: abuse of the app-scoped `puter_token_v2` companion cookie on
  the API host, naming a credential actually reachable from that origin.
- SSRF via `secureFetch` (production outbound proxy is isolated).
- Inbound mail sender spoofing on self-hosted receivers.
- Attacks depending on guessing `appInstanceID` or app UID (128-bit).
- Apps invoking drivers, creating workers, or using KV (by design).
- App metadata / user-count exposure, including private apps.
- Worker hot-reload by a share recipient with write access (intended).
- Re-claiming a deleted hosted site/worker name, or inheriting its
  tokens/data (hardening, not a boundary).
- Share-mode downgrades that do not cascade to downstream grants.
- Metering/credit-hold/quota inaccuracies where overspend is bounded and
  still billed. Report only unbilled use or unbounded overspend.
- Existence-only oracles (exists-but-forbidden vs not-found).
- 2FA enrollment not revoking sessions/reset links; `/user-protected/*`
  being password-gated not TOTP-gated; recovery code failing closed.
- Group permissions surface (`/auth/revoke-user-group` and siblings),
  unfinished and not exposed.
- Missing SRI on external scripts/styles.
- Token-in-URL / token-lifetime / token-storage designs, including the
  session token in localStorage on puter.com, absent an attack that does
  not presuppose script execution on puter.com.
- Missing PKCE / unverified id_token signatures / OIDC hardening, unless
  the callback accepts a caller-supplied token.
- JWT algorithm confusion in `jwt.verify` (HS256 server secret only).
- Static-source SQL injection claims in internal pagination LIMIT clauses
  (numerically coerced and clamped).
- Deprecated `saveTo*` GUI app messages (create-only, non-destructive).
- Username enumeration on login/registration; unauthenticated unsubscribe.
- TURN credential issuance rate-limit suggestions.

## Priority surfaces

Spend scan effort here first:

1. Auth and session: login, signup, password reset, 2FA, OIDC callback,
   token issuance/scoping/expiry, app tokens vs user tokens.
2. Authorization: file/KV/worker sharing ACLs, cross-user and cross-app
   access, permission checks missing on sibling routes, IDOR with
   non-guessable IDs reached through a listing or share path.
3. Filesystem: path traversal, symlink handling, signed URL scope,
   WebDAV authorization, hosted-site origin isolation.
4. Workers and drivers: sandbox escape, credential scoping per app,
   AI/driver billing that yields unbilled or unbounded use.
5. Admin and internal endpoints reachable by ordinary users.
6. Mail: sender authentication on puter.com, account recovery flows.

## Output requirements per finding

- Title, severity (Critical/High/Medium/Low per BUG-BOUNTY.md ranges),
  CWE, confidence.
- Exact file:line locations at the scanned commit.
- Attacker preconditions and the victim action, if any.
- Step-by-step reproduction an operator can run with two declared test
  accounts, and the concrete impact on the victim account or system.
- Why it is not a known non-issue and not hardening.
- Suggested remediation.

Prefer fewer, verified, eligible findings over volume. Mark anything
uncertain as needs-review with the exact precondition left to prove.
