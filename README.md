# quickbooks-policy

Public GitHub Pages site for **Booky** Intuit app compliance (privacy, terms, OAuth landing pages).

Repository: [github.com/marwanjaser/quickbooks-policy](https://github.com/marwanjaser/quickbooks-policy)

This repository contains **static HTML only** — not the Booky application code.

## Enable GitHub Pages

1. Open [github.com/marwanjaser/quickbooks-policy/settings/pages](https://github.com/marwanjaser/quickbooks-policy/settings/pages)
2. **Build and deployment**
   - Source: Deploy from a branch
   - Branch: `main` / `/ (root)`
3. Click **Save** and wait 1–2 minutes for HTTPS.

Live site:

```text
https://marwanjaser.github.io/quickbooks-policy/
```

## Intuit Developer Portal — copy/paste

| Field | Value |
|-------|--------|
| **Host domain** | `marwanjaser.github.io` |
| **Privacy policy URL** | `https://marwanjaser.github.io/quickbooks-policy/privacy.html` |
| **Terms of service / EULA** | `https://marwanjaser.github.io/quickbooks-policy/terms.html` |
| **Launch URL** | `https://marwanjaser.github.io/quickbooks-policy/launch.html` |
| **Disconnect URL** | `https://marwanjaser.github.io/quickbooks-policy/disconnect.html` |
| **Connect / Reconnect URL** | `https://marwanjaser.github.io/quickbooks-policy/connect.html` |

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

## Clone / update

```bash
git clone https://github.com/marwanjaser/quickbooks-policy.git
cd quickbooks-policy
# edit, then:
git add .
git commit -m "Update policy pages"
git push origin main
```
