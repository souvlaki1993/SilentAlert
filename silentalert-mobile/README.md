# SilentAlert mobile prototype

A mobile-first, browser-based research demonstration. It uses the phone's microphone for local relative sound-level detection and keeps simulated VL53L0X distance and four-channel direction data clearly separate.

## Files
- `index.html` — application UI and logic
- `manifest.webmanifest` — installable web-app metadata
- `sw.js` — caches the app shell for offline reopening after the first successful load
- `icon.svg`, `icon-192.png`, `icon-512.png` — application icons

## Run locally
For layout and simulation preview, open `index.html` in a browser. Microphone access generally requires HTTPS or localhost, so opening the file directly may not permit microphone use.

## Publish from a phone
This is a static site: no backend, database, account system, or API is required by the app itself. Upload all files in this folder to a static HTTPS host. For GitHub Pages, create a repository, upload the files to its root using the mobile browser, then enable Pages in repository Settings. Open the resulting HTTPS Pages URL on the phone. Hosting-provider steps and UI labels can change; follow the provider's current instructions.

Once the page has loaded online, the service worker can cache the app shell. Microphone access still requires a supported secure browser context and a user tap on **START MICROPHONE**. The browser may require an initial online visit before the app shell is cached.

## Test checklist
1. Open the HTTPS URL on a phone in portrait orientation.
2. Choose **Live microphone + simulated sensors**.
3. Tap **START MICROPHONE** and grant access.
4. Make a sound near the phone; confirm the relative meter responds and a sound event appears in Activity.
5. Confirm live mic mode displays **DIRECTION UNKNOWN** by default.
6. Open Settings, enable **Direction simulation**, and trigger FRONT/BACK/LEFT/RIGHT.
7. Adjust the simulated VL53L0X distance or select a scenario; the radar should move its single forward-axis marker.
8. Switch to **Full simulation** and trigger simulated sound/directions without enabling the microphone.
9. Switch to **Hardware integration** and confirm it shows unconfigured status, not fabricated readings.

## Important limitations
- The phone mic reading is a relative signal level, not calibrated dB SPL.
- One phone microphone does not provide four-way sound localization.
- A single VL53L0X is represented as a forward-axis distance measurement, not a 360-degree radar or object-coordinate sensor.
- The hardware provider is a placeholder; no ESP32 transport or endpoint has been invented.
- This is a research demo, not a safety-rated product.
