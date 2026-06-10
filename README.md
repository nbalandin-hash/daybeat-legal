# daybeat-legal

Public legal pages for **Daybeat** (App Store / TestFlight).

## Publish to GitHub Pages

Repository: [github.com/nbalandin-hash/daybeat-legal](https://github.com/nbalandin-hash/daybeat-legal)

### Push files

From this folder:

```bash
git clone https://github.com/nbalandin-hash/daybeat-legal.git
cd daybeat-legal
cp /path/to/Ios\ App/docs/legal/index.html .
cp /path/to/Ios\ App/docs/legal/privacy.html .
cp /path/to/Ios\ App/docs/legal/PRIVACY_POLICY.md .
git add index.html privacy.html PRIVACY_POLICY.md README.md
git commit -m "Update privacy policy for location reminders (v1.1)"
git push origin main
```

Or upload `index.html` and `PRIVACY_POLICY.md` via GitHub web UI.

### Enable Pages

1. Repo → **Settings → Pages**
2. **Source:** Deploy from branch **main** / **root**
3. Save

Live URL (after 1–2 min):

**https://nbalandin-hash.github.io/daybeat-legal/**

Use in App Store Connect:

| Field | URL |
|-------|-----|
| Privacy Policy URL | https://nbalandin-hash.github.io/daybeat-legal/ |
| Support URL | https://github.com/nbalandin-hash/daybeat-legal/issues |
