# Face Recognition Pipeline (MediaPipe + LBPH)

A classical face-recognition pipeline using MediaPipe Face Mesh for face detection and OpenCV LBPH for face recognition.  
This project fits the "AI Without ML" requirement.

---

## Features
- Face detection using MediaPipe
- Face recognition using LBPH (OpenCV)
- Simple capture → train → predict workflow
- Works offline (no deep learning)
- Supports multiple users

---

## Project Structure
project/
│── capture.py
│── train.py
│── predict.py
│
├── dataset/
│   └── <user_name>/        # Captured face images
│
└── models/
    ├── lbph_model.xml      # Trained LBPH model
    └── label_map.json      # Name-to-ID mapping

---

## Installation

Install required dependencies:

pip install opencv-python mediapipe
pip install opencv-contrib-python

yaml
Copy code

---

## 1. Capture Face Images

Run:

python capture.py

yaml
Copy code

You will be asked:

Enter your name:

css
Copy code

A folder will be created inside:

dataset/<your_name>/

yaml
Copy code

Press `Q` to stop capturing.

---

## 2. Train the LBPH Model

Run:

python train.py

yaml
Copy code

This will generate:

models/lbph_model.xml
models/label_map.json

yaml
Copy code

---

## 3. Run Face Recognition

Run:

python predict.py

yaml
Copy code

The camera window will display:

- A green box around the detected face  
- The predicted name  
- LBPH confidence score  

Press `Q` to quit.

---

## Notes

- More captured images give better accuracy.
- Ensure proper lighting during capture.
- You can add unlimited users by repeating:
  Capture → Train → Predict

---

## Done

You now have a complete classical face-recognition pipeline using MediaPipe + LBPH.