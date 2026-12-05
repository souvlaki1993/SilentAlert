# SilentAlert

Mobile-first assistive monitoring research demonstration.

## Current Acoustic Radar

- Stereo-first microphone capture (`channelCount: ideal 2`); the app inspects the channels actually exposed by the browser and does not force mono.
- Calibrated multi-channel LEFT / RIGHT / FRONT / BACK bearing estimates.
- Reference-sound distance calibration and capped 0–10 m approximate range pings.
- Continuous radar sweep, loudness-sized sound pings and temporary session history.
- On-device YAMNet classification for broad sound groups where supported.
- Separate simulated forward-axis VL53L0X obstacle radar.

## Setup and calibration

1. Enable GitHub Pages from **Settings → Pages**, branch `main`, folder `/(root)`.
2. Open the HTTPS app on the phone and start the microphone.
3. Confirm that at least two audio channels are exposed. If the browser exposes mono, true left/right channel comparison is unavailable.
4. Keep the phone fixed and calibrate FRONT, RIGHT, BACK and LEFT using the same reference sound and source volume.
5. For distance, enter a known source distance (0.5–10 m), then capture the same steady reference sound for three seconds. Keep source and volume comparable during later measurements.

## Measurement limitations

Stereo direction depends on the channels actually exposed by the browser and a per-device calibration. Distance is estimated from relative RMS amplitude and assumes the same sound source, source level and similar acoustic conditions. The 0–10 m radar is a capped estimate, not a true ranging sensor. Reflections, automatic gain, device processing and unknown source loudness can cause large errors. YAMNet classifications are probabilistic. The VL53L0X display remains simulated. No raw audio is recorded or uploaded. This is a research prototype, not a safety-rated device.
