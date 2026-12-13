# Phone apps (PWA bundle)

Each folder is one installable app: `index.html`, `manifest.webmanifest`, `sw.js`, two icons.

## Publish on GitHub Pages

```bash
# git >= 2.28, gh >= 2.0
git init -b main phone-apps && cd phone-apps
cp -r /path/to/pwa/* .
git add . && git commit -m "Add SR800 Roast Caller"
gh repo create phone-apps --public --source=. --push
gh api -X POST repos/{owner}/phone-apps/pages -f "source[branch]=main" -f "source[path]=/"
```

App URL: `https://<user>.github.io/phone-apps/roast/`

## Install on Android

Open the URL in Chrome, then menu > Add to Home screen > Install.
After the first load it runs offline, full screen, with its own icon.

## Update

Replace `index.html`, bump `VERSION` in `sw.js`, push. Reopen the app twice.

## Add another app (for example IC4 Ride Caller)

Copy `roast/` to `ic4/`, replace `index.html` with the other page, add the four
`<link>`/`<meta>` lines from the roast `<head>` and the service worker
registration line at the end of its script, then edit names in the manifest and
the cache prefix in `sw.js`.

The roast log lives in the browser storage of whichever origin you open, so the
Claude artifact and the GitHub Pages copy keep separate logs.
