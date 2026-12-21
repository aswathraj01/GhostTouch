# 👻 GhostTouch

Control your desktop pointer with one hand and a webcam. GhostTouch uses MediaPipe for hand landmarks, OpenCV for the camera preview, and PyAutoGUI for mouse input on your primary display.

## 🚀 Quick start

Use Python 3.12 with Tkinter, a webcam, and a desktop session that allows simulated mouse input. Start with a fresh virtual environment to avoid mixing OpenCV packages.

```bash
git clone https://github.com/aswathraj01/GhostTouch.git
cd GhostTouch
python -m venv .venv
```

Activate the environment: use `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS/Linux.

```bash
python -m pip install -r requirements.txt
python ghosttouch.py
```

The requirements pin MediaPipe and OpenCV versions that work with the legacy Hands API. If an older environment reports that MediaPipe has no `solutions` attribute, create a fresh environment and reinstall from `requirements.txt`. Do not add a second OpenCV package; both provide `cv2`.

## 🖐️ Controls

Adjust the pinch distance, scroll threshold, and click cooldown, then select **Start GhostTouch**. Try it over a blank area first: gestures send real mouse input.

| Gesture | Action |
| --- | --- |
| Move your index finger | Move the pointer |
| Pinch index finger and thumb | Left-click |
| Pinch middle finger and thumb | Right-click |
| Move your index finger vertically past the threshold | Scroll |
| Press **Q** with the camera preview focused | Quit |

## 🧰 Code and testing

- `ghosttouch.py`: webcam loop, preview, and primary-display mapping
- `gestures.py`: click and scroll detection
- `calibration_ui.py`: sensitivity and cooldown controls

To smoke-test the setup, launch on a non-1080p display, move your index finger across the camera view, check that the pointer stays within the primary screen, and press **Q** to quit. If the camera won’t open, check camera permissions and close other apps using it. Dragging and two-hand gestures are not wired into the main app.
