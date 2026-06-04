# Intuit Developer Portal — Booky URLs

Replace **`YOUR_GITHUB_USERNAME`** everywhere below after GitHub Pages is live.

## App information

| Field | Enter this |
|-------|------------|
| **App name** | Booky (or AccApp — match your Intuit app) |
| **Host domain** | `YOUR_GITHUB_USERNAME.github.io` |

No `https://` for host domain.

## Legal URLs (HTTPS, public, no login)

| Field | URL |
|-------|-----|
| Privacy policy | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/privacy.html` |
| Terms of service / EULA | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/terms.html` |

## OAuth / user journey URLs (include `https://`)

| Field | URL |
|-------|-----|
| **Launch URL** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/launch.html` |
| **Disconnect URL** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/disconnect.html` |
| **Connect / Reconnect URL** | `https://YOUR_GITHUB_USERNAME.github.io/quickbooks-policy/connect.html` |

### What each page is for

- **Launch URL** — Shown after the user successfully authenticates with Intuit. Static “you’re connected” message; Booky runs locally.
- **Disconnect URL** — Shown when the user disconnects the app from QuickBooks.
- **Connect / Reconnect URL** — Entry point when connecting or re-authorizing; explains internal setup steps.

## Redirect URIs (Keys & OAuth tab)

These are **different** from Launch/Connect/Disconnect. Add every OAuth callback you use:

```text
http://localhost:8765/callback
https://developer.intuit.com/v2/OAuth2Playground/RedirectUrl
```

Must match **exactly** what your OAuth client sends as `redirect_uri`.

## Scopes

```text
com.intuit.quickbooks.accounting
```

## Production checklist

- [ ] GitHub Pages live and HTTPS works
- [ ] Privacy + Terms URLs load without login
- [ ] Launch / Disconnect / Connect URLs load without login
- [ ] Production OAuth completed; `refresh_token` + `realm_id` in 1Password
- [ ] `make qbo-ping` succeeds against production company
