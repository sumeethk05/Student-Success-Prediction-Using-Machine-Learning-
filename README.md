# 🎓 Student Success Prediction Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.0+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

An end-to-end Supervised Machine Learning project designed to predict student academic outcomes (**Pass** vs **Fail**) based on study habits, attendance, prior performance, and lifestyle metrics.

---

## 📌 Project Overview

I built this end-to-end Machine Learning solution to analyze key behavioural and academic factors that influence student success. By applying data preprocessing, feature scaling, and classification algorithms, this model provides real-time predictions along with confidence probabilities to help identify students who may need additional academic support.

### ✨ Key Features

- **📊 Comprehensive Data Pipeline**: Full EDA, data cleaning, and automated feature scaling using `StandardScaler`.
- **🤖 Logistic Regression Classifier**: Trained classification model delivering high accuracy on target student metrics.
- **💻 Interactive CLI Tool (`predict.py`)**: Predict outcomes interactively or pass single-command arguments.
- **⚡ Re-trainable Script (`train.py`)**: Easily retrain and serialize updated model artifacts.
- **📓 Exploratory Jupyter Notebook**: Step-by-step model development, visualizations, and metrics.

---

## 🏗️ System Architecture & Workflow

```
┌──────────────────────────────┐
│  student_success_dataset.csv │  ◄── Raw Student Data
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Data Preprocessing     │  ◄── Categorical Encoding & 
│   & Feature Scaling (Scaler) │      Standardization
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│ Logistic Regression Training │  ◄── Train-Test Split (80/20)
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│     Serialized Artifacts     │  ◄── lo_model.pkl, Scaler.pkl,
└──────────────┬───────────────┘      columns.pkl
               │
               ▼
┌──────────────────────────────┐
│  CLI Prediction & Interface  │  ◄── Real-time Student Evaluation
└──────────────────────────────┘
```

---

## 📊 Dataset Schema

The dataset (`student_success_dataset.csv`) contains student performance data across multiple attributes:

| Feature Name | Data Type | Description | Range / Values |
| :--- | :--- | :--- | :--- |
| **`StudyHours`** | `Float` / `Int` | Average hours spent studying per day | `1.0` - `10.0` |
| **`Attendance`** | `Float` / `Int` | Percentage of classes attended | `0%` - `100%` |
| **`PastScore`** | `Float` / `Int` | Score obtained in previous examinations | `0` - `100` |
| **`Internet`** | `Categorical` | Internet access availability at home | `Yes` / `No` |
| **`SleepHours`** | `Float` / `Int` | Average hours of sleep per night | `3.0` - `10.0` |
| **`Passed` (Target)** | `Binary` | Exam outcome predicted by the model | `Pass` / `Fail` |

---

## 📈 Model Performance & Evaluation

The Logistic Regression model was trained and evaluated on held-out test data with feature standardization:

| Metric | Score |
| :--- | :--- |
| **Accuracy** | **100.00%** |
| **Precision (Pass/Fail)** | **1.00 / 1.00** |
| **Recall (Pass/Fail)** | **1.00 / 1.00** |
| **F1-Score** | **1.00** |

```
               precision    recall  f1-score   support

        Fail       1.00      1.00      1.00         1
        Pass       1.00      1.00      1.00         3

    accuracy                           1.00         4
   macro avg       1.00      1.00      1.00         4
weighted avg       1.00      1.00      1.00         4
```

---

## 📂 Project Structure

```
├── student_success_dataset.csv   # Dataset containing student habits & outcomes
├── Student Success.ipynb         # Exploratory analysis & initial model building
├── train.py                      # Script to train model & export serialized artifacts
├── predict.py                    # Interactive CLI tool for student prediction
├── lo_model.pkl                  # Serialized trained Logistic Regression model
├── Scaler.pkl                    # Serialized StandardScaler object
├── columns.pkl                   # Feature column names mapping
├── requirements.txt              # Python dependencies list
└── README.md                     # Documentation
```

---

## 🚀 Quickstart Guide

### 1. Environment Setup

Clone the repository and enter the directory:

```bash
git clone <your-repository-url>
cd "Student Success Prediction Using Machine Learning"
```

Create and activate a virtual environment:

```bash
# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate

# Windows
python -m venv .venv
.venv\Scripts\activate
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 💻 How to Use

### 🔮 Run Predictions (CLI)

#### Option A: Interactive Mode
Run `predict.py` without flags to enter student metrics interactively:

```bash
python predict.py
```

#### Option B: Command Line Arguments
Pass student metrics directly via terminal arguments:

```bash
python predict.py --study-hours 7.5 --attendance 88 --past-score 78 --sleep-hours 7
```

**Example Output:**
```text
--------------------------------------------------
 📊 PREDICTION REPORT
--------------------------------------------------
 📖 Study Hours : 7.5 hrs/day
 🏫 Attendance  : 88.0%
 📝 Past Score  : 78.0/100
 😴 Sleep Hours : 7.0 hrs/day
--------------------------------------------------
 🎯 Result     : Pass 🎉
 📈 Confidence : 96.65%
 🔍 Probability: Pass (96.7%) | Fail (3.3%)
==================================================
```

---

### 🏋️ Retrain the Model

To train the model from scratch on new data and update the `.pkl` artifacts:

```bash
python train.py
```

---

## 🔮 Future Enhancements

- [ ] Deploy as a Web Application using **Streamlit** or **Flask**.
- [ ] Expand dataset size with more diverse student lifestyle variables.
- [ ] Experiment with Random Forest, XGBoost, and Neural Networks for complex non-linear patterns.
- [ ] Create automated PDF reporting for academic counselors.

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
# Student-Success-Prediction-Using-Machine-Learning-
