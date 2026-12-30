# Deep Learning Module End Assignment
## Dataset
The diabetes dataset from the sklearn library is used.
## Preprocessing
1. Checking for duplicate rows. No duplicate rows were identified in the dataset.
2. Checking for missing values. No missing values were identified in the dataset.
3. Outliers were identified in the dataset, but they were not removed since the dataset contained only less rows.
4. Skewness of the columns were checked and appropriate transformations were applied.
5. The dataset was split into training and test splits.
6. StandardScaler was used for scaling the dataset.
## Model Training
An ANN model was trained on the dataset. The model gave a r2 score of 0.4474. Hyperparameter tuning was used which improved the r2 score of the model to 0.5070.