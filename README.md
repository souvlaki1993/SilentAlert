# SilentAlert

Mobile-first assistive monitoring research demonstration for the SilentAlert project.

## Published application files

The complete static web application is in [`silentalert-mobile/`](./silentalert-mobile/). The repository-root `index.html` redirects visitors to that folder, so GitHub Pages can be configured to publish from the `main` branch and repository root.

## Features

- Live phone microphone input processed locally using Web Audio RMS analysis
- Relative sound-level meter and threshold-based sound event logging
- Independently simulated FRONT / BACK / LEFT / RIGHT indicators
- Simulated single-axis VL53L0X distance and obstacle scenarios
- Activity log, settings, three operating modes, and offline app-shell caching
- Hardware integration placeholder for future ESP32 work

## Enable GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Wait for the Pages deployment to finish. Open the Pages URL on a smartphone using HTTPS.

The root page redirects to `/silentalert-mobile/`. Microphone access requires HTTPS, a supported browser, and an explicit tap on **START MICROPHONE**.

## Research limitations

The phone microphone provides a relative signal level, not calibrated dB SPL or four-way sound localization. Direction readings and VL53L0X distances are simulated. The hardware provider is not configured. This is a research demonstration, not a safety-rated system.
