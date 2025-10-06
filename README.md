# PCA Assignment: Life Expectancy Dataset

## Description
This repository contains a completed notebook implementing **Principal Component Analysis (PCA)** from scratch using **NumPy**. The notebook performs the following tasks:

1. Loads the Life Expectancy dataset and handles missing values.
2. Standardizes numeric features (mean = 0, standard deviation = 1).
3. Computes the covariance matrix of the standardized data.
4. Performs eigendecomposition to obtain eigenvalues and eigenvectors.
5. Selects principal components dynamically based on explained variance.
6. Projects the data onto the selected principal components.
7. Outputs the reduced dataset.
8. Visualizes the original data and the PCA-reduced data.
9. Includes explanations of the PCA effects.

---

## Files
- life expectancy.ipynb — The main Colab notebook with all code cells 

## How to Run
1. Open the notebook in Google Colab.
2. Upload the life expectancy.csv dataset when prompted.
3. Run all cells sequentially to reproduce the results:
   - Standardization of the dataset
   - Covariance computation
   - Eigenvalues and eigenvectors
   - Principal component selection
   - Data projection and visualization
4. Review plots to compare the original and PCA-reduced data.

---

## Notes
- All steps are implemented using **NumPy only** (no sklearn).
- Missing values in the dataset are filled using **column means**.
- The first 8 principal components retain ~91.5% of the original variance.
- Visualizations show how PCA preserves the data structure while reducing dimensionality.

---

## Author
David Birenzi