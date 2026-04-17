# origins

## GitHub Multi-Account + Domain Troubleshooting Playbook

If your setup spans multiple GitHub accounts, orgs, enterprises, and custom domains, the most common breakages are usually a combination of identity, credentials, Pages mapping, and domain verification conflicts.

### 1) Inventory to collect first

Capture these before changing anything:

- GitHub accounts (personal/work/legacy)
- Enterprises and orgs you belong to
- Domains/subdomains and intended destination repo/site
- Exact symptoms (push failures, 404/SSL, wrong account attribution, domain verification errors)

### 2) Typical misconfigurations causing chaos

- **Identity mix-ups**
  - Same SSH key reused across accounts
  - Global `user.email`/`user.name` used for all repos
  - HTTPS credential helper serving the wrong token
- **Enterprise/org domain verification conflicts**
  - Domain already verified in another enterprise/org
  - SSO authorization loops due to account/enterprise mismatch
- **Pages + DNS wiring errors**
  - Same custom domain assigned to multiple repos
  - CNAME points to wrong `*.github.io` owner
  - Apex and `www` mapped inconsistently
  - Cloudflare proxy mode interfering during verification/SSL

### 3) Ground rules GitHub enforces

- One custom domain can only be attached to one Pages repo at a time.
- If `username.github.io`/`org.github.io` has a custom domain, project sites without explicit domains fall under that domain path.
- Enterprise domain verification should be centralized once, then inherited by orgs.

### 4) Target architecture (recommended)

- Prefer one primary human GitHub account with multiple verified emails.
- Use organizations for business/environment separation.
- If multiple human accounts are unavoidable:
  - Use distinct SSH keypairs per account.
  - Map keys with `~/.ssh/config` host aliases.
  - Set repo-local git identity (`user.name`, `user.email`).
  - Use explicit `gh auth switch` contexts.

### 5) Concrete debugging checklist

1. **Git identity sanity**
   - In each repo: verify `git config user.name` and `git config user.email`.
2. **Credential isolation**
   - Ensure each GitHub account has unique SSH keys.
   - Remove stale HTTPS credentials; re-auth per intended account.
3. **Pages mapping table**
   - Maintain a single source of truth: `domain -> owner -> repo -> expected URL`.
   - Ensure each custom domain appears in exactly one repo settings page.
4. **DNS validation**
   - Subdomains: `CNAME sub.example.com -> owner.github.io`.
   - Apex: follow GitHub-supported A/ALIAS strategy.
   - Keep Cloudflare records non-conflicting; verify TXT record placement exactly.
5. **Enterprise domain ownership**
   - Pick one enterprise as owner for each domain.
   - If blocked by prior verification elsewhere, request release or open GitHub Support with ownership proof.

### 6) Fast symptom-to-cause mapping

- **"Push goes to wrong account"** -> wrong SSH key or wrong HTTPS token selected.
- **"Commit attribution wrong/unverified"** -> `user.email` not verified in that account.
- **"Org access denied despite membership"** -> missing SSO authorization for token/key.
- **"Pages 404 / wrong site / SSL invalid"** -> domain attached to different repo or DNS target mismatch.
- **"Domain already verified"** -> domain locked by another org/enterprise.

Use this playbook to map current state to target state before making account, DNS, or Pages changes.
