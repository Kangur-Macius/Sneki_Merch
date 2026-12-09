# Store Visit Log

Mobile web app for sales reps to log store calls: store, date, time in/out, person spoken to, tasks completed, stock issues, orders, competitor activity, notes, follow-up actions, photos and next visit date. Works offline and installs to the phone's home screen.

## Publish on GitHub Pages
1. Create a new repository and upload all files in this folder to the root.
2. Go to **Settings → Pages**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
3. After a minute the app is live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

## Install on a phone
- **iPhone:** open the link in Safari → Share → **Add to Home Screen**.
- **Android:** open in Chrome → ⋮ menu → **Install app** / **Add to Home screen**.

## Where the data lives
Visits are stored on the device in the browser (localStorage). Nothing is sent to a server, and data does not sync between devices.
Use **Settings → Export full backup** regularly; restore with **Import backup**. **Export visits (CSV)** opens in Excel.
Clearing Safari/Chrome website data will delete visits on that device.

## Customise
Stores and the task list can be edited in the app under **Settings**. To change the defaults for new installs, edit `DEFAULT_STORES` and `DEFAULT_TASKS` at the top of the script in `index.html`.
After updating files on GitHub, bump `CACHE` in `sw.js` (e.g. `svl-v2`) so installed copies refresh cleanly.
