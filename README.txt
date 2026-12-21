FTMO GUARDIAN AI – PWA starter

WHAT THIS VERSION DOES
- Live clock using the iPhone's current time, formatted for Vietnam (GMT+7).
- Countdown to the next manually entered economic event.
- Manual maintenance schedule display.
- Saves entered events on this device (localStorage).
- Installable PWA shell with offline app shell caching.

IMPORTANT LIMITATIONS
- This starter is NOT connected to FTMO calendar, ShowMyTrades, Apps Script, or Telegram.
- Event and maintenance entries are manual. Do not treat the sample UI as a live data feed.
- iPhone web push notifications are not configured.
- PWA installation requires HTTPS hosting. On iPhone, open the hosted URL in Safari, tap Share, then Add to Home Screen.

FILES
- index.html: app UI and logic
- manifest.webmanifest: install metadata
- sw.js: service worker
- icons/: app icons

NEXT STEP
Deploy this folder to an HTTPS static host (e.g. GitHub Pages). Then open the HTTPS URL in Safari on iPhone and Add to Home Screen.
