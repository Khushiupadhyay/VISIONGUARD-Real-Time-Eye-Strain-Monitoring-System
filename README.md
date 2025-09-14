# Eye Strain Monitor

A simple Python application that monitors your distance from the screen using webcam and alerts you when you're sitting too close.

## Installation

1. Install Python 3.7 or higher
2. Install required packages:
```bash
pip install opencv-python
```

## Usage

1. Run the application:
```bash
python eye_strain_monitor.py
```

2. Click "Setup Vision & Start" to configure your vision settings
3. Answer whether you wear glasses
4. If yes, enter your eye power for both eyes
5. The app will calculate your safe distance and start monitoring
6. You'll get alerts when sitting too close to the screen

## Features

- Personalized safe distance calculation based on vision
- Real-time face detection and distance estimation
- Audio and visual alerts when too close
- Random eye care tips
- Background monitoring
- Simple GUI with start/stop controls

## Requirements

- Python 3.7+
- OpenCV (opencv-python)
- Webcam access
- Windows OS (for winsound beep alerts)

## Notes

- The app uses your webcam to detect face position
- All processing happens locally on your device
- Safe distances are calculated based on standard optometry principles
- Alerts have a 10-second cooldown to avoid spam