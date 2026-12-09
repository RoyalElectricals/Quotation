# Royal Electricals — Quotation & Accounts

Live site: https://royalelectricals.github.io/Quotation/

- **Website:** this repository, served by GitHub Pages (branch `main`, folder `/`).
- **Data and sign-in:** Firebase project `royal-electricals-okhla` (Firestore in `asia-south2` Delhi, Google sign-in).
- **Who can sign in:** only e-mails listed in the app under *User Data → Staff & roles*. Owners are set in the Firestore security rules.
- **Backups:** take one from the app's *Backup* page every week and keep it in Google Drive.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole app (screens, logic and the Firebase connection) |
| `logo.jpg`, `etira.jpg` | Pictures used in the app |
| `manifest.json`, `icon-192.png`, `icon-512.png` | "Add to Home screen" on phones |

To change the app, edit `index.html` and commit to `main`. The site updates in 1–2 minutes.
