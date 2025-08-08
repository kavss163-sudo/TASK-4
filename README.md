# TASK-4

Task 4: Logistic Regression & Model Evaluation

  This task focused on building and evaluating a binary classification model to predict tumor diagnosis (malignant or benign) using the Breast Cancer Wisconsin dataset.

Steps I Followed:

1.Data Cleaning:
   Dropped irrelevant columns (id, Unnamed: 32), converted diagnosis labels (M → 1, B → 0).

2.Train/Test Split:
   Split the dataset into 80% training and 20% testing sets with stratified sampling.

3.Feature Scaling:
   Applied StandardScaler to normalize numerical features for better model performance.

4.Model Training:
   Trained a Logistic Regression model using the standardized training data.

5.Model Evaluation:
   Evaluated predictions using a confusion matrix, precision, recall, F1-score, and ROC-AUC score.

6.Threshold Tuning:
   Adjusted the decision threshold and observed changes in performance metrics.

7.Sigmoid Function Visualization:
   Plotted the sigmoid curve to understand how logistic regression maps values to probabilities.
