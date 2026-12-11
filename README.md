# Field of View Calculator

Measure horizontal, vertical and diagonal field of view plus scene width, height and area for any sensor, lens and subject distance.

Free tool: [The Yield Grid](https://theyieldgrid.com/field-of-view-calculator/)

## 1. Full-frame portrait: 50 mm lens, 3.00 m distance

Rules from the tool: HFOV = 2 × atan(sensor width / (2 × focal length)) × (180 / π); VFOV uses sensor height the same way; scene width = distance × sensor width / focal length; scene height = distance × sensor height / focal length; pixel density (PPM) = horizontal pixels / scene width in metres.

- HFOV: 2 × atan(36.0 / 100) = 2 × 19.80° = 39.6°.
- VFOV: 2 × atan(24.0 / 100) = 2 × 13.50° = 27.0°.
- Scene width: 3.00 × 36.0 / 50.0 = 2.16 m (7.09 ft).
- Scene height: 3.00 × 24.0 / 50.0 = 1.44 m (4.72 ft).
- Scene diagonal: 2.60 m; scene area: 3.11 m².
- 1080p DORI: 1920 / 2.16 = 888.9 PPM — Identify (≥ 250 PPM).
- Crop factor: 1.00 (43.27 mm full-frame diagonal).

A 50 mm lens on full-frame at 3 m frames 2.16 m wide — enough to identify a face at 1080p.

## 2. Full-frame landscape: 24 mm lens, 10.00 m distance

- HFOV: 2 × atan(36.0 / 48) = 2 × 36.87° = 73.7°.
- VFOV: 2 × atan(24.0 / 48) = 2 × 26.57° = 53.1°.
- Scene width: 10.00 × 36.0 / 24.0 = 15.00 m (49.21 ft).
- Scene height: 10.00 × 24.0 / 24.0 = 10.00 m (32.81 ft).
- Scene diagonal: 18.03 m; scene area: 150.00 m².
- 1080p DORI: 1920 / 15.00 = 128.0 PPM — Recognize (≥ 125 PPM).

Same sensor, wider lens: the frame grows from 2.16 m to 15.00 m wide, and the DORI rating drops from Identify to Recognize.

DORI tiers per IEC 62676-4: Identify ≥ 250 PPM, Recognize ≥ 125 PPM, Observe ≥ 62.5 PPM, Detection ≥ 25 PPM. Standards: ISO 12233 & IEC 62676-4.

## Try it

Run your own sensor, lens and distance through the calculator for the exact angles and scene size.
