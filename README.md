# Speech-Emotion-Recognition
“AI-Based Real-Time Speech Emotion Recognition System using Wav2Vec 2.0”  This project detects human emotions from voice recordings using Artificial Intelligence and Deep Learning.
# AI Speech Emotion Recognition using Wav2Vec 2.0

## Project Overview

This project is a Real-Time Speech Emotion Recognition System built using Wav2Vec 2.0 and Deep Learning.

The system detects human emotions from speech audio using transformer-based speech embeddings and a neural network classifier.

Supported emotions include:

- Happy
- Sad
- Angry
- Fearful
- Neutral
- Calm
- Disgust
- Surprised

The project also supports real-time microphone-based emotion prediction in Google Colab.

---

# Features

- Real-time microphone emotion detection
- Wav2Vec 2.0 transformer embeddings
- Deep learning emotion classifier
- RAVDESS emotional speech dataset
- GPU-supported training
- Google Colab compatible
- State-of-the-art speech processing pipeline

---

# Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Wav2Vec 2.0
- Librosa
- Google Colab
- Scikit-learn

---

# Dataset

Dataset used:

RAVDESS Emotional Speech Dataset

Download Link:
https://zenodo.org/record/1188976

---

# Project Architecture

Speech Audio
↓
Wav2Vec 2.0
↓
Speech Embeddings
↓
Emotion Classifier
↓
Emotion Prediction

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/speech-emotion-recognition-wav2vec2.git
```

## Navigate to Project

```bash
cd speech-emotion-recognition-wav2vec2
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Dependencies

Required libraries:

- torch
- transformers
- librosa
- scikit-learn
- datasets
- torchaudio
- accelerate

---

# Run the Project

## Open Google Colab

Upload the notebook or run locally.

## Train Model

Run all notebook cells sequentially.

## Real-Time Prediction

Allow microphone access in browser and speak into the microphone.

---

# Solution Approach

The project uses Facebook's Wav2Vec 2.0 pretrained transformer model to extract contextual speech embeddings directly from raw audio.

Instead of using traditional handcrafted features like MFCC, Wav2Vec learns deep audio representations automatically.

These embeddings are passed into a neural network classifier for emotion prediction.

The system supports real-time microphone recording and inference.

---

# Future Improvements

- BiLSTM + Attention
- Whisper integration
- Streamlit Web App
- FastAPI deployment
- Docker deployment
- Therapeutic conversational AI

---

# Author
Akshay L
