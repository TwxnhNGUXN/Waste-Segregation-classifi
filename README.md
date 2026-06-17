# Waste Segregation Using Deep Learning

## Overview

Waste Segregation is a deep learning-based image classification project designed to automatically identify and classify different types of waste. The system aims to support efficient waste management by helping users correctly separate waste materials through image recognition technology.

This project explores and compares multiple Convolutional Neural Network (CNN) architectures, including VGG16, ResNet50, and MobileNet, to determine the most effective model for waste classification.

---

## Features

- Image-based waste classification
- Data preprocessing and cleaning pipeline
- Training using transfer learning techniques
- Performance evaluation using accuracy metrics and confusion matrices
- Comparison of multiple deep learning architectures:
  - VGG16
  - ResNet50
  - MobileNet
- Simple application interface for prediction

---

## Project Structure

```text
Waste-Segregation/
│
├── app.py                         # Application entry point
├── README.md
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_vgg16_training.ipynb
│   ├── 03_resnet50_training.ipynb
│   ├── 04_mobilenet_training.ipynb
│   └── 05_model_evaluation.ipynb
│
├── models/
│   └── mobilenet_classifier.h5
│
└── dataset/
```

---

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Model Training

The project applies transfer learning with pre-trained CNN architectures:

- VGG16
- ResNet50
- MobileNet

Each model was trained and evaluated on the waste image dataset. Performance was analyzed using classification accuracy and confusion matrices.

---

## Results

The trained models achieved promising classification performance for waste recognition tasks. Model comparison was conducted to identify the most suitable architecture in terms of accuracy, efficiency, and deployment capability.

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/HoangSHARK/Waste-Segregation.git
cd Waste-Segregation
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
python app.py
```

---
## Future Improvements

- Increase dataset size
- Support more waste categories
- Deploy as a web application
- Optimize models for mobile and edge devices
- Integrate real-time waste detection

---

## Author

Developed as a Deep Learning project for waste classification and sustainable waste management applications.
