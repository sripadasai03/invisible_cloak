# Invisibility Cloak

A Harry Potter-inspired Invisibility Cloak that creates a real-time invisibility effect using Python, OpenCV and Computer Vision. The project detects a red cloth and replaces it with a previously captured background, making the covered area appear invisible.

## Features

- Real-time invisibility effect
- Automatic background capturing
- HSV-based colour detection
- Image masking and background replacement
- Smooth edges using Gaussian blur
- Live webcam processing
- Completely offline and reusable

## Technologies Used

- Python
- OpenCV
- NumPy
- Computer Vision
- Digital Image Processing

## How It Works

1. Captures the background without the user.
2. Reads live video frames from the webcam.
3. Converts the frames from BGR to HSV colour space.
4. Detects the red cloth using colour segmentation.
5. Creates a mask and removes unwanted noise.
6. Replaces the detected region with the captured background.
7. Displays the real-time invisibility effect.

## Requirements

- Python 3.x
- Laptop or external webcam
- Red cloth
- OpenCV and NumPy

## Installation and Execution

### 1. Install dependencies

```bash
pip install opencv-python numpy
```

### 2. Run the program

```bash
python main.py
```

### 3. Create the invisibility effect

- Move away from the camera while the background is being captured.
- Return once the background capture is completed.
- Hold a red cloth in front of the camera.
- Watch the covered area become invisible.
- Press `Q` to exit the program.

## 📂 Project Structure

```text
Invisibility-Cloak/
├── main.py
└── README.md
```

## 🧠 Concepts Implemented

- HSV Colour Space
- Colour Segmentation
- Binary Masking
- Morphological Operations
- Gaussian Blur
- Alpha Blending
- Real-Time Image Processing

---

**Turning magic into reality through Computer Vision! 🪄**
