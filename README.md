**Skin Cancer Classification using EfficientNet-B4 and Ensemble Learning**

**Overview**

This project presents EffiEnsemble, a hybrid skin cancer classification framework that combines EfficientNet-B4 deep feature extraction with optimized ensemble learning for accurate multi-class skin lesion classification.

The framework extracts 1792-dimensional deep features from dermoscopic images and classifies them using multiple machine learning models. The best-performing models are combined using an optimized soft voting ensemble to improve prediction accuracy and robustness.

**Features**
Dermoscopic image preprocessing
Hair artifact removal and image enhancement
Data augmentation and class balancing
EfficientNet-B4 feature extraction
Multiple machine learning classifiers
Optimized soft voting ensemble (EffiEnsemble)
Grad-CAM visualization
Streamlit deployment

**Dataset**
ISIC Skin Cancer Dataset
9 skin lesion classes
Augmented and balanced dataset for training

**Methodology**
Image Preprocessing
Data Augmentation
EfficientNet-B4 Feature Extraction
Feature Vector Generation (1792 Features)
Machine Learning Classification
Optimized Ensemble Learning
Skin Cancer Prediction

**Models Used**
Logistic Regression
Random Forest
Extra Trees
XGBoost
LightGBM
CatBoost
KNN
SVM
MLP

**Proposed Model**

**EffiEnsemble combines:**

MLP
XGBoost
Random Forest
Extra Trees
using SLSQP-optimized soft voting.

**Technologies**
Python
TensorFlow / Keras
Scikit-Learn
XGBoost
LightGBM
CatBoost
OpenCV
Streamlit

**Results**
Accuracy: 93.86%
Precision: 94.13%
Recall: 93.86%
F1-Score: 93.83%
Mean AUC: 99.16%

**Applications**
Computer-Aided Diagnosis
Skin Cancer Screening
Teledermatology
Clinical Decision Support Systems

**Author**
K. Akhila
B.Tech Bioinformatics, VFSTR
