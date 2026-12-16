Q3 — Iris K-Means clustering with and without PCA
Download Iris.csv from https://www.kaggle.com/datasets/uciml/iris
Place the CSV in this folder beside hard.ipynb.
Install dependencies: pip install -r requirements.txt.
Open and run hard.ipynb from top to bottom.

The notebook drops the Id identifier, sets Species aside, checks data quality, performs label-free EDA, and standardizes the four measurements. It then compares K-Means on the four standardized features (Pipeline A) with K-Means on their first two principal components (Pipeline B), selecting k from 2 to 5 by silhouette score for each. The pipelines are compared in a common 4-D space and with subsample and random-seed stability checks. The adjusted Rand index against Species is reported only after clustering and the choice of k.

Main results: both pipelines select k = 2 (silhouette 0.580 for Pipeline A; 0.613 for Pipeline B in its 2-D space) and give identical clusters at k = 2 and k = 3. ARI against Species is 0.568 at k = 2 and 0.620 at k = 3 (diagnostic only). Two principal components retain 95.8% of the variance.
