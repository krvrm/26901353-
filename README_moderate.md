Q2 — Pima Indians Diabetes: scaled vs unscaled KNN
Download diabetes.csv from https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
Place the CSV in this folder beside moderate.ipynb.
Install dependencies: pip install -r requirements.txt.
Open and run moderate.ipynb from top to bottom.

The notebook checks data quality (duplicates, missing values, physiologically impossible zeros), performs EDA, makes a stratified 80:20 train/test split (random_state=42), engineers the BMI × Age feature, and compares KNN on scaled versus unscaled features. The value of k is selected from 3, 5 and 9 using validation on the training data only, and the final model is evaluated once on the test set (positive class: Outcome = 1).
