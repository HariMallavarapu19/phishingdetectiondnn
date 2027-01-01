# Phishing URL Detection (Autoencoder + DNN)

An end-to-end machine learning web application that detects phishing URLs using a Deep Neural Network (DNN) paired with Autoencoder-based feature representation. Built as a final-year B.Tech Computer Science (IoT) capstone project at R.V.R & J.C College of Engineering, where I served as **Project Leader**.

## Overview
- **Dataset:** Trained and evaluated across 10,000+ URL samples.
- **Pipeline:** Extracts URL features, aligns them against saved `feature_names.pkl`, scales inputs via `scaler.pkl`, and runs binary classification through `phishing_model.h5`.
- **Serving:** Lightweight Python web interface (`app.py`).

## Repository Structure
```text
phishingdetectiondnn/
├── .python-version      # Pinned Python runtime for reproducible deployment
├── app.py               # Web server, preprocessing, and inference logic
├── feature_names.pkl    # Ordered list of expected input features
├── phishing_model.h5    # Trained Keras/TensorFlow model weights & architecture
├── requirements.txt     # Python dependencies
└── scaler.pkl           # Fitted feature scaler used during training
