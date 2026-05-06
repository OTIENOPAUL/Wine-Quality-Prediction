# 🍷 Wine Quality Prediction using Machine Learning

## 📌 Overview
This project builds a machine learning model to predict the quality of wine based on its physicochemical properties. Using classification techniques, the model determines whether a wine is of good or poor quality.

The workflow covers the full data science pipeline: data loading, exploration, preprocessing, model training, evaluation, and deployment of a simple predictive system.

---

## 📊 Dataset
The dataset contains various chemical attributes of wine, such as:
- Fixed acidity
- Volatile acidity
- Citric acid
- Residual sugar
- Chlorides
- Free sulfur dioxide
- Total sulfur dioxide
- Density
- pH
- Sulphates
- Alcohol

Target variable:
- **Quality** (converted into binary classification: Good vs Bad)

---

## ⚙️ Project Workflow

### 1. Import Dependencies
Standard data science libraries are used:
- NumPy
- Pandas
- Matplotlib / Seaborn
- Scikit-learn

---

### 2. Data Collection
- Load dataset
- Inspect structure and missing values

---

### 3. Data Analysis & Visualization
- Statistical summaries
- Distribution plots
- Feature relationships

---

### 4. Correlation Analysis
- Identify:
  - Positive correlations (features that increase quality)
  - Negative correlations (features that reduce quality)

---

### 5. Data Preprocessing
- Feature selection
- Data cleaning
- Scaling (if applicable)

---

### 6. Label Binarization
- Convert quality scores into:
  - `1 → Good`
  - `0 → Bad`

---

### 7. Train-Test Split
- Split dataset into training and testing sets

---

### 8. Model Training
- Algorithm used: **Random Forest Classifier**
- Reason:
  - Handles non-linear relationships
  - Robust to overfitting
  - Works well with tabular data

---

### 9. Model Evaluation
- Accuracy score used to measure performance

---

### 10. Predictive System
- Build a simple system to:
  - Input new wine data
  - Predict quality outcome

---

## 📈 Results
- The model achieves reliable accuracy in distinguishing between good and bad quality wines.
- Feature importance analysis highlights key chemical drivers of wine quality.

---

## 🚀 How to Run

1. Clone the repository:
```bash
git clone https://github.com/your-username/wine-quality-prediction.git
cd wine-quality-prediction
