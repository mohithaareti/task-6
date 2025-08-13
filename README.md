# task-6
# KNN Classification using Iris Dataset

## Objective
Understand and implement **K-Nearest Neighbors (KNN)** for a classification problem using the Iris dataset.

## Steps Followed

### 1. Load Dataset
We used the **Iris dataset** (`Iris.csv`), which contains flower measurements and species labels.

### 2. Feature Normalization
We normalized the features using **StandardScaler** so all features have equal importance.

### 3. Train-Test Split
We split the data into:
- **80% Training Data**
- **20% Testing Data**

### 4. Train the Model
We trained a **KNeighborsClassifier** from `scikit-learn` with different values of `K` (number of neighbors).

### 5. Find Best K
We tested values like `K=1, 3, 5, 7, 9` and picked the one with the best accuracy.

### 6. Evaluation
We used:
- **Accuracy** → Percentage of correct predictions
- **Confusion Matrix** → Shows correct and incorrect predictions for each class

### 7. Visualization
We plotted **decision boundaries** for the first two features to see how KNN separates classes.
