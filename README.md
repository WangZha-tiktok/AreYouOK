# Are You OK? Toilet Jam — Legal Pages

Static site hosting the Terms of Service and Privacy Policy for the game
**Are You OK? Toilet Jam**, published by **XILOVOTHOS LLC**
(Utah entity no. 14755651-0160, 638 S 1200 E, Salt Lake City, UT 84102, USA).

## Files

| File | Purpose | Becomes this URL |
|---|---|---|
| `index.html` | Legal hub / landing page | `https://<user>.github.io/<repo>/` |
| `terms.html` | Terms of Service | `https://<user>.github.io/<repo>/terms.html` |
| `privacy.html` | Privacy Policy | `https://<user>.github.io/<repo>/privacy.html` |
| `style.css` | Shared stylesheet | — |
| `.nojekyll` | Tells GitHub Pages not to run Jekyll | — |

No build step, no dependencies, no external fonts or CDNs — plain static files.

## Deploy on GitHub Pages (5 minutes)

1. On GitHub, create a **new public repository**, for example `areyouok-legal`.
2. Upload every file in this folder to the **root** of that repository
   (drag and drop on the repo page works; keep `style.css` next to the HTML files).
   Make sure `.nojekyll` is uploaded too — it is a hidden file, so use
   "Add file → Upload files" rather than the web editor if needed.
3. Repository **Settings → Pages**:
   - Source: `Deploy from a branch`
   - Branch: `main`, folder: `/ (root)` → **Save**
4. Wait 1–2 minutes, then open:
   - `https://<your-username>.github.io/areyouok-legal/`
5. Verify these two URLs load **directly over https, with no redirect**:

```
https://<your-username>.github.io/areyouok-legal/terms.html
https://<your-username>.github.io/areyouok-legal/privacy.html
```

Those two URLs are what you paste into the TikTok for Developers form.

## Notes for the TikTok form

- **Both URLs must start with `https://`** and must be the final page, not a
  shortener or a redirect. The GitHub Pages URLs above satisfy this.
- **Domain of your service**: if you host on `github.io`, enter
  `<your-username>.github.io`.
- Test in a **private/incognito window** before submitting — a page that only
  loads for you (e.g. a private repo with Pages off) is the most common cause
  of rejection.
- If TikTok rejects the `github.io` domain as a shared host, register a cheap
  domain (e.g. `xilovothos.com`), add it under **Settings → Pages → Custom
  domain**, and use `https://xilovothos.com/terms.html` instead.

## Updating the documents

Edit the relevant HTML file, then bump the "Effective date" and "Version" line
at the top of that page. Both pages currently read **December 4, 2026 — Version 1.0**.

The contact address used throughout is `xilovothos@hotmail.com`. If that
mailbox changes, replace it in all three HTML files (one `mailto:` and two
visible occurrences per file).

## Disclaimer

These documents were drafted for this specific game from its actual data
practices (no account, local-only progress, TikTok ad SDK, aggregate gameplay
analytics, no in-app purchases). They are not legal advice. If you plan to add
accounts, purchases, cloud saves or new ad networks, have a lawyer review the
text again.
