# safewayhome/app → https://safewayhome.github.io/app/

Deploys the **SafeWayHome safety app** (the real React frontend, built straight from the public
product repo [`tlangstrom/GetHomeSafe`](https://github.com/tlangstrom/GetHomeSafe) — no code copied
here) to GitHub Pages at **/app**.

The app calls the FastAPI backend (DSRO routing, geocoding, FSM) on **Cloud Run**. That URL is set
once as a repo **variable** so we never rebuild code to change it:

```bash
gh variable set API_BASE --repo safewayhome/app --body "https://safewayhome-XXXX.run.app"
gh workflow run "Build & deploy SafeWayHome app to /app" --repo safewayhome/app   # rebuild
```

Without `API_BASE`, the app still loads (the map works) but route/search/safe-haven calls fall back
to empty — the frontend degrades gracefully. With it set, everything is live.

The team whiteboard lives at the org root: https://safewayhome.github.io/
