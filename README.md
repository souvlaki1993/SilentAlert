# SilentAlert

Mobile-first assistive monitoring research demonstration. The current version is tuned for a phone that exposes a single mono microphone channel.

## Current application

- Live relative sound-level detection from the phone microphone, processed locally
- Prominent animated sound alert and optional browser vibration feedback
- FRONT as the phone/microphone reference direction
- Experimental LEFT / FRONT / RIGHT intensity estimate using a manual phone-rotation sweep
- Separate simulated forward-axis VL53L0X obstacle radar
- Activity log, settings, and a hardware integration placeholder

## Enable GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Select **Deploy from a branch**.
3. Choose branch **main** and folder **/(root)**, then save.
4. Open the published HTTPS URL on a smartphone. The repository root redirects to `silentalert-mobile/`.

## Mono microphone limitations

One mono microphone cannot produce a left/right stereo difference while stationary. The FRONT label identifies the phone's chosen reference orientation, not the source position. A left/right hint is calculated only after the user enables device orientation and deliberately sweeps the phone through the active sound; it chooses the strongest relative intensity sector. This is experimental and may be affected by microphone pickup pattern, reflections, background noise, and motion. It is not reliable localization or a safety-rated feature.

The phone's signal level is relative, not calibrated dB SPL. The VL53L0X obstacle information is simulated. No raw audio is recorded or uploaded.
