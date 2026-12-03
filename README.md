# 🧪 Machine Learning Notebooks

Hands-on Jupyter notebooks implementing core machine learning algorithms with scikit-learn, from regression and classification to clustering, dimensionality reduction, NLP and recommender systems.

## Contents

### Regression
| Notebook | Topic |
|---|---|
| `multiple_linear_regression.ipynb` | Multiple linear regression |
| `polynomial_regression.ipynb` | Polynomial regression |
| `decision_tree_regression.ipynb` | Decision tree regression |
| `random_forest.ipynb` | Random forest regression |
| `satis_tahmini.ipynb` | Sales forecasting from advertising budget (linear regression) |

### Classification
| Notebook | Topic |
|---|---|
| `logistic_regression.ipynb` | Logistic regression |
| `knn_classification.ipynb` | K-Nearest Neighbors |
| `svm_classification.ipynb` | SVM on the Breast Cancer dataset: **95.6% accuracy** (linear kernel) |
| `naive_bayes.ipynb` | Naive Bayes |
| `decision_tree_classification.ipynb` | Decision tree classifier |
| `random_forest_classification.ipynb` | Random forest classifier |

### Unsupervised learning
| Notebook | Topic |
|---|---|
| `kmeans_clustering.ipynb` | K-Means clustering |
| `hierarchical_clustering.ipynb` | Hierarchical (agglomerative) clustering |
| `pca_analysis.ipynb` | Principal Component Analysis |

### Model selection, NLP & recommender systems
| Notebook | Topic |
|---|---|
| `model_selection.ipynb` | Hyperparameter tuning with GridSearchCV + 10-fold CV (KNN; best: Manhattan distance, k = 3) |
| `nlp_sentiment_analysis.ipynb` | Restaurant review sentiment with Bag-of-Words + Naive Bayes: 73% accuracy |
| `recommendation_systems/` | Collaborative filtering and content-based recommenders |

### Data analysis
| Notebook | Topic |
|---|---|
| `covid_analizi.ipynb` | COVID-19 analysis with Our World in Data, plus a Türkiye summary (`turkiye_covid_ozeti.xlsx`) |

## Run
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
jupyter notebook
```

## Tech
Python · scikit-learn · pandas · NumPy · Matplotlib · Seaborn
