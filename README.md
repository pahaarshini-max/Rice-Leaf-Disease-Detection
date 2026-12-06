# 🌾 Rice Leaf Disease Detection

## 📌 Project Overview
Rice Leaf Disease Detection is a deep learning project that identifies diseases in rice leaves using image classification techniques. The project aims to support early disease identification and improve crop health monitoring.

## 🎯 Objectives
- Detect rice leaf diseases automatically using deep learning.
- Preprocess and augment rice leaf images.
- Train and compare multiple deep learning models.
- Identify a suitable model for rice leaf disease classification.

## 📂 Dataset
The dataset contains **119 rice leaf images** belonging to three disease categories:

- Bacterial Leaf Blight – 40 images
- Brown Spot – 40 images
- Leaf Smut – 39 images

## 🛠️ Technologies Used
- Python
- TensorFlow and Keras
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- OpenCV

## ⚙️ Project Workflow
1. Dataset collection and extraction.
2. Exploratory Data Analysis (EDA).
3. Image preprocessing and resizing to 224 × 224 pixels.
4. Image normalization.
5. Training and testing data splitting (80:20).
6. Data augmentation using flipping, rotation, zoom and translation.
7. Deep learning model development.
8. Model evaluation and comparison.
9. Saving the trained model.
10. Predicting diseases from new rice leaf images.

## 🧠 Models Implemented
- **Custom CNN:** A convolutional neural network developed from scratch.
- **VGG16:** A pretrained deep learning model using transfer learning.
- **MobileNetV2:** A lightweight pretrained model using transfer learning.

## 📊 Model Evaluation
The models are evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## 🏆 Results
VGG16 and MobileNetV2 achieved better performance than the custom CNN in the observed evaluation. MobileNetV2 showed promising results and was saved for further prediction testing.

## 📁 Project Structure
```text
Rice-Leaf-Disease-Detection/
│
├── Rice_Leaf_Dataset/
│   ├── Bacterial Leaf Blight/
│   ├── Brown spot/
│   └── Leaf smut/
│
├── Final_Model/
│   ├── Rice_Leaf_Disease_MobileNetV2.keras
│   └── class_mapping.json
│
├── PRCP-1001_Rice_Leaf_Disease_Detection.ipynb
└── README.md
```

## 🚀 Future Scope
- Increase the dataset size.
- Improve model accuracy through hyperparameter tuning.
- Test the model with images collected from real agricultural environments.
- Develop a user-friendly application for farmers.
- Explore real-time rice leaf disease detection.

## 📝 Conclusion
This project demonstrates the application of deep learning and transfer learning for automated rice leaf disease classification. The comparison of CNN, VGG16 and MobileNetV2 highlights the potential of pretrained models for image-based disease detection. Further validation using larger and more diverse datasets is required before real-world deployment.

---
**Project:** PRCP-1001 – Rice Leaf Disease Detection  
**Domain:** Biotechnology | Deep Learning | Image Classification
