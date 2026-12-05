# SilentAlert mobile prototype — Acoustic Radar

A mobile-first browser-based research demonstration. This update adds an **experimental acoustic radar** that analyzes the audio channels actually delivered by the phone browser, while keeping the simulated VL53L0X obstacle radar separate.

## What this version includes

- Requests four audio channels as a preference, then analyzes the channel count actually exposed by the browser
- Shows independent relative signal levels for the available audio channels
- Provides four-side calibration for FRONT, RIGHT, BACK, and LEFT
- Shows an experimental directional estimate only when the channel pattern is sufficiently distinct
- Displays an undirected sound-activity pulse when only one channel is exposed
- Stores calibration profiles and event metadata locally; it does not record or store raw microphone audio
- Keeps the simulated forward-axis VL53L0X obstacle radar independent from the acoustic radar
- Includes Monitor, Activity, and Settings screens, simulation controls, and a hardware integration placeholder

## Important limitations

- A phone may contain several physical microphones, but the operating system or browser may combine them into a mono or stereo stream. The app can analyze only the channels actually exposed to the browser; it cannot guarantee access to every physical microphone.
- Four-direction calibration is experimental. Keep the phone fixed and capture several short claps or taps from FRONT, RIGHT, BACK, and LEFT. The estimate matches the current channel-level pattern against the saved calibration profiles; it is not reliable or safety-rated sound localization.
- With one exposed channel, the app detects sound activity and shows an undirected pulse only. It does not invent a bearing.
- With two or more channels, a bearing is shown only after calibration and when the current pattern is sufficiently distinct. Device processing and microphone placement may still make estimates unreliable.
- The acoustic radar marker radius represents relative signal level, not measured source distance.
- Phone microphone readings are relative signal levels, not calibrated dB SPL.
- The VL53L0X reading remains simulated. A single VL53L0X is not a 360-degree radar and does not provide exact object coordinates or bearing.
- This is a research demo, not a safety-rated product. It does not guarantee hazard detection or prevent accidents.

## Run locally

For a visual and simulation preview, serve this folder using a local static server. Microphone access generally requires HTTPS or localhost; opening the HTML file directly may not permit microphone use.

## Publish on GitHub Pages

1. In this repository, open **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. Open the published HTTPS site on a smartphone.

The repository root redirects to this application folder. The app entry page assembles its compressed, static application package locally in the browser; it does not contact a backend. The service worker caches the entry page and package segments after a successful online load, so the app shell can be reopened offline afterward.

Microphone access still requires a supported secure browser context and an explicit tap on **START MICROPHONE**.

## Test checklist

1. Open the HTTPS URL on a phone in portrait orientation.
2. Select **Live microphone + simulated sensors**.
3. Tap **START MICROPHONE** and grant permission.
4. Check the number of audio channels the browser exposes in Settings.
5. If at least two channels are exposed, keep the phone stationary and calibrate FRONT, RIGHT, BACK, and LEFT using several short claps or taps from each side.
6. Make sounds around the phone and observe the estimated bearing and individual channel bars.
7. If only one channel is exposed, confirm the app shows sound activity without inventing a direction.
8. Adjust the simulated VL53L0X distance and confirm the forward obstacle radar remains independent.
9. Use Full Simulation to test the manually triggered four-direction demonstration.
10. Confirm Hardware mode remains unconfigured.
