# Iris Flower Classification Using KNN (Machine Learning)

This project builds a **multi-class classification** model using **K-Nearest Neighbors (KNN)** to predict the **Iris flower species** (Setosa, Versicolor, Virginica) from flower measurements. It follows the complete ML workflow:

**Problem Statement → Selection of Data → Collection of Data → EDA → Train/Test Split → Model Selection → Evaluation Metrics**

---

## Problem Statement
Given flower measurements, predict which **Iris species** the flower belongs to.

**Input Features:**
- Sepal length
- Sepal width
- Petal length
- Petal width

**Output:**
- Predicted Iris species: `setosa`, `versicolor`, `virginica`

---

## Selection of Data
**Dataset Type Used:** Structured tabular dataset (classification)

Why this dataset is suitable:
- Clean and widely used beginner dataset
- 3 classes (multi-class classification)
- Numeric features make training and evaluation easy to understand

---

## Collection of Data
The dataset is loaded directly from Scikit-learn using:
- `sklearn.datasets.load_iris`

This provides:
- `X` = features (flower measurements)
- `y` = labels (species classes)

---

## EDA (Exploratory Data Analysis)
EDA is done in a simple way to confirm the dataset is correct before training:
- Convert features into a DataFrame using `pandas`
- View the first few rows using `df.head()`

This step helps verify feature names and values.

---

## Dividing Training and Testing
The dataset is split using `train_test_split`:
- Training set: model learns patterns
- Testing set: model is evaluated on unseen data

Used in code:
- `test_size=0.2` (80% train, 20% test)
- `random_state=42` (reproducible split)

---

## Model Selection
**Model used:** K-Nearest Neighbors Classifier (`sklearn.neighbors.KNeighborsClassifier`)

Configuration used:
- `k = 5` (number of nearest neighbors)

Why KNN:
- Simple and beginner-friendly
- Predicts based on similarity to nearest data points
- Works well for small, well-separated datasets like Iris

---

## Evaluation Metrics (Used in this Project)
This project evaluates the KNN model using:
- **Accuracy Score:** overall correctness of predictions
- **Confusion Matrix:** shows correct vs incorrect predictions per class
- **Classification Report:** precision, recall, and F1-score for each class

Used in code:
- `accuracy_score(y_test, y_pred)`
- `confusion_matrix(y_test, y_pred)`
- `classification_report(y_test, y_pred, target_names=iris.target_names)`

---

## New Prediction (Inference)
The project also predicts the species for a new flower measurement:
- Input example: `[[5.1, 3.5, 1.4, 0.2]]`
- Output: predicted species name using `iris.target_names`

---

## Main Libraries Used (and why)

1. `numpy`  
   - Used to create a new sample input array for prediction.

2. `pandas`  
   - Converts dataset into a DataFrame and displays preview rows.

3. `matplotlib.pyplot`  
   - Imported for plotting (optional; not used directly in this code flow).

4. `sklearn.datasets.load_iris`  
   - Loads the Iris dataset directly.

5. `sklearn.model_selection.train_test_split`  
   - Splits data into training and testing sets.

6. `sklearn.neighbors.KNeighborsClassifier`  
   - Trains the KNN classification model.

7. `sklearn.metrics`  
   - Evaluates model performance using accuracy, confusion matrix, and classification report.

---

## Output
- Dataset preview (first 5 rows)
- Printed evaluation results:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report
- New flower prediction result (species name)

---

## Developer
Grishma C.D
