# SilentAlert — Mono Mic Pan Estimate

A mobile-first browser research demonstration. This build is tuned for phones whose browser exposes one microphone channel.

## What's changed

- Requests a mono microphone stream where the browser permits it.
- Treats the phone/microphone's current facing direction as the **FRONT reference**.
- Shows a more prominent animated sound-alert banner when the relative microphone level crosses the configured threshold.
- Attempts a vibration alert on devices/browsers that support the Vibration API.
- Adds a **left / front / right pan meter**.
- Adds a manual intensity scan: enable phone orientation, hold the phone in one position, begin a sweep, slowly turn the phone left through front to right while a steady sound is active, then finish the sweep. The side with the strongest relative signal becomes the pan estimate.
- Keeps the simulated forward-axis VL53L0X obstacle radar separate.
- Keeps live microphone processing local; no raw audio is recorded or uploaded.

## Important interpretation limits

A single mono microphone has no left/right stereo channel difference. While the phone is stationary, one intensity value cannot identify whether a sound came from the left or right. The app therefore does **not** invent a live stereo pan from mono audio.

The left/right estimate is only available after a deliberate phone-rotation sweep. It compares relative sound intensity at different phone headings and reports the strongest side. This can be affected by the phone's microphone pickup pattern, reflections, background noise, source movement, and how steadily the phone is rotated. Treat it as an experimental hint, not reliable localization or measured source distance.

The FRONT marker is a reference orientation, not proof that the source itself is in front. Phone microphone readings are relative signal levels, not calibrated dB SPL. The VL53L0X display remains simulated. This is a research demonstration, not a safety-rated system.

## Publish / run

Serve this folder on HTTPS (GitHub Pages works) and open it in a modern mobile browser. Microphone permission is requested only when the user taps **START MICROPHONE**. In Settings, enable phone orientation, then use **START LEFT–RIGHT SWEEP** and **FINISH** while the sound source is active. Some browsers require a user gesture to grant device-orientation permission, and support varies by browser/device.

## Test checklist

1. Open the HTTPS URL on a phone.
2. Tap **START MICROPHONE** and grant microphone permission.
3. Confirm the channel display reports `FRONT MIC · MONO` / 1 channel.
4. Make a loud sound; confirm the prominent alert and relative meter respond.
5. Open Settings and enable phone orientation.
6. Keep the phone at one position and rotate it slowly left → front → right while a steady sound is active.
7. Tap **FINISH** and check the left/front/right intensity estimate. Repeat several times; inconsistent results should be reported as inconclusive.
8. Confirm the simulated obstacle radar remains independent.

## Browser notes

The browser's microphone track can expose fewer channels than the phone physically contains. Device orientation is requested separately; browsers that do not provide orientation readings cannot run the sweep. The app continues to detect sound intensity without orientation access.
