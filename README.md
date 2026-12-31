# Machine Learning — Practical Labs

A collection of five university practical assignments focused on data processing, statistical evaluation, supervised machine learning, and unsupervised learning using Python.

The project demonstrates practical experience with data manipulation, classification algorithms, model evaluation, clustering techniques, and data visualization.

## Lab 1 — Data Processing and Visualization

Worked with a vehicle sales dataset to explore and analyze sales of new and used vehicles.

**Tasks and methods:**
- Loaded and inspected a dataset using Pandas.
- Identified missing values and converted sales and revenue fields into numeric formats.
- Created additional features, including total sales volume, total revenue, and differences between new and used vehicle sales.
- Performed filtering, aggregation, and grouping by year and month.
- Identified periods with the highest and lowest sales and revenue.
- Visualized the results using bar charts, pie charts, and line plots.

**Libraries:** Pandas, NumPy, Matplotlib.

## Lab 2 — Classification Metrics and Class Imbalance

Evaluated two binary classification models using their predicted class probabilities and investigated how class imbalance affects classification performance.

**Tasks and methods:**
- Examined the class distribution and evaluated dataset balance.
- Calculated classification metrics across different decision thresholds:
  - Accuracy, Precision, Recall, and F1-score.
  - Matthews Correlation Coefficient (MCC).
  - Balanced Accuracy and Youden's J statistic.
  - Precision-Recall AUC and ROC AUC.
- Visualized metric changes across classification thresholds.
- Constructed Precision-Recall and ROC curves.
- Introduced class imbalance by randomly removing a proportion of positive-class samples.
- Repeated the evaluation and compared model performance before and after introducing imbalance.

**Libraries:** NumPy, Pandas, Matplotlib, Scikit-learn.

## Lab 3 — Decision Tree Classification

Implemented and evaluated decision tree classifiers using different splitting criteria.

**Tasks and methods:**
- Loaded and explored a structured dataset.
- Prepared training and test subsets.
- Trained Decision Tree classifiers with a maximum depth of 5 using Gini impurity and entropy criteria.
- Visualized the resulting decision trees using Graphviz.
- Evaluated classification performance using accuracy, classification reports, and confusion matrices.
- Investigated the impact of tree depth (`max_depth`) and minimum leaf size (`min_samples_leaf`) on model performance.
- Analyzed and visualized feature importance.

**Libraries:** Pandas, NumPy, Matplotlib, Scikit-learn, Graphviz.

## Lab 4 — K-Nearest Neighbors Classification

Implemented a K-Nearest Neighbors (KNN) classifier and investigated the influence of the number of neighbors on classification performance.

**Tasks and methods:**
- Explored the dataset and examined class distribution.
- Generated multiple train-test splits using `ShuffleSplit` and selected one split for model evaluation.
- Applied feature standardization using `StandardScaler`.
- Trained a KNN classifier using Scikit-learn.
- Evaluated training and test performance using Accuracy, F1-score, and classification reports.
- Visualized classification results using a confusion matrix.
- Compared model performance for different numbers of neighbors (`k = 1–20`).

**Libraries:** Pandas, NumPy, Matplotlib, Scikit-learn.

## Lab 5 — Clustering Analysis

Explored unsupervised learning techniques and compared partition-based and hierarchical clustering algorithms.

**Tasks and methods:**
- Prepared and standardized the dataset, excluding the target quality attribute.
- Determined a suitable number of clusters using three methods:
  - Elbow Method.
  - Average Silhouette Method.
  - Prediction Strength Method.
- Applied K-Means clustering with random initialization.
- Repeated K-Means clustering with K-Means++ initialization and selected the best result based on the Silhouette Score.
- Implemented Agglomerative Clustering using Ward linkage.
- Compared the clustering results using Silhouette Scores.
- Visualized hierarchical clustering with a dendrogram.
- Applied Principal Component Analysis (PCA) to reduce the data to two dimensions and visualize cluster assignments.

**Libraries:** NumPy, Pandas, Matplotlib, Scikit-learn, SciPy.

## Technologies

- **Language:** Python
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib
- **Machine Learning:** Scikit-learn
- **Dimensionality Reduction:** PCA
- **Hierarchical Clustering:** SciPy
- **Decision Tree Visualization:** Graphviz
- **Environment:** Jupyter Notebook

## Project Structure

```text
Machine-Learning/
│
├── lab_1.ipynb
├── lab_2.ipynb
├── lab_3.ipynb
├── lab_4.ipynb
├── lab_5.ipynb
└── README.md
```

## How to Run

1. Clone the repository.
2. Install the required Python libraries:

   ```bash
   pip install numpy pandas matplotlib scikit-learn scipy graphviz jupyter
   ```

3. Make sure the required CSV datasets are available in the notebook's working directory.
4. Open `lab_X.ipynb` in Jupyter Notebook or JupyterLab.
5. Run the cells sequentially.

**Note:** The original assignment descriptions and explanatory text in the notebook are in Ukrainian. This README provides an English overview of the implemented work.

---

*This repository contains academic coursework completed as part of university studies in Applied Mathematics.*