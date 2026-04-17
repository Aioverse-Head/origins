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
  - Mobile apps signed into different GitHub accounts than laptop/desktop
  - Old PAT/session cached on phone, while laptop uses a different identity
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

## Complete Inventory Template (Copy/Paste)

Use this as a single source of truth to map accounts, enterprises, orgs, repos, domains, and local machine identity settings.
Replace all ALL_CAPS placeholders (for example `YOUR_USERNAME`) with your real values.

### 1) Human accounts

```md
# GitHub Human Accounts

## Account 1
- Username:
- Profile URL: https://github.com/YOUR_USERNAME
- Primary email (GitHub profile):
- Other verified emails (work/personal):
- 2FA enabled: yes/no
- Login type: (password + 2FA / SSO-only / both)
- Intended usage: (e.g. personal, OSS, experiments)

### Local machine mapping
- SSH key file: ~/.ssh/
- SSH key fingerprint (from GitHub):
- HTTPS auth used: (PAT / browser login / none)
- git default identity:
- user.name:
- user.email:

---

## Account 2
- Username:
- Profile URL: https://github.com/YOUR_USERNAME
- Primary email:
- Other verified emails:
- 2FA enabled: yes/no
- Login type:
- Intended usage:

### Local machine mapping
- SSH key file: ~/.ssh/
- SSH key fingerprint:
- HTTPS auth used:
- git default identity:
- user.name:
- user.email:

# (Add more accounts as needed)
```

### 2) Enterprises

```md
# GitHub Enterprises

## Enterprise 1
- Name (in GitHub UI):
- Enterprise URL: https://github.com/enterprises/YOUR_ENTERPRISE_NAME
- Owner account (who controls it):
- Linked organizations:
  -
  -
- Verified domains (from enterprise settings):
  - Domain:
  - Verification status (as shown in UI):
  - TXT record value:
- SSO provider (if any): (Entra / Okta / custom / none)
- Intended scope: (e.g. all Aiotize production orgs)

## Enterprise 2
- Name:
- Enterprise URL:
- Linked organizations:
- Verified domains:
- SSO provider:
- Intended scope:

# (Add more enterprises as needed)
```

### 3) Organizations

```md
# GitHub Organizations

## Organization 1
- Name (slug):
- URL: https://github.com/YOUR_ORG_NAME
- Owning enterprise: (name or "none")
- Owners (human usernames):
  -
  -
- Members (summary):
  - Total:
  - External collaborators:
- Verified domains (org-level settings):
  - Domain:
  - Status (as shown in UI):
- Website URL on profile:
- Contact/support email on profile:
- 2FA requirement for members: enforced? yes/no
- Intended role: (e.g. main Aiotize code, internal tools, client work)

## Organization 2
- Name:
- URL:
- Owning enterprise:
- Owners:
- Members:
- Verified domains:
- Website URL:
- 2FA requirement:
- Intended role:

# (Add more orgs as needed)
```

### 4) Repositories

```md
# Repositories

## Repo 1
- Full name (owner/repo):
- Owner type: (user / org)
- Purpose: (e.g. main site, docs, infra-as-code, personal blog)
- Visibility: (public / private / internal)
- Default branch:
- Protected branches:
- Topics/tags:
- CI/CD:
  - GitHub Actions workflows:
  - External CI (if any):

### Access & permissions
- Who should have write access:
- Who should have admin access:
- External collaborators:

### GitHub Pages (if used)
- Pages enabled: yes/no
- Source: (branch / folder / GitHub Actions)
- Custom domain:
- Enforce HTTPS: yes/no

### Local git mapping
- Typical clone URL: (ssh / https)
- Expected git identity:
- user.name:
- user.email:

---

## Repo 2
- Full name:
- Owner type:
- Purpose:
- Visibility:
- Default branch:
- Pages config:
- etc.

# (Add more repos as needed)
```

### 5) Domains and DNS (GitHub + Cloudflare)

```md
# Domains and DNS Mapping

## Domain 1: example.com
- Registrar:
- DNS provider: (Cloudflare / other)
- Intended role: (e.g. main company site + docs)
- GitHub enterprise that owns/verified it:
- GitHub organizations that use it:
- TXT records related to GitHub:
  - Name/Host:
  - Value:
  - Purpose: (enterprise domain verification / Pages verification)

### GitHub Pages mappings for example.com
| Hostname / Path    | DNS record type | DNS target       | GitHub owner |
|--------------------|-----------------|------------------|--------------|
| example.com        | A or ALIAS      |                  |              |
| www.example.com    | CNAME           | OWNER.github.io  | org/user     |
| docs.example.com   | CNAME           | OWNER.github.io  | org/user     |
| blog.example.com   | CNAME           | OWNER.github.io  | org/user     |

- Notes / conflicts:
  - (e.g. "docs.example.com is still set in old repo X; must remove")

---

## Domain 2: otherdomain.in
- Registrar:
- DNS provider:
- Intended role:
- GitHub enterprise that owns/verified it:
- TXT records related to GitHub:

### GitHub Pages mappings for otherdomain.in
| Hostname / Path       | DNS record type | DNS target | GitHub owner |
|-----------------------|-----------------|------------|--------------|
| otherdomain.in        |                 |            |              |
| www.otherdomain.in    | CNAME           |            |              |
| blog.otherdomain.in   | CNAME           |            |              |

- Notes / conflicts:

# (Add more domains as needed)
```

### 6) Local devices config (laptops/servers/phone)

```md
# Local Device: <hostname-or-device-name>

- Device type: (laptop / workstation / server / phone / tablet)

## Git global config
- user.name:
- user.email:
- core.sshCommand (if set):

## Per-repo overrides (if any)
- Path: ~/path/to/repo
  - user.name:
  - user.email:
- Path: ~/path/to/other-repo
  - user.name:
  - user.email:

## SSH config (~/.ssh/config)
- Host github.com
  - HostName: github.com
  - User:
  - IdentityFile:
- Host github-aiotize
  - HostName: github.com
  - User: git
  - IdentityFile: ~/.ssh/id_ed25519_aiotize

## Stored HTTPS credentials
- Credential helper: (manager / osxkeychain / libsecret)
- Notable entries:
  - host: github.com -> username:
```

```md
# Phone / Mobile App Session Audit

- Device name:
- OS: (iOS / Android)
- GitHub app logged-in username:
- Third-party git app(s): (Working Copy / a-Shell / Termux / others)
- Per-app logged-in username:
- Auth type used by app: (PAT / OAuth / SSH / browser login)
- Token label/reference:
- Token scopes:
- SSO authorized for required orgs? yes/no
- Last time credentials were rotated:
- Observed symptoms on phone:
  - (e.g. repo missing, push denied, wrong account avatar, repeated SSO prompt)
```

If you share one filled sample (1 account + 1 enterprise + 1 org + 1 domain), this template can be used to identify exact conflict points quickly.
