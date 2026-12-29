# MACRO PANEL — Railway deployment

## Files
- `index.html` — user panel (default homepage)
- `User.html` — same user panel under its original filename
- `admin.html` — admin panel
- `server.js`, `package.json`, `railway.json` — Railway Node static-server setup
- `database.rules.json` — converted Firebase Realtime Database rules (comments removed)
- `firebase-config-reference.txt` — original Firebase config reference

## Deploy
1. Upload/push the contents of this folder to a GitHub repository (the files must be at repository root).
2. In Railway, create a new project and deploy from that GitHub repository.
3. Railway detects Node; start command is `npm start`. It listens on Railway's `PORT`.
4. After deployment, user panel: `/`; admin panel: `/admin.html`.

## Required external configuration
- Firebase Authentication and Realtime Database must already be enabled in the Firebase project.
- The admin account must exist in Firebase Authentication. The admin page only allows the email configured in `admin.html`.
- Apply `database.rules.json` in Firebase Realtime Database > Rules only after reviewing and testing the rules.
- The ZapUPI key is currently empty in the supplied admin code (`window.ZAP_KEY = ""`). The user panel checks `window.ZAP_KEY` before starting an automatic deposit. Configure the real key through the app's intended payment settings/admin flow; do not commit a private gateway secret to GitHub.
- This repository is a static frontend. Railway hosting does not create Firebase accounts, supply the Firebase admin password, or implement a secure payment-verification backend.

## Security warning — review before public use
The supplied Firebase rules let an authenticated user write their own `users/{uid}` record, which may include their balance, and allow user writes to their own deposit/payment records. This can enable balance tampering or fake payment states if the client trusts those values. Do not use this for real payments or real balances until the database rules and payment flow are redesigned so balance changes are verified by a trusted server/webhook. The original rules are preserved in logic; comments were removed so the JSON is parseable.
