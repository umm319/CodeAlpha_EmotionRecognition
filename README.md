# CodeAlpha Emotion Recognition from Speech

## Project Overview

This project focuses on recognizing human emotions from speech audio using machine learning.

The project uses the RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song) audio dataset. Audio features are extracted using MFCC (Mel-Frequency Cepstral Coefficients), and a Random Forest classifier is used to predict the emotion expressed in speech.

## Emotions

The dataset contains the following emotion classes:

- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprised

## Dataset

Dataset: RAVDESS Emotional Speech Audio

Source:
https://www.kaggle.com/datasets/uwrfkaggler/ravdess-emotional-speech-audio

The dataset contains 1,440 audio files from 24 professional actors.

The audio dataset is not stored directly in this repository because of its size.

License: CC BY-NC-SA 4.0

## Methodology

1. Load the RAVDESS speech audio dataset.
2. Validate the audio files.
3. Extract MFCC features from the speech signals.
4. Encode emotion labels.
5. Split the data into training and testing sets.
6. Train a Random Forest classification model.
7. Evaluate the model using accuracy and weighted F1-score.
8. Analyze the model using a confusion matrix and feature importance.

## Model

**Algorithm:** Random Forest Classifier

**Feature Extraction:** MFCC

## Results

| Metric | Score |
|---|---:|
| Accuracy | 93.75% |
| Weighted F1-Score | 93.70% |

## Project Structure

```text
CodeAlpha_EmotionRecognition/
│
├── data/
│   └── README.md
│
├── images/
│   ├── confusion_matrix.png
│   └── feature_importance.png
│
├── models/
│   ├── emotion_recognition_model.pkl
│   └── label_encoder.pkl
│
├── notebooks/
│   └── Emotion_Recognition_from_Speech.ipynb
│
├── requirements.txt
└── README.md
