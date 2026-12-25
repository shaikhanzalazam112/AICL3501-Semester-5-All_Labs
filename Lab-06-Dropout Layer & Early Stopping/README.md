# Lab 06: Dropout Layer and Early Stopping

## Overview
This lab focuses on two important techniques used in Artificial Neural Networks (ANNs) to improve model generalization and prevent overfitting: **Dropout Regularization** and **Early Stopping**.

The implementation uses the MNIST handwritten digits dataset to understand how these techniques help improve neural network training.

## Objectives
- Understand the concept of overfitting in neural networks.
- Learn how Dropout reduces overfitting.
- Understand the working of Early Stopping.
- Apply Dropout and Early Stopping during model training.
- Improve model generalization and training efficiency.

## Dataset
**MNIST Handwritten Digits Dataset**

- Contains grayscale images of handwritten digits (0–9).
- Image dimensions: 28 × 28 pixels.
- Contains 10 output classes.

## Techniques Used

### 1. Dropout Layer
Dropout is a regularization technique that randomly disables a percentage of neurons during training.

- Dropout rate: 0.5
- Helps prevent overfitting.
- Improves the model's ability to generalize to unseen data.

### 2. Early Stopping
Early Stopping is a technique that stops model training when validation performance stops improving.

- Patience: 3 epochs.
- Monitors validation performance.
- Helps prevent unnecessary training and overfitting.

## Tools and Technologies
- Python
- Google Colab
- TensorFlow / Keras
- NumPy
- Matplotlib
- MNIST Dataset

## Implementation
The lab includes the following steps:

1. Import the required libraries.
2. Load the MNIST dataset.
3. Preprocess and normalize the images.
4. Build an Artificial Neural Network.
5. Add Dropout layers for regularization.
6. Configure the Early Stopping callback.
7. Train the model.
8. Evaluate the model and analyze training performance.

## Expected Learning Outcomes
After completing this lab, students understand how Dropout and Early Stopping can help control overfitting and improve neural network generalization.

## Conclusion
This lab demonstrates the importance of regularization and training control in Artificial Neural Networks. Dropout reduces dependency on individual neurons, while Early Stopping prevents unnecessary training when validation performance no longer improves.

---

**Course:** Artificial Neural Networks (AICL3501)  
**Semester:** 5  
**Lab:** 09
