# quickbooks-policy

Public GitHub Pages site for **Booky** Intuit app compliance (privacy, terms, OAuth landing pages).

This repository contains **static HTML only** — not the Booky application code.

## Enable GitHub Pages

1. Create a **public** repo named `quickbooks-policy` on GitHub.
2. Push this directory to `main`.
3. **Settings → Pages → Build and deployment**
   - Source: Deploy from a branch
   - Branch: `main` / `/ (root)`
4. Wait 1–2 minutes for HTTPS.

Site URL (replace `YOUR_GITHUB_USERNAME`):

```text
https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/
```

## Intuit Developer Portal — copy/paste

Replace `YOUR_GITHUB_USERNAME` with your GitHub username.

| Field | Value |
|-------|--------|
| **Host domain** | `YOUR_GITHUB_USERNAME.github.io` |
| **Privacy policy URL** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/privacy.html` |
| **Terms of service / EULA** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/terms.html` |
| **Launch URL** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/launch.html` |
| **Disconnect URL** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/disconnect.html` |
| **Connect / Reconnect URL** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/connect.html` |

See [INTUIT_PORTAL.md](INTUIT_PORTAL.md) for the full checklist.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | App home / overview |
| `privacy.html` | Privacy policy (required by Intuit) |
| `terms.html` | Terms of use / EULA |
| `connect.html` | Connect & reconnect instructions |
| `launch.html` | Post-authentication landing page |
| `disconnect.html` | Post-disconnect landing page |

## OAuth redirect URI (separate from above)

In **Keys & OAuth → Redirect URIs**, register the URI your app actually uses for OAuth callbacks, e.g.:

- `http://localhost:8765/callback` (local Booky connect flow), and/or
- `https://developer.intuit.com/v2/OAuth2Playground/RedirectUrl` (Playground)

Launch / Connect / Disconnect URLs are **customer-facing landing pages** for Intuit's app profile, not necessarily the OAuth `redirect_uri`.

## Push (first time)

```bash
cd quickbooks-policy
git init
git add .
git commit -m "Add GitHub Pages skeleton for Intuit app compliance"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/quickbooks-policy.git
git push -u origin main
```
