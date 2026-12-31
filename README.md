# MyFit 2027

A private, mobile-first fitness tracker built with HTML, CSS, vanilla JavaScript and IndexedDB.

## Launch

Do **not** rely on `file://` for PWA features. Serve this folder over localhost or HTTPS.

### Quick local server
- Install Python 3 if needed.
- Open a terminal in the `MyFit-2027` folder.
- Run `python -m http.server 8000`
- Open `http://localhost:8000` in a browser.

On Android, localhost refers to the phone itself. To use the app on your phone from a computer-hosted server, serve it on a trusted HTTPS host or use a local network server with an HTTPS setup. PWA installation and service workers require HTTPS, except localhost.

## Android installation
Open the HTTPS app URL in Chrome, open the browser menu, and choose **Install app** or **Add to Home screen** when available.

## Data persistence
Records are stored in the browser's IndexedDB database named `MyFit2027`. The app also uses localStorage only for the theme preference. IndexedDB persists across refreshes and browser restarts, but clearing browser/site data, uninstalling some browser profiles, or storage pressure may remove data. Use JSON backups regularly.

Every saved log is committed to IndexedDB. Progress photos are stored as data URLs in IndexedDB and remain on the device/browser profile; avoid very large files.

**Important:** Editing IndexedDB records does not rewrite `index.html`, JavaScript, or any JSON source file. The app's live data is separate from its source code. Export JSON to create a portable backup.

## Backup and restore
Settings → Export JSON backup downloads all stores. Settings → Import JSON merges records by ID and does not silently replace the database. Existing matching IDs are updated. For a clean replacement, first use Reset all app data (after backing up), then import the backup. CSV exports are available for weight, workout, and nutrition logs.

## Offline behavior
The service worker caches the app shell after the first successful visit over localhost/HTTPS. The initial visit needs connectivity to load the shell. The optional Google font falls back to system fonts when offline.

## Fitness and safety notes
- Calorie, BMR, maintenance, and food-library values are estimates. Adjust targets based on observed trends and qualified advice.
- Exercise drawings are schematic pose cues, not medical/anatomical instruction videos. Use the written technique and stop if an exercise causes pain.
- The supplied schedule and progression are editable; the workout A/B alternating schedule is a starting template.
- Browser notifications and File System Access API writing are not implemented. Standard browser downloads are used.

## Current implementation scope
Included: onboarding, editable profile/targets, IndexedDB persistence, dashboard, exercise library and workout execution, nutrition diary and editable food library, weight/body measurement logs, private progress photos, calendar, charts/summary views, JSON merge import/export, CSV exports, themes, responsive navigation, service-worker caching.

Limitations: the exercise visuals are locally stored schematic start/movement illustrations rather than true motion-captured animations. The calendar month selector, advanced analytics (exercise-specific PR graphs and calorie/protein trend charts), workout plan editor, and File System Access API integration are not included in this first deliverable. Exercise edits and full history edit flows are also limited. This README deliberately lists these gaps rather than claiming unsupported functionality.
