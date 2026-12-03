# Telco Customer Churn Prediction

A machine learning project that explores customer churn in a telecommunications dataset and compares classification models to identify customers at risk of leaving.

## Live demo

Try the deployed Streamlit app: [Customer Churn Prediction](https://customer-churn-prediction-9qtjckdj8bmxclt9bhugkg.streamlit.app/)

## Project files

- `Telco_Churn_ML_Project.ipynb` — data exploration, preprocessing, model training, evaluation, and feature-importance analysis.
- `WA_Fn-UseC_-Telco-Customer-Churn.csv` — customer data used by the notebook.

## Dataset

The notebook uses the IBM Sample Telco Customer Churn dataset, containing 7,043 customer records and 21 columns. The target column is `Churn` (`Yes` or `No`).

## Analysis

The notebook includes:

- Exploratory data analysis and visualizations.
- Data cleaning and preprocessing, including handling blank `TotalCharges` values and excluding the `customerID` identifier from model features.
- Preprocessing and classification pipelines for eight models.
- Model comparison using ROC-AUC, precision, recall, and F1-score, with ROC curves and confusion matrices.
- Feature-importance analysis for a tree-based ensemble.

In the notebook's recorded test-set results, Random Forest ranked highest by ROC-AUC (0.8448). Its churn-class recall was 0.79 and F1-score was 0.631.

## Run the project

1. Clone or download this repository.
2. Install Python and the project dependencies:

   ```bash
   python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Start Jupyter from the project directory:

   ```bash
   jupyter notebook
   ```

4. Open `Telco_Churn_ML_Project.ipynb` and run the cells in order. Keep the CSV file in the same directory as the notebook.

## Notes

Model results can vary if the data, preprocessing, or model settings change. This notebook is for educational analysis and should not be treated as a production churn system without further validation.
