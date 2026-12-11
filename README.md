# GAROU PHYSIQUE

A private, mobile-first workout tracker with a black/red theme.

## Run locally
Open `index.html` in a modern browser. IndexedDB works on localhost and most browsers; PWA installation and offline caching require HTTPS or localhost.

## Host as an installable Android PWA
Upload all files in this folder to a static HTTPS host (for example GitHub Pages, Netlify, or Cloudflare Pages). Keep the file names and folder structure unchanged. Open the HTTPS URL in Chrome on Android, then use the browser menu > Install app / Add to Home screen. Open once while online so the service worker can cache the app.

## Data
Workout logs, measurements, skills, profile and PR records are stored in the browser's IndexedDB on this device. Use Settings > Export JSON backup regularly. Restoring replaces records in the backup categories. Clearing browser/site data can erase records. CSV export contains set-level workout history.

## Notes
- No login, account, cloud sync, or external analytics.
- No sample workout history is inserted; this avoids fake personal records.
- A day becomes Completed only when all scheduled gym exercises are checked. Opening a workout does not mark it complete.
- Sunday is treated as a recovery day.
