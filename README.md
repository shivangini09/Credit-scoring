# 🧠 Credit Scoring using Variational Quantum Classifier (VQC)

This project explores the application of **Quantum Machine Learning (QML)** to the **credit scoring** problem — predicting whether a customer is likely to default on a loan.  
We implement and compare a **Variational Quantum Classifier (VQC)** with classical machine learning baselines such as **Logistic Regression** and **Support Vector Machine (SVM)**.

---

## 📘 Overview

Credit scoring is a crucial task in financial risk assessment. Traditional models rely on classical computation, which may struggle with scalability or complex data patterns.  
This project investigates whether **quantum-enhanced models** like the **VQC** can provide improved or competitive performance compared to classical models, particularly in non-linear and high-dimensional feature spaces.

---

## ⚙️ Methodology

### 1. Dataset
- Standard **credit scoring dataset** (e.g., UCI Credit Card Default dataset).
- Features include demographics, credit limits, bill amounts, and payment behavior.
- Target variable: `default` (1 = default, 0 = non-default).

### 2. Data Preprocessing
- Handling missing values and normalization.
- Dimensionality reduction (PCA) to fit quantum circuit input size.
- Encoding features using **Amplitude Encoding** or **Angle Encoding** for the VQC.

### 3. Models Implemented
| Model | Description |
|:------|:-------------|
| **Logistic Regression** | Classical linear baseline. |
| **Support Vector Machine (SVM)** | Classical non-linear model using RBF kernel. |
| **Variational Quantum Classifier (VQC)** | Quantum classifier built using a parameterized circuit and hybrid optimization. |

---

## 🔬 Quantum Model (VQC) Design

- **Feature Map:** Encodes classical data into quantum states via rotation gates.  
- **Ansatz:** Parameterized entangling circuit layers.  
- **Optimizer:** Classical gradient-based optimizer (e.g., COBYLA, SPSA).  
- **Framework:** Implemented using **Qiskit Machine Learning**.

---

## 📊 Evaluation Metrics

- Accuracy  
- Precision, Recall, F1-Score  
- ROC-AUC Curve  
- Training Time Comparison  

---

## 🧩 Results Summary

| Model | Accuracy | F1-Score | Notes |
|:------|:----------|:----------|:------|
| Logistic Regression | ~85% | 0.83 | Fast and interpretable baseline |
| SVM | ~87% | 0.85 | Non-linear kernel improves performance |
| **VQC (Quantum)** | ~84% | 0.82 | Competitive with classical methods |

> *(Actual values depend on the dataset, encoding scheme, and number of qubits.)*

---

## 🚀 Key Insights

- The **VQC** performs comparably to classical models on small-scale datasets.  
- Quantum circuits capture **non-linear dependencies** effectively with fewer parameters.  
- Current limitations arise from **hardware noise** and **limited qubit scalability**, but the approach shows promise for future financial applications.

---

## 🧱 Tech Stack

- Python 3.10+  
- Qiskit Machine Learning  
- Scikit-learn  
- NumPy, Pandas, Matplotlib  
- Jupyter Notebook  

---

## 💡 Future Work

- Experimenting with **Quantum Kernel Estimation**.  
- Running tests on **real IBM Quantum hardware**.  
- Exploring **Quantum Neural Networks (QNNs)** for financial datasets.  
- Studying **hybrid ensemble methods** combining VQC and classical learners.

---

## 📂 Project Structure

