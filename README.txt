#  Decision Tree Classification using Titanic Dataset

## Objective

The objective of this task is to build a Decision Tree Classification model using the Titanic dataset to predict whether a passenger survived or not. This project helps in understanding hierarchical data splitting, decision boundaries, and model evaluation techniques.

---

## Tools and Libraries Used

* Python
* Google Colab
* Pandas
* Matplotlib
* Scikit-learn

---

## Dataset

Titanic Dataset

### Features Used

* Pclass (Passenger Class)
* Sex
* Age
* SibSp (Number of Siblings/Spouses aboard)
* Parch (Number of Parents/Children aboard)
* Fare
* Embarked

### Target Variable

* Survived

  * 0 = Did Not Survive
  * 1 = Survived

---

## Data Preprocessing

### 1. Handling Missing Values

The dataset contained missing values in:

* Age column (177 missing values)
* Embarked column (2 missing values)

Missing values were handled using:

* Median value for Age
* Mode value for Embarked

### 2. Encoding Categorical Variables

Categorical columns were converted into numerical values using Label Encoding:

* Sex:

  * Female = 0
  * Male = 1

* Embarked:

  * C = 0
  * Q = 1
  * S = 2

---

## Model Building

### Train-Test Split

The dataset was divided into:

* Training Data: 80%
* Testing Data: 20%

This allows the model to learn from one portion of the data and be evaluated on unseen data.

### Decision Tree Classifier

A Decision Tree Classifier was created using:

* Criterion: Gini Impurity
* Maximum Depth: 4
* Random State: 42

The model learns patterns in passenger information and predicts survival outcomes.

---

## Model Evaluation

The model was evaluated using:

### Accuracy

Measures the percentage of correctly classified instances.

Formula:

Accuracy = Correct Predictions / Total Predictions

### Precision

Measures how many predicted survivors were actually survivors.

Formula:

Precision = True Positives / (True Positives + False Positives)

### Classification Report

Additional metrics:

* Precision
* Recall
* F1-Score
* Support

were generated using Scikit-learn's classification report.

---

## Tree Visualization

The trained Decision Tree was visualized using Scikit-learn's plot_tree() function.

The visualization shows:

* Decision nodes
* Splitting conditions
* Gini impurity values
* Sample counts
* Predicted classes

This helps in understanding how the model makes decisions.

---

## Results

The Decision Tree model successfully classified Titanic passengers based on their features.

Performance metrics such as Accuracy and Precision were calculated to evaluate model effectiveness.

The tree visualization provided insights into the hierarchical decision-making process of the classifier.

---

## Conclusion

A Decision Tree Classifier was successfully implemented on the Titanic dataset. Missing values were handled, categorical features were encoded, and the data was split into training and testing sets. The model was trained and evaluated using Accuracy and Precision metrics. The visualization of the Decision Tree helped in understanding hierarchical data splitting and decision boundaries. This project demonstrates the practical application of Decision Trees for classification problems and provides a clear understanding of how machine learning models make predictions.
