# CLAUDE.md — AI-REG-KB

## Environment Overview

This is an **AI Regulation Knowledge Base** project running in an Anthropic-hosted cloud environment (Ubuntu). Git operations route through a local proxy on `127.0.0.1:62100` — never directly to `github.com`. The `gh` CLI is **not available**. All commits are signed automatically via a custom SSH signing program.

## Bootstrap

```bash
# Verify git proxy connectivity
git ls-remote origin

# Confirm signing is configured
git config --get user.signingkey
git config --get gpg.format
```

## External Tool Configuration

### GitHub (via Local Proxy)

#### Connection

All git operations route through a **local proxy** — never directly to `github.com`.

- **Remote URL:** `http://local_proxy@127.0.0.1:62100/git/mjpensa/AI-REG-KB`
- The proxy intercepts push, fetch, and pull.
- Direct `github.com` URLs will **not** work.

> **Important:** The `gh` CLI is NOT available in this environment. Use `git` commands only.

#### Authentication

Proxy handles auth transparently. No tokens in git config.

```ini
[http]
    proxyAuthMethod = basic
```

#### Identity & Signing

```ini
[user]
    name = Claude
    email = noreply@anthropic.com
    signingkey = /home/claude/.ssh/commit_signing_key.pub
[gpg]
    format = ssh
[gpg "ssh"]
    program = /tmp/code-sign
[commit]
    gpgsign = true
```

All commits are automatically signed. The signing key and program are pre-configured in the cloud environment.

#### Access Policies

- Push **only** to `claude/*` branches (403 otherwise).
- Pushes to `main` directly will be **rejected**.
- An auto-merge workflow merges `claude/*` → `main` automatically. See **CI / CD Hooks**.

**Pre-push checklist:**

```bash
git branch --show-current | grep -q "^claude/" && echo "✔ branch OK" || echo "✗ must be claude/*"
git remote get-url origin | grep -q "127.0.0.1:62100" && echo "✔ remote OK" || echo "✗ must use proxy"
```

#### Smoke Test

```bash
git ls-remote origin && echo "✔ proxy OK" || echo "✗ proxy unreachable"
git log --show-signature -1 2>/dev/null | grep -q "Good" && echo "✔ signing OK" || echo "⚠ not verified yet"
```

#### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `403` on push | Wrong branch name | Use `claude/<session-id>` |
| `403` on push | Pushing to `main` directly | Use `claude/*` branch; auto-merge handles `main` |
| `repository not found` | Wrong proxy URL | Check `git remote get-url origin` — must be `127.0.0.1:62100` |
| `gh: command not found` | `gh` is not in cloud env | Use `git` commands only |
| Unsigned commit warning | Missing key or program | Verify `/home/claude/.ssh/commit_signing_key.pub` and `/tmp/code-sign` exist |
| Connection refused on `:62100` | Proxy not running | Restart the cloud session |

## CI / CD Hooks

### Auto-Merge Workflow

File: `.github/workflows/auto-merge-claude.yml`

This GitHub Actions workflow runs **on GitHub** (not in this cloud environment) whenever a push lands on a `claude/**` branch. It automatically merges the branch into `main`.

- **Trigger:** `push` to `claude/**`
- **Action:** Checks out `main`, merges the pushed branch, pushes `main`
- **Identity:** `github-actions[bot]`

> You do not need to create or modify this workflow — it was set up during project initialization.

## Troubleshooting

- **No network access to external URLs:** The cloud environment can only reach GitHub through the local proxy. Do not attempt `curl https://github.com` or similar.
- **Environment resets between sessions:** Any files outside the repo working tree are ephemeral. Always commit and push work to a `claude/*` branch before the session ends.
- **If the proxy is unreachable:** Try `git ls-remote origin`. If it fails, the session may need to be restarted.
