# Credit Transaction Anomaly Detection

This project aims to detect suspicious or anomalous financial transactions using unsupervised machine learning techniques. Fraud detection is a critical component of financial compliance, helping to identify unusual patterns that may indicate fraudulent activity.

## Dataset

The dataset (`transactions.csv`) contains the following key features:
- `TransactionID`: A unique identifier for each transaction.
- `TransactionAmount`: The amount involved in the transaction (USD).
- `TransactionDuration`: The duration of the transaction (seconds).
- `AccountBalance`: The account balance after the transaction (USD).

## Approach

We implement multiple anomaly detection algorithms to identify outliers:
1. **Isolation Forest (IForest)**: An ensemble method that isolates anomalies by randomly partitioning the data.
2. **K-Nearest Neighbors (KNN)**: An unsupervised outlier detection method based on the distance to the $k$th nearest neighbor.
3. **Local Outlier Factor (LOF)**: Measures the local density deviation of a data point with respect to its neighbors.

## Installation

To run this project, you need Python and the following libraries:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn pyod
```

## Usage

Run the `notebook.ipynb` to execute the full pipeline:
1. Data loading and exploration.
2. Feature scaling using `StandardScaler`.
3. Model training and anomaly scoring.
4. Visualization of detected anomalies.

## Results

The models identify a subset of transactions as anomalies based on a defined contamination rate. These results provide actionable insights for further investigation by compliance teams.
