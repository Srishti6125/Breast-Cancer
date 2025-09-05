# 🩺 Breast Cancer Prediction Using Artificial Neural Networks (ANN)

---

## 📌 Problem Statement
Breast cancer is one of the leading causes of death among women worldwide.  
Early and accurate diagnosis can significantly impact patient outcomes and treatment planning.  
The goal of this project is to build an **Artificial Neural Network (ANN)** that predicts whether a tumor is **benign or malignant** using biopsy-derived features.  

---

## 📂 Dataset
- Source: **Breast Cancer Wisconsin Diagnostic Dataset** (via Scikit-learn)  
- Instances: 569  
- Features: 30 numeric tumor descriptors  
- Target:  
  - 0 → Malignant  
  - 1 → Benign  

---

## 🧾 Summary
- Model: **Deep Neural Network (DNN)** with dropout & early stopping  
- Libraries: `TensorFlow/Keras, SHAP, scikit-learn, Plotly, Pandas, NumPy, Matplotlib, Seaborn`  
- Achieved **95%+ accuracy** with strong recall & F1-score  

---

## 🔍 Exploratory Data Analysis (EDA)
- Distribution of classes (benign vs malignant)  
- Boxplots for outlier detection  
- Scatter plots for feature relationships  
- Correlation heatmap (with rounded values & color mapping)  

---

## ⚙️ Data Preprocessing
- Checked for **nulls and duplicates**  
- Applied **StandardScaler** for normalization  
- Outlier visualization with boxplots  

---

## 🧠 Modeling
- **Architecture**  
  - Input: 30 features  
  - 3 Hidden layers (ReLU activation)  
  - Dropout for regularization  
  - Output: Sigmoid (binary classification)  

- **Training**  
  - Optimizer: Adam  
  - Loss: Binary Crossentropy  
  - Callback: EarlyStopping  

---

## 📊 Model Performance
- **Test Accuracy**: 95.6%  
- **Precision**: 95.8%  
- **Recall**: 97.1%  
- **F1 Score**: 96.5%  
- **ROC AUC Score**: 95.1%  

**Confusion Matrix Example:**  
- True Benign: 40  
- False Positive: 3  
- False Negative: 2  
- True Malignant: 69  

✅ Model generalizes well and avoids overfitting.

---

## 🔎 Model Explainability (SHAP)
- Used **SHAP (SHapley Additive exPlanations)** to interpret ANN predictions  
- Identified top features:  
  - Mean Concave Points
  - Mean Area 
  - Mean Radiys 
  - Worst Texture  

SHAP visualizations (bar plots & beeswarm) explain feature contributions, making the model more transparent for healthcare use.

---

## ✅ Conclusion
The ANN model effectively predicts breast cancer with **high accuracy and explainability**.  
Combining **deep learning with SHAP interpretability** ensures transparency, making it suitable for healthcare decision support.  

---
