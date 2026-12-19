# Credit Card Fraud Detection

This notebook explores anomaly detection on a labeled credit card transaction dataset. It compares Isolation Forest, Local Outlier Factor, and One-Class SVM. The notebook uses the `Class` labels to evaluate predictions and prints classification reports.

## Run locally

1. Install Jupyter, pandas, NumPy, SciPy, scikit-learn, Matplotlib, and seaborn.
2. Obtain a compatible credit-card fraud dataset and place `creditcard.csv` next to the notebook. The dataset is not bundled. The notebook expects a numeric transaction dataset with a `Class` column marking fraud.
3. Open [CREDIT CARD FRAUD DETECTION.ipynb](CREDIT%20CARD%20FRAUD%20DETECTION.ipynb) in Jupyter and run the cells in order.

This is a learning project, not a production fraud-detection system. When comparing results, look beyond accuracy: fraud is the minority class.
