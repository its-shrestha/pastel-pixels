# Pixel Tracker


A privacy-first, mobile-friendly pastel "year in pixels" tracking web app built as a single self-contained HTML file (`index.html`). Privacy comes first: there are no accounts, no servers, no analytics, and no cloud sync—your sheets and entries never leave your device.

## Privacy First

- **100% local storage:** All tracking sheets, color legends, and daily entries stay in your browser's `localStorage` on your device.
- **Safe public hosting:** Publishing `index.html` to GitHub Pages only serves the static app code; visitors cannot see your colored cells, sheet names, or history.
- **No external telemetry:** Reminder scheduling and `.ics` alarm generation happen client-side in the browser.

## Features

- **Multi-sheet tracking:** Create new tracking sheets on demand and flip between them with `<-` and `->` navigation.
- **1–31 × Jan–Dec pixel grid:** Days on the vertical axis, months on the horizontal axis, complete with hatching for invalid calendar dates (like Feb 30 or Apr 31) and zoom controls.
- **Customizable color legend:** Assign meanings to color swatches, switch to an eraser when you mis-tap, and color cells directly.
- **Explicit save flow:** Tracks unsaved edits and commits changes to browser storage when you tap **Update**.
- **Daily reminder setup:** Configure a daily notification time inside the app, test browser notifications, and export a `.ics` daily alarm file for your phone's Calendar app.

## Quick Start

1. Open the page: [Pastel Pixels](https://https://its-shrestha.github.io/pastel-pixels/)
2. Open the reminder modal if you want to test notifications or download the `.ics` calendar alarm.
3. Happy tracking! Use the Update button to save your progress into your local storage.

## Storage & Limitations

- **Per-device storage:** Because privacy is enforced locally, entries do not sync automatically across devices or browsers.
- **Mobile background alerts:** Mobile browsers can throttle background tabs, so importing the generated `.ics` alarm into your calendar app is the most reliable way to get daily nudges.
- **Backup habit:** Clearing site data for the origin removes saved sheets, so keep an occasional manual export or copy of your state if you care about long-term history.

## Tech Stack

- Single-file HTML, CSS, and vanilla JavaScript (`index.html`)
- Browser `localStorage` for local-only persistence
- Client-side `.ics` calendar event export