# Aywon
AYWON Solution

Experimental Hand-Motion Analysis & Handwriting Recognition

An experimental computer-vision project by Aayush Rangotha.

AYWON Solution explores whether hand movements captured through a camera can be used to identify handwritten letters through computer vision and user-trained pattern recognition.

Overview

AYWON is an interactive browser-based experiment that uses hand tracking and motion data to explore the relationship between physical gestures and letter recognition.

Rather than relying on a pre-trained handwriting recognition model, the project allows users to collect their own motion examples and uses those examples to make predictions.

Key Features

- Real-time Hand Tracking: Uses MediaPipe hand landmark detection.
- Pen-Dot Tracking: Experimental tracking of a coloured point.
- Custom Training: Collect examples for individual letters from A to Z.
- Letter Prediction: Compares motion patterns against stored training examples.
- Word Mode: Experiments with combining predicted letters into words.
- Local Data Storage: Saves collected examples in browser storage.
- Import & Export: Allows users to manage training datasets.
- Interactive Interface: Includes animated branding, camera controls and prediction feedback.

How It Works

1. The browser accesses the camera with user permission.
2. MediaPipe detects hand landmarks.
3. The application tracks movement and records motion coordinates.
4. Recorded paths are resampled and normalized.
5. A distance-based matching algorithm compares the input against stored examples.
6. The closest matching letter is presented when the prediction meets the confidence thresholds.

Technology Stack

- HTML5
- CSS3
- JavaScript (ES Modules)
- MediaPipe Tasks Vision
- HTML Canvas API
- Browser Local Storage
- Web Camera API

Engineering Concepts

AYWON explores several practical engineering concepts:

- Computer vision
- Human-computer interaction
- Motion tracking
- Coordinate normalization
- Pattern recognition
- Distance-based classification
- Dataset collection and evaluation

Current Limitations

- Predictions depend on the quality and quantity of user-collected examples.
- The system requires training examples for multiple letters.
- Similar movement patterns can produce incorrect predictions.
- It is an experimental prototype, not a reliable general-purpose handwriting recognition system.
- Camera performance and lighting can affect tracking quality.

Future Development

- Improve classification accuracy.
- Explore machine-learning-based recognition.
- Develop a larger and more diverse training dataset.
- Add model evaluation and accuracy measurements.
- Improve tracking under different lighting conditions.

Project Information

Project: AYWON Solution
Creator: Aayush Rangotha
Category: Experimental Computer Vision
Status: Prototype

---

Built to explore an idea: Can physical hand movements become a language that computers can learn to interpret?
