# AirMouse

AirMouse is a webcam-based virtual mouse. It tracks hand movement in front of a camera and maps that movement to the desktop pointer, with configurable pinch gestures for mouse actions.

The project explores a more natural, touch-free way to interact with a computer using computer vision.

## Features

- Live webcam capture and hand tracking
- Hand-position mapping to a configurable desktop workspace
- Motion smoothing with a One Euro filter
- Pinch detection with separate activation and release thresholds
- Configurable click cooldown and scroll behaviour
- Camera, processing, sensitivity and debug settings stored in `airmouse_config.json`

## Technology

- Python
- OpenCV
- MediaPipe
- PyAutoGUI
- NumPy

The pinned dependencies are listed in `AirMouse/requirements.txt`.

## Setup

The main application is in the `AirMouse` directory. The commands below are for Windows PowerShell and use Python 3.12, matching the environment suggested by the project configuration.

~~~powershell
cd AirMouse
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
~~~

## Run

With the virtual environment active:

~~~powershell
python main.py
~~~

Connect the webcam before starting the program. Keep your hand clearly visible and use steady lighting.

## Configuration

Edit `airmouse_config.json` to adjust camera and input behaviour. The supplied configuration includes settings for:

- Camera index, backend, resolution and frame rate
- Processing resolution
- Workspace calibration
- Pointer sensitivity and smoothing
- Pinch thresholds and click cooldown
- Scroll dead zone, step size and direction
- Debug display

The default camera index is `1`. Change it to `0` if that is the index used by your webcam.

## Notes

- The current configuration uses the Windows DirectShow camera backend by default. Other operating systems may require a different camera backend.
- PyAutoGUI controls the host computer's pointer. Test changes carefully and close other applications that may be using the webcam.
- Calibration and sensitivity values may need adjustment for a different camera position or display.

## License

No open-source license is currently specified. All rights remain with the repository owner unless a license is added.
