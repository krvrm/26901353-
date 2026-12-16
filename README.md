# 26901353-
ml_lab_practical
# Machine Learning Assignment

Install the dependencies once for all three notebooks: `pip install -r requirements.txt`

## Q1 — Red Wine K-Means clustering
1. Download `winequality-red.csv` from https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009
2. Place the CSV in this folder beside `easy.ipynb`.
3. Install dependencies: `pip install -r requirements.txt`.
4. Open and run `easy.ipynb` from top to bottom.

The notebook removes exact duplicate rows, checks data quality, performs EDA, standardizes the three assigned features, fits K-Means (k=3), and reports silhouette score and cluster profiles in original units.

## Q2 — Pima Indians Diabetes: scaled vs unscaled KNN
1. Download `diabetes.csv` from https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
2. Place the CSV in this folder beside `moderate.ipynb`.
3. Install dependencies: `pip install -r requirements.txt`.
4. Open and run `moderate.ipynb` from top to bottom.

The notebook checks data quality (duplicates, missing values, physiologically impossible zeros), performs EDA, makes a stratified 80:20 train/test split (`random_state=42`), engineers the BMI × Age feature, and compares KNN on scaled versus unscaled features. The value of k is selected from 3, 5 and 9 using validation on the training data only, and the final model is evaluated once on the test set (positive class: Outcome = 1).

## Q3 — Iris K-Means clustering with and without PCA
1. Download `Iris.csv` from https://www.kaggle.com/datasets/uciml/iris
2. Place the CSV in this folder beside `hard.ipynb`.
3. Install dependencies: `pip install -r requirements.txt`.
4. Open and run `hard.ipynb` from top to bottom.

The notebook drops the `Id` identifier, sets `Species` aside, checks data quality, performs label-free EDA, and standardizes the four measurements. It then compares K-Means on the four standardized features (Pipeline A) with K-Means on their first two principal components (Pipeline B), selecting k from 2 to 5 by silhouette score for each. The pipelines are compared in a common 4-D space and with subsample and random-seed stability checks. The adjusted Rand index against `Species` is reported only after clustering and the choice of k.

**Main results:** both pipelines select k = 2 (silhouette 0.580 for Pipeline A; 0.613 for Pipeline B in its 2-D space) and give identical clusters at k = 2 and k = 3. ARI against `Species` is 0.568 at k = 2 and 0.620 at k = 3 (diagnostic only). Two principal components retain 95.8% of the variance.
