# Plant Disease Detection Using CNN

## Overview

Plant Disease Detection is a Deep Learning project that automatically identifies plant diseases from leaf images using Convolutional Neural Networks (CNN). The project utilizes **MobileNetV2** through Transfer Learning to classify healthy and diseased plant leaves with high accuracy.

Early detection of plant diseases helps farmers and agricultural organizations reduce crop loss, improve productivity, and make timely treatment decisions.

---

## Problem Statement

Plant diseases can significantly reduce agricultural production if they are not detected early. Manual inspection is time-consuming and requires expert knowledge.

This project develops an image classification model that predicts the disease category of a plant leaf using deep learning techniques.

---

## Objectives

- Load and preprocess plant leaf images.
- Perform image augmentation.
- Train a CNN model using MobileNetV2 Transfer Learning.
- Evaluate model performance.
- Predict plant diseases from unseen leaf images.
- Visualize training and validation accuracy.

---

## Dataset

This project uses the **PlantVillage** dataset, which contains thousands of labeled images of healthy and diseased plant leaves.

**Dataset Source:** Kaggle

**Kaggle Link:**

https://www.kaggle.com/datasets/emmarex/plantdisease

The dataset includes multiple plant species and disease categories such as:

- Apple
- Tomato
- Potato
- Corn (Maize)
- Pepper
- Grape
- Peach
- Cherry
- Healthy Leaves
- Multiple Plant Disease Classes

> Download the dataset from Kaggle and extract it before running the notebook.

---

## Technologies Used

- Python
- TensorFlow
- Keras
- MobileNetV2
- NumPy
- Matplotlib
- OpenCV
- Jupyter Notebook / Google Colab

---

## Deep Learning Model

- Convolutional Neural Network (CNN)
- MobileNetV2 (Transfer Learning)

---

## Project Workflow

1. Install required libraries.
2. Import dataset.
3. Extract PlantVillage dataset.
4. Perform image preprocessing and normalization.
5. Apply image augmentation.
6. Load training and validation data.
7. Build the MobileNetV2 model.
8. Train the CNN model.
9. Evaluate model performance.
10. Predict diseases for new plant leaf images.

---

## Project Structure

```
Plant-Disease-Detection-Using-CNN/
│
├── README.md
├── Plant_Disease_Detection_using_CNN.ipynb

---

## Results

The trained CNN model successfully classifies plant leaf images into their respective disease categories. Transfer Learning using MobileNetV2 improves prediction accuracy while reducing training time compared to building a CNN from scratch.

---
Author
Vatti Mary Nishita

B.Tech in Computer Science and Engineering

Interested in Data Analytics, Machine Learning, Deep Learning, and Artificial Intelligence.
