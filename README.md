# 🧠 Brain Tumor Detection using CNN

This project is a deep learning-based image classification system that detects the presence of brain tumors from MRI images using a Convolutional Neural Network (CNN).

---

## 📌 Project Overview

The model classifies MRI images into two categories:
- **Negative** (No Tumor)
- **Positive** (Tumor Present)

It uses TensorFlow/Keras to build and train a CNN model with data augmentation for better generalization.

---

## 📂 Dataset

- Source: KaggleHub  
- Dataset: brain-tumor-dataset  
- Total Images: 5266  
  - Training: 4213  
  - Validation: 1053  

Directory structure:
Brain_Tumor_Dataset/
│
├── Negative/
└── Positive/


---

## ⚙️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Seaborn
- KaggleHub

---

## 🚀 Features

- Image preprocessing & normalization
- Data augmentation (flip, rotation, zoom)
- CNN-based classification
- Early stopping to avoid overfitting
- Accuracy and loss visualization
- Confusion matrix and classification report

---

## 🏗️ Model Architecture

- Conv2D (32 filters) + MaxPooling
- Conv2D (64 filters) + MaxPooling
- Conv2D (128 filters) + MaxPooling
- Flatten layer
- Dense (128 units) + Dropout (0.5)
- Output layer (Sigmoid)

---

## 📊 Training Details

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Epochs: 15 (with Early Stopping)
- Batch Size: 32
- Image Size: 128x128

---

## 📈 Results

- Validation Accuracy: ~94%

### Classification Report

- Class 0 (Negative)
  - Precision: 0.86
  - Recall: 1.00

- Class 1 (Positive)
  - Precision: 1.00
  - Recall: 0.91

- Overall Accuracy: 94%

---

## 📉 Visualizations

- Accuracy vs Epochs
- Loss vs Epochs
- Confusion Matrix

---

🔮 Future Improvements
Use Transfer Learning (ResNet, VGG16)
Hyperparameter tuning
Build a web app using Streamlit or Flask
Add real-time prediction UI

---

🤝 Contributing

Feel free to fork this repository and submit pull requests.

---

👩‍💻 Author

Ity Gaur
Aspiring Developer | AI Enthusiast
