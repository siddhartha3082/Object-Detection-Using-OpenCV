
# Object Detection Using YOLO

This project performs real-time object detection using a YOLO model.  
Users must download the necessary YOLO model files and images before running.

## Required YOLO Files
Place the following files inside the `yolo/` folder:
- yolo.cfg
- yolo.weights
- obj.names

These files must be downloaded by the user.

## Installation
```
pip install -r requirements.txt
```

## Usage
```
python object_detection.py --yolo yolo
```

Press Q to exit.

## Notes
- Images must be downloaded by the user and placed in the `images/` folder if using image input.
- This repository does not include model files due to size constraints.
