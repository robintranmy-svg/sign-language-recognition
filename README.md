# Real-Time Sign Language Recognition Using LSTM

## Overview

This academic project develops a real-time sign
language recognition system using Computer Vision
and Deep Learning.

The system captures hand and body movements from
a webcam, extracts landmarks using MediaPipe
Holistic, and applies an LSTM neural network
to recognize sign language gestures.

## Key Features

- Real-time webcam data collection using OpenCV.
- Body, facial, and hand landmark extraction
  using MediaPipe Holistic.
- Sequential data preprocessing and labeling.
- Gesture classification using an LSTM model.
- Model evaluation using Accuracy and
  Confusion Matrix.
- Real-time gesture recognition and visualization.

## Supported Gestures

- Hello
- Thanks
- I Love You

## Technologies

- Python
- OpenCV
- MediaPipe Holistic
- NumPy
- TensorFlow and Keras
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## System Workflow

1. Webcam data collection
2. Landmark detection and extraction
3. Sequential data preprocessing
4. LSTM model development and training
5. Model evaluation
6. Real-time gesture recognition

## Dataset

The dataset is collected directly from a webcam.

The data collection configuration includes
30 sequences per gesture, with 30 frames
per sequence.

## Installation and Usage

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open sign_language_detection.ipynb and follow
the notebook steps to collect data, train the
model, and perform real-time recognition.

A local webcam is required for data collection
and real-time recognition.

The original training dataset and trained model
are not included in this repository.

## Project Contribution

- Webcam data collection.
- Landmark detection with MediaPipe Holistic.
- Keypoint extraction and preparation of
  sequential data for model training.

University of Economics – The University of Danang

Academic team project – December 2024
