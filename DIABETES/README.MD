# Diabetes Prediction using Machine Learning

This project builds a binary classification model to predict whether a person is diabetic based on medical input features. The model is trained using the Pima Indians Diabetes dataset.

---

## Overview

The workflow follows a standard machine learning pipeline:

* Data loading and exploration
* Feature/target separation
* Data standardization
* Train-test split
* Model training using SVM
* Evaluation using accuracy score
* Making predictions on new input

---

## Dataset

* Source: `diabetes.csv`
* Target column: `Outcome`

  * 0 → Non-diabetic
  * 1 → Diabetic

---

## Libraries Used

* NumPy
* Pandas
* Scikit-learn

---

## Data Preprocessing

* Features (`X`) and target (`Y`) are separated
* Data is standardized using `StandardScaler`
* Standardization ensures all features are on the same scale, improving model performance

---

## Train-Test Split

* 80% training, 20% testing
* Stratified split to maintain class balance

---

## Model

* Algorithm: Support Vector Machine (SVM)
* Kernel: Linear

---

## Evaluation

* Training accuracy and test accuracy are computed using `accuracy_score`
* This helps assess both learning and generalization performance

---

## Prediction on New Data

A new input sample is:

* Converted to NumPy array
* Reshaped to match model input format
* Scaled using the same scaler
* Passed to the trained model for prediction

---

## How to Run

1. Clone the repository:

   ```
   git clone https://github.com/san-io-aver/Basic_ML_Projects.git
   ```

2. Navigate to this project:

   ```
   cd basic_ml_projects/diabetes_prediction
   ```

3. Install dependencies:

   ```
   pip install -r requirements.txt
   ```

4. Run the notebook:

   ```
   jupyter notebook
   ```

---

## Notes

* Always use the same scaler for training and prediction
* Do not fit the scaler on test or new input data
* Ensure input features follow the same order as training data

---

## Possible Improvements

* Try different models (Random Forest, Logistic Regression)
* Perform hyperparameter tuning
* Add a simple web interface using Streamlit
# Diabetes Prediction using Machine Learning

This project builds a binary classification model to predict whether a person is diabetic based on medical input features. The model is trained using the Pima Indians Diabetes dataset.

---

## Overview

The workflow follows a standard machine learning pipeline:

* Data loading and exploration
* Feature/target separation
* Data standardization
* Train-test split
* Model training using SVM
* Evaluation using accuracy score
* Making predictions on new input

---

## Dataset

* Source: `diabetes.csv`
* Target column: `Outcome`

  * 0 → Non-diabetic
  * 1 → Diabetic

---

## Libraries Used

* NumPy
* Pandas
* Scikit-learn

---

## Data Preprocessing

* Features (`X`) and target (`Y`) are separated
* Data is standardized using `StandardScaler`
* Standardization ensures all features are on the same scale, improving model performance

---

## Train-Test Split

* 80% training, 20% testing
* Stratified split to maintain class balance

---

## Model

* Algorithm: Support Vector Machine (SVM)
* Kernel: Linear

---

## Evaluation

* Training accuracy and test accuracy are computed using `accuracy_score`
* This helps assess both learning and generalization performance

---

## Prediction on New Data

A new input sample is:

* Converted to NumPy array
* Reshaped to match model input format
* Scaled using the same scaler
* Passed to the trained model for prediction

---

## How to Run

1. Clone the repository:

   ```
   git clone https://github.com/your-username/basic_ml_projects.git
   ```

2. Navigate to this project:

   ```
   cd basic_ml_projects/diabetes_prediction
   ```

3. Install dependencies:

   ```
   pip install -r requirements.txt
   ```

4. Run the notebook:

   ```
   jupyter notebook
   ```

---

## Notes

* Always use the same scaler for training and prediction
* Do not fit the scaler on test or new input data
* Ensure input features follow the same order as training data

---

## Possible Improvements

* Try different models (Random Forest, Logistic Regression)
* Perform hyperparameter tuning
* Add a simple web interface using Streamlit
