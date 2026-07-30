# cnn-smart-tiles-classification
CNN-based image classification system for terracotta tile recognition using custom image datasets.

# CNN-Based Interactive Smart Tiles System

## Overview
This project focuses on the classification of terracotta tile images using a Convolutional Neural Network (CNN). A custom image dataset was collected and preprocessed to train a deep learning model capable of identifying different tile categories.

The project demonstrates the complete machine learning workflow, including data collection, preprocessing, model training, and performance evaluation.

---

## Features

- Custom image dataset creation
- Image preprocessing and normalization
- CNN-based image classification
- Model training and validation using TensorFlow/Keras
- Performance evaluation and visualization

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib
- Google Colab

---

## Project Workflow

1. Capture tile images using a DSLR camera.
2. Organize and label images into different classes.
3. Perform preprocessing:
   - Resizing
   - Grayscale conversion
   - Normalization
4. Build and train a Convolutional Neural Network.
5. Evaluate model performance on validation data.
6. Visualize training and validation metrics.

---

## CNN Architecture

The model uses:

- Convolutional Layers
- Max Pooling Layers
- Flatten Layer
- Fully Connected Dense Layers
- Softmax Output Layer

The network performs multi-class classification on terracotta tile images.

---

## Results

The model successfully learned to classify multiple tile categories from a custom image dataset.

Future improvements include:

- Data augmentation
- Transfer learning using MobileNet or ResNet
- Hyperparameter tuning
- Larger dataset collection
- Real-time deployment

---

## Dataset

The dataset used in this project is not included in this repository due to size limitations.

The images were collected manually and labeled for training and evaluation purposes.
