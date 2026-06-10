# daybeat-legal

Public legal pages for **Daybeat** (App Store / TestFlight).

Live URL: **https://nbalandin-hash.github.io/daybeat-legal/**

## GitHub Pages setup

Repository → **Settings → Pages**

| Setting | Value |
|---------|-------|
| Source | Deploy from branch |
| Branch | **main** |
| Folder | **/docs** |

The site files live in [`docs/`](./docs/) (`index.html`, `privacy.html`).  
`docs/.nojekyll` disables Jekyll so static HTML deploys as-is.

## Update policy

From the iOS app repo:

```bash
cp "/path/to/Ios App/docs/legal/index.html" docs/
cp "/path/to/Ios App/docs/legal/privacy.html" docs/
cp "/path/to/Ios App/docs/legal/PRIVACY_POLICY.md" .
git add docs/ PRIVACY_POLICY.md
git commit -m "Update privacy policy"
git push origin main
```

## App Store Connect

| Field | URL |
|-------|-----|
| Privacy Policy URL | https://nbalandin-hash.github.io/daybeat-legal/ |
| Support URL | https://github.com/nbalandin-hash/daybeat-legal/issues |
