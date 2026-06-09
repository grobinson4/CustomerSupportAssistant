# Secret Scanning

This repo blocks hardcoded secrets from being committed, using
[gitleaks](https://github.com/gitleaks/gitleaks) wired through
[pre-commit](https://pre-commit.com/).

## One-time setup (per clone)

```sh
# 1. Install gitleaks (pick one)
winget install gitleaks      # Windows
scoop install gitleaks       # Windows (scoop)
brew install gitleaks        # macOS / Linuxbrew

# 2. Install pre-commit
pip install pre-commit

# 3. Enable the git hook in this repo
pre-commit install
```

After this, every `git commit` scans your **staged** changes and aborts the
commit if a secret is detected.

## What it does

- **Scope:** staged changes only — it stops *new* secrets from entering history
  without choking on the existing tree.
- **Rules:** gitleaks' full built-in ruleset (AWS, Google OAuth, OpenAI, Stripe,
  Plaid, SendGrid, private keys, generic API keys, …), configured in
  [`.gitleaks.toml`](./.gitleaks.toml).
- **Allowlist:** lockfiles and `*.env.example`/template files only. Keep it
  conservative — never allowlist a real source file to silence a finding.

## Common tasks

```sh
# Full audit of the entire working tree + history (not just staged):
gitleaks detect

# Audit only the current working tree (uncommitted):
gitleaks detect --no-git

# Run the pre-commit hook manually:
pre-commit run gitleaks --all-files
```

## If a commit is blocked

1. **Real secret?** Remove it from the code, move it to an env var / approved
   store (KeePass / Heroku config / Azure), and—if it ever reached a commit—
   **treat it as compromised and rotate it.** `git rm --cached` + history scrub
   is secondary; rotation is what neutralizes exposure.
2. **False positive?** Prefer a narrowly-scoped allowlist entry in
   `.gitleaks.toml`, or an inline `gitleaks:allow` comment on the specific line.
   Do not disable the hook.

> ⚠️ The hook only runs for developers who completed the setup above. It is a
> guardrail, not a guarantee — server-side CI scanning is the complementary
> backstop (see the IEOS AUDIT-002 action items).
