WEEKFIT — FREE PERSONAL TRAINING DASHBOARD

FILES
- index.html: the complete app
- manifest.json: home-screen / PWA metadata
- sw.js: offline cache support

RUN LOCALLY
Open index.html in a browser to use the tracker. For installable/offline PWA behaviour, serve it from HTTPS (or localhost).

FREE HOSTING WITH GITHUB PAGES
1. Create a free GitHub account and a new PUBLIC repository (for example: weekfit).
2. Upload index.html, manifest.json and sw.js to the repository root.
3. Open repository Settings > Pages.
4. Under Build and deployment, choose Deploy from a branch, select main and /(root), then Save.
5. Open https://YOUR-USERNAME.github.io/weekfit/.
6. On iPhone, open that URL in Safari, tap Share, then Add to Home Screen.

DATA & PRIVACY
- No account, API key, subscription, paid service, or external library is required.
- Routines, categories and activity history are stored in local browser storage on that device.
- Use Settings & backup > Download backup to export a JSON file.
- Use Import a backup on another device to transfer your data. There is no automatic cloud sync.
