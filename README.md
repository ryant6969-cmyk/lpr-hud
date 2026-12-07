# LPR HUD

An iPhone-only web app that turns your phone into a mobile "LPR unit". It draws a surveillance-style HUD over your live camera or over a clip from Photos, then records it as an MP4 for TikTok or Instagram.

**Open it on your iPhone in Safari:** https://ryant6969-cmyk.github.io/lpr-hud/

Tip: tap Share, then **Add to Home Screen** to run it full screen like an app. Other devices only see an "open this on your iPhone" screen.

## What it does

- Finds cars, trucks, buses, motorcycles, people, bikes, traffic lights and stop signs, and tracks each one with a unit number.
- Labels what each one is doing:
  - Vehicles show as PARKED, STOPPED or MOVING, with a direction and an estimated speed.
  - People show as STANDING, WALKING or RUNNING.
  - It accounts for your own camera moving, so parked cars don't show as moving while you pan or drive.
- Reads license plates on screen. Saved videos mask the plates by default, since you'd be posting other people's plates. You can turn that off in Settings.
- Adds sky and grass tags, traffic-light color, vehicle color, a header with time, sun position, GPS and live weather, a "recent reads" strip and a frame counter.
- Has three overlay modes:
  - **Scan:** reads every car and shows the latest plate read.
  - **Target:** locks onto one car as the "watchlist target". Tap a car to lock it.
  - **Host:** identifies the car you're filming from, one feature at a time, then reveals its profile. You edit the checklist in Settings.

## Using it

- **Live tab:** tap Start camera, then use the round button to record. Allow camera and location access when Safari asks.
- **Video tab:** choose a clip from Photos, tap Analyze, play it back, then tap Export. Keep the screen open while it renders.
- When a clip is ready, tap **Save video**, then pick Save Video to put it in Photos.

Everything runs on the phone. The first visit downloads about 35 MB of AI models, then Safari caches them. Live weather comes from Open-Meteo using your approximate location.

Speeds and ranges are estimates from a single camera. Treat them as part of the look, not as measurements.

## Third-party parts

| Part | Use | License |
| --- | --- | --- |
| [Ultralytics YOLO26n](https://github.com/ultralytics/ultralytics) (`models/yolo26n.onnx`) | object detection | AGPL-3.0 |
| [open-image-models](https://github.com/ankandrew/open-image-models) YOLOv9-t plate detector (`models/plate_det.onnx`) | plate detection | MIT |
| [fast-plate-ocr](https://github.com/ankandrew/fast-plate-ocr) CCT-XS global model (`models/plate_ocr.onnx`) | plate reading | MIT |
| [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) 1.31.1 (`vendor/`) | on-device inference | MIT |
| [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) (`fonts/`) | HUD font | OFL-1.1 |
