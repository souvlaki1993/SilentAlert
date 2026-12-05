# SilentAlert — Stereo Acoustic Radar with Calibrated Range Estimate

Mobile-first browser research demonstration for phones whose browser can expose separate audio channels.

## Acoustic Radar

- Requests stereo microphone audio (`channelCount: ideal 2`) and inspects the actual channel count exposed by the browser. It does not force mono.
- Shows separate LEFT CH / RIGHT CH levels when two channels are available.
- Uses per-device FRONT / RIGHT / BACK / LEFT reference-sound captures to estimate bearing from the multi-channel signal pattern. Direction is shown only after calibration and when the pattern has a useful match.
- Adds reference-distance calibration: enter a measured source distance (0.5–10 m), play a steady reference sound from the same speaker/source for three seconds, then keep that source's volume and sound type comparable during later tests.
- Estimates subsequent range from the relative RMS amplitude ratio and plots each detected sound as a ping on a 0–10 m radar scale.
- Ping size represents relative sound intensity; pings fade after approximately eight seconds.
- Uses on-device YAMNet audio classification for broad sound groups (speech, impact, vehicle, alarm/siren, or unknown) where the model and runtime can load.
- Keeps a temporary event history for the current monitoring session.
- Keeps the forward VL53L0X obstacle visualization separate; it remains simulated.

## Calibration workflow

1. Open the HTTPS app on the phone and start microphone monitoring.
2. Confirm the browser reports at least two audio channels. If it reports one channel, the browser/OS is providing mono and live left/right channel comparison is unavailable.
3. Keep the phone fixed. Use the same steady reference sound and same speaker volume from FRONT, RIGHT, BACK and LEFT; capture each direction in Settings.
4. For distance, place that same source at a measured distance between 0.5 m and 10 m. Enter the distance and tap **CALIBRATE REFERENCE SOUND**, then play the reference sound steadily for three seconds.
5. Keep the source's volume and sound type the same when testing. Review the approximate pings and compare them with known distances.

## Important limitations

- The browser/OS may expose only one channel even when the phone has multiple physical microphones. The app requests stereo but cannot force hardware channels to be provided. With one channel, left/right localization is unavailable; no synthetic stereo is invented.
- Two browser channels are not automatically a calibrated microphone array. Per-phone direction calibration is required, and reflections, device orientation, microphone processing, source movement and channel mapping can affect bearing.
- Distance estimation uses a simplified free-field pressure-amplitude model: estimated range = reference range × (reference RMS / current RMS). It is meaningful only when the same source, sound character, playback level, microphone gain and environment remain comparable. It cannot infer the distance of arbitrary unknown sounds from loudness alone.
- The 0–10 m radar scale is a capped estimate, not a range sensor. Reflections, AGC, noise suppression, source directivity and background noise can cause large errors.
- YAMNet labels are probabilistic and may be wrong or unknown. Raw microphone audio is processed locally and is not recorded or uploaded by the app.
- The VL53L0X obstacle display remains simulated. This is a research prototype, not a safety-rated system.

## Publish / run

Serve this folder over HTTPS (GitHub Pages works) and open it in a modern mobile browser. Microphone permission is requested only after tapping **START MICROPHONE**. Model/runtime download requires an internet connection the first time; later availability depends on browser caching. Keep the page open while testing.
