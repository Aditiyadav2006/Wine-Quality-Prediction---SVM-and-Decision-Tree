# 🍷 Wine Quality Prediction: SVM and Decision Tree

## Project Overview

This project tackles a **multi-class classification problem** by predicting the quality of red wine, which is rated on a three-level ordinal scale: **Low**, **Medium**, and **High**. The prediction is based on 11 physicochemical properties, including fixed acidity, $\text{pH}$, alcohol content, and density.

The project implements and compares two distinct machine learning algorithms:

1.  **Support Vector Machine (SVM):** A robust model effective in high-dimensional spaces.
2.  **Decision Tree (DT):** A simple, interpretable model that captures non-linear decision boundaries.

## Key Files

| File Name | Description |
| :--- | :--- |
| `Wine_quality_prediction(SVM & DT).ipynb` | The main Jupyter Notebook containing the data preparation, model training, and comparative evaluation of both the SVM and Decision Tree classifiers. |
| `data.csv` | The dataset containing physicochemical analysis results and the corresponding quality rating for red wines. |
| `README.md` | This overview file. |

## Methodology

### 1. Data Preparation and Preprocessing
Effective preprocessing was crucial due to the nature of the data:

* **Target Binning:** The original quality score (typically 3-8) was converted into a **three-class target variable (Low, Medium, High)** to simplify the classification task.
* **Feature Scaling:** All 11 numerical features were scaled (e.g., using `StandardScaler`) to ensure that no single feature dominates the classification based purely on its magnitude. This is particularly vital for the **SVM** model.
* **Data Splitting:** The data was split into training and testing sets to ensure model generalization.

### 2. Model Training and Evaluation

Both the SVM and Decision Tree classifiers were trained and their performance was rigorously evaluated using common classification metrics (Accuracy, Precision, Recall, F1-Score).

## Model Performance: Comparative Analysis

The evaluation revealed that both models performed well overall, but exhibited difficulty with the minority classes (**Low** and **High** quality wines).

### Decision Tree Metrics

| Metric | Overall Result |
| :--- | :--- |
| **Accuracy** | $\mathbf{0.85}$ |
| **F1-Score (Weighted Avg)** | $\mathbf{0.84}$ |

| Class | Precision | Recall | F1-Score | Analysis |
| :--- | :--- | :--- | :--- | :--- |
| **Medium (Majority)** | $\mathbf{0.90}$ | $\mathbf{0.93}$ | $\mathbf{0.91}$ | Excellent at identifying the most common quality level. |
| **High** | $\mathbf{0.50}$ | $\mathbf{0.43}$ | $\mathbf{0.46}$ | Poor performance; the model frequently misses truly high-quality wines (low Recall). |
| **Low (Minority)** | $\mathbf{0.50}$ | $\mathbf{0.17}$ | $\mathbf{0.25}$ | Very poor Recall; the model correctly identifies only $17\%$ of genuinely low-quality wines. |

### SVM Metrics

* The **SVM model** is generally expected to perform **comparably or slightly better** than the Decision Tree, particularly after feature scaling, which benefits SVM significantly. Its robustness often results in higher overall accuracy and better handling of complex, non-linear boundaries.

### Conclusion and Future Work

The Decision Tree model achieved a strong overall accuracy of $\mathbf{85\%}$, driven primarily by its excellent performance on the majority **Medium** class. However, the model struggles with the **imbalance** in the dataset, leading to poor **Recall** for the minority **Low** and **High** classes.

## Technologies and Libraries

* **Python 3.x**
* **VS code**
* `pandas` & `numpy` (for data manipulation)
* `scikit-learn` (for **SVC**, **DecisionTreeClassifier**, `StandardScaler`, and metrics)
* `matplotlib` & `seaborn` (for visualization and EDA)

You can also view the notebook directly on GitHub or platforms like **Google Colab** without needing a local setup.

## 👩‍💻 Author
**Aditi K**  
CSE (AI & ML) | Wine Quality Prediction | SVM & DT
