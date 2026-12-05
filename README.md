# SilentAlert

Mobile-first assistive monitoring research demonstration for the SilentAlert project.

## Published application

The current **Acoustic Radar** version is in [`silentalert-mobile/`](./silentalert-mobile/). The repository root `index.html` redirects visitors to the app.

## Features

- Live phone microphone processing using local Web Audio channel analysis
- Relative sound-level meter and event logging; no raw audio recording
- Multi-channel acoustic radar with four-side calibration when the browser exposes multiple distinct audio channels
- Explicit undirected sound-activity state when the browser exposes only one channel
- Separate simulated VL53L0X forward-distance radar and obstacle scenarios
- Monitor, Activity, and Settings screens
- Hardware integration placeholder for future ESP32 work
- Static hosting and offline app-shell caching

## Enable GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then save.
4. Wait for deployment, then open the published HTTPS URL on a smartphone.

The root page redirects to `/silentalert-mobile/`. Microphone access requires a supported secure browser context and a user tap on **START MICROPHONE**.

## Research limitations

The phone browser may expose one or more audio channels, but this does not guarantee separate access to the phone's physical microphones. Acoustic direction estimation is experimental and requires calibration when multiple channels are available. Microphone values are relative signal levels, not calibrated dB SPL. The VL53L0X obstacle radar remains simulated. This is a research demonstration, not a safety-rated system.
