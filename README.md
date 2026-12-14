# LPR HUD

An iPhone-only web app that turns your phone into a mobile "LPR unit". It draws a surveillance-style HUD over your live camera or over a clip from Photos, then records it as an MP4 for TikTok or Instagram.

**Open it on your iPhone in Safari:** https://ryant6969-cmyk.github.io/lpr-hud/

Tip: tap Share, then **Add to Home Screen** to run it full screen like an app. Other devices only see an "open this on your iPhone" screen.

## What it does

- Finds cars, trucks, buses, motorcycles, people, bikes, traffic lights and stop signs, and tracks each one with a unit number. A car keeps its number, ID and plate when it's hidden for a moment behind a pole or another car, and a plate it already read brings back the same unit number.
- Identifies what it sees, on the phone and for free:
  - Cars: brand and model (for example MERCEDES-BENZ GLE, HONDA CIVIC, DODGE DURANGO), paint color and body style. When it's only sure of the brand it shows that, like "WHITE ACURA SEDAN", and the read card shows its best guess with a percentage ("POSSIBLE HONDA ACCORD // 38%"). A car it couldn't name yet gets another look from a new angle every few seconds.
  - People: man or woman, hair color (or hat, hood, bald) and top color.
  - Drops parts of your own car (side mirror, dashboard) that the detector mistakes for cars.
- Labels what each one is doing:
  - Vehicles show as PARKED, STOPPED or MOVING, with a direction and an estimated speed.
  - People show as STANDING, WALKING or RUNNING.
  - It accounts for your own camera moving, so parked cars don't show as moving while you pan, walk or drive. Each car is compared with the ground and background right around it, and it only counts as moving when it keeps going the same way for over half a second.
- Saves the sharpest frame of each car for the read cards, skipping frames that are blurred by motion.
- Reads license plates from the full-resolution camera image (4K when the phone allows), combining many frames per car and using New York plate rules (3 letters, 4 numbers) to fix mix-ups like 6/G and 5/S. It picks the plate that belongs to each car (not the one on the car in front of it), skips dealer plate inserts, and never locks a read with a character missing. A plate locks in only once it's sure; until then it shows the characters it has, with blocks for the rest. Saved videos mask plates by default, since you'd be posting other people's plates. You can turn that off in Settings.
- Zoom buttons (0.5×, 1×, 2×, 3×, 5× when the camera allows) and a Telephoto lens option in Settings. Zooming in on a car is the best way to get clean plate reads.
- Adds sky and grass tags, traffic-light color, a header with time, sun position, GPS and live weather, a "recent reads" strip and a frame counter.
- Has three overlay modes:
  - **Scan:** reads every car and shows the latest identified car and plate.
  - **Target:** locks onto one car as the "watchlist target". Tap a car to lock it.
  - **Host:** identifies the car you're filming from, one feature at a time, then reveals its profile. You edit the checklist in Settings.

## Using it

- **Live tab:** tap Start camera, then use the round button to record. Allow camera and location access when Safari asks.
- **Video tab:** choose a clip from Photos, tap Analyze, play it back, then tap Export. Keep the screen open while it scans, identifies and renders.
- When a clip is ready, tap **Save video**, then pick Save Video to put it in Photos.

Everything runs on the phone and costs nothing: no account, no API key, and your videos never leave the phone. The first visit downloads about 120 MB of AI models (best on Wi-Fi), then they're saved on the phone. Live weather comes from Open-Meteo using your approximate location. You can turn identification off in Settings to skip its 85 MB model.

Speeds and ranges are estimates from a single camera. A speed only shows when the app could actually measure the car's motion, and your own speed comes from GPS. Make and model come from an on-phone image model, so the app only names them when it's confident and otherwise shows the brand, or color and body style.

## Third-party parts

| Part | Use | License |
| --- | --- | --- |
| [Ultralytics YOLO26n](https://github.com/ultralytics/ultralytics) (`models/yolo26n.onnx`) | object detection | AGPL-3.0 |
| [open-image-models](https://github.com/ankandrew/open-image-models) YOLOv9-t plate detector (`models/plate_det.onnx`) | plate detection | MIT |
| [fast-plate-ocr](https://github.com/ankandrew/fast-plate-ocr) CCT-S v2 global model (`models/plate_ocr_v2.onnx`) | plate reading | MIT |
| [SigLIP 2](https://huggingface.co/timm/ViT-B-16-SigLIP2) ViT-B/16 image encoder, 8-bit/4-bit (`models/attr_sig2.onnx`, label embeddings in `attr_sig2_text.bin`) | car make and model, color, body, people | Apache-2.0 |
| [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) 1.31.1 (`vendor/`) | on-device inference | MIT |
| [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) (`fonts/`) | HUD font | OFL-1.1 |
