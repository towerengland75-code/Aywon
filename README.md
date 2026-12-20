#AYWON Solution
![AYWON Solution Preview](aywon-preview.png)

Experimental Hand-Motion Analysis & Handwriting Recognition

An experimental computer-vision project by Aayush Rangotha.

<p align="center">
  <a href="https://towerengland75-code.github.io/Aywon/">
    <strong>🚀 OPEN LIVE DEMO</strong>
  </a>
</p>AYWON explores whether hand movements captured through a camera can be used to identify handwritten letters through computer vision and user-trained pattern recognition.

Live Project

"Launch AYWON Solution" (https://towerengland75-code.github.io/Aywon/)

Key Features

- Real-time hand tracking using MediaPipe.
- Experimental coloured pen-dot tracking.
- Custom training for letters A–Z.
- Motion-pattern-based letter prediction.
- Experimental word composition.
- Local browser storage for training examples.
- Import and export of training datasets.
- Interactive camera interface.

How It Works

1. The browser accesses the camera with user permission.
2. MediaPipe detects hand landmarks.
3. The application records movement coordinates.
4. Motion paths are resampled and normalized.
5. A distance-based algorithm compares input against saved examples.
6. A predicted letter is displayed when confidence thresholds are met.

Technology Stack

- HTML5
- CSS3
- JavaScript ES Modules
- MediaPipe Tasks Vision
- Canvas API
- Browser Local Storage
- Web Camera API

Engineering Concepts

- Computer vision
- Motion tracking
- Coordinate normalization
- Pattern recognition
- Distance-based classification
- Human-computer interaction
- Dataset collection

Current Limitations

- Predictions depend on user-collected training examples.
- Multiple letters must be trained before meaningful classification.
- Similar movement patterns can cause incorrect predictions.
- Camera conditions can affect tracking.
- This is an experimental prototype, not a general-purpose handwriting recognition system.

Future Development

- Improve classification accuracy.
- Explore machine-learning-based recognition.
- Build larger training datasets.
- Introduce accuracy evaluation and testing.
- Improve tracking under different lighting conditions.

Project Information

Detail| Information
Project| AYWON Solution
Creator| Aayush Rangotha
Category| Experimental Computer Vision
Status| Prototype
Deployment| GitHub Pages

---

Can physical hand movements become a language that computers can learn to interpret?

Built by Aayush Rangotha.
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




System Architecture

       CAMERA INPUT
            |
            v
     MEDIAPIPE TRACKING
            |
            v
     MOTION COORDINATES
            |
            v
      DATA PROCESSING
   (Resampling & Normalization)
            |
            v
     FEATURE COMPARISON
            |
            v
     LETTER PREDICTION
            |
            v
      USER FEEDBACK

  TRAINING EXAMPLES
          |
          v
    LOCAL STORAGE
          |
          +----> FEATURE COMPARISON

AYWON follows a modular processing pipeline that converts tracked hand movements into normalized motion patterns and compares them with user-collected training examples.
