# Diabetes Prediction System (Machine Learning Project)

## Project Overview
This project predicts whether a person has diabetes or not using machine learning.
The model is trained on medical data and evaluated using multiple performance metrics.
This project was upgraded from a basic implementation to an advanced level by adding
model comparison, evaluation techniques, and model persistence.

---

## Objective
- Predict diabetes based on health parameters
- Compare multiple machine learning models
- Evaluate model performance
- Save and reuse the trained model

---

## Dataset
- File: diabetes.csv
- Each row represents one patient
- Input features include:
  - Pregnancies
  - Glucose
  - Blood Pressure
  - Skin Thickness
  - Insulin
  - BMI
  - Diabetes Pedigree Function
  - Age
- Target:
  - 0 → Non-Diabetic
  - 1 → Diabetic

---

## Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook

---

## Machine Learning Models
- Logistic Regression (baseline model)
- Random Forest Classifier (improved model)

The Random Forest model showed better performance compared to Logistic Regression.

---

## Model Evaluation
The models were evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-Score)

These metrics helped in understanding both correct and incorrect predictions.

---

## Feature Analysis
Feature importance was analyzed using Random Forest to identify
which health parameters influence diabetes prediction the most.

---

## Model Saving
The trained model was saved using Python Pickle:
- File name: diabetes_model.pkl
- This allows reuse of the model without retraining.

---

## Project Structure

---

## How to Run the Project
1. Open Jupyter Notebook
2. Open `Diabetes_Prediction_Advanced.ipynb`
3. Run all cells from top to bottom
4. View model predictions and evaluation results

---

## Key Learnings
- Data preprocessing and standardization
- Model training and testing
- Model comparison
- Performance evaluation
- Saving and loading trained models

---

## Author
**Avinash Pottelu**

---

## Note
This project was developed by starting from a basic implementation and enhancing it
with advanced machine learning evaluation and real-world practices.

