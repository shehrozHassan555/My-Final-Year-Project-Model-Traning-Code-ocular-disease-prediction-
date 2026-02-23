
#  Ocular Disease Classification using EfficientNet-B0 with Explainable AI (XAI)

# Project Overview

This Final Year Project presents a Deep Learning-based system for automated classification of ocular diseases using retinal fundus images.

The model is trained on the **ODIR-5K dataset** and achieves an impressive **97% accuracy** using Transfer Learning with EfficientNet-B0.

To enhance trust and interpretability in medical AI systems, Explainable AI (XAI) techniques are integrated to visually highlight the important regions influencing predictions.

# Problem Statement

Ocular diseases such as Cataract, Glaucoma, and Diabetic Retinopathy can lead to permanent vision loss if not diagnosed early.

Manual diagnosis:

* Requires expert ophthalmologists
* Is time-consuming
* May not be accessible in rural areas

This project aims to develop an AI-powered system that:

* Automatically classifies retinal images
* Provides high prediction accuracy
* Offers visual explanations for transparency
* Can be deployed as a web-based diagnostic assistant

# Dataset Information

**Dataset:** ODIR-5K (Ocular Disease Intelligent Recognition)
**Source:** Kaggle
**Total Patients:** 5,000
**Images:** Both left and right retinal images
**Total Classes:** 8 disease categories

The dataset contains diverse retinal conditions, making it suitable for multi-class classification.

# Model Architecture

### Base Model: EfficientNet-B0

* Pretrained on ImageNet
* Transfer Learning applied
* Input Image Size: As required by EfficientNet-B0
* Fine-tuned final layers for 8-class classification

### Training Configuration

* Optimizer: Adam
* Learning Rate: Tuned for optimal convergence
* Loss Function: Categorical Crossentropy
* Technique: Transfer Learning
* Regularization: Early Stopping to prevent overfitting

## Model Performance

* Accuracy: **97%**
* Multi-class classification (8 classes)
* Stable convergence using transfer learning
* Reduced overfitting using Early Stopping

## Explainable AI (XAI)

To increase transparency and trust in predictions, LIME AND SHAPE is implemented.

LIME AND SHAPE:

* Generates heatmaps
* Highlights important retinal regions
* Explains model decision-making process
* Makes system suitable for medical support use

## Web Application Features

* Upload retinal fundus image
* Predict disease category
* Display confidence score
* Show XAI heatmap visualization
* Clean and user-friendly interface (Flask-based)

##  Technologies Used
* Python
* TensorFlow
* Keras
* EfficientNet-B0
* Flask
* OpenCV
* NumPy
* Matplotlib
* HTML / CSS
* Git & GitHub
##  Author
**Shehroz Hassan**
BS Computer Science – Final Year Project
Lahore Garrison University
GitHub: [https://github.com/shehrozHassan555]
⭐ If you find this project useful, please give it a star on GitHub!

