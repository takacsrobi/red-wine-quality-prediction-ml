# Red Wine Quality Prediction

*Introduction to Data Science · Semester project*

How closely can 11 laboratory measurements predict the scores experts give Portuguese red wines on a 0–10 scale?

[Explore the notebook (Hungarian)](Borminoseg_feleves_projekt.ipynb) · [View the dataset](kaggle_dataset/winequality-red.csv)

## Results

**Linear regression using all 11 measurements reduced test RMSE by 18.2%** compared with predicting the training set’s average score for every wine.

| Model | Test RMSE ↓ | Test R² ↑ |
| :--- | ---: | ---: |
| Training mean baseline | 0.8141 | −0.0001 |
| **Linear regression (11 features)** | **0.6658** | **0.3310** |

Predictions clustered around the middle of the scale. Wines rated **4** received an average prediction of **5.16**, while those rated **8** averaged **6.41**. Only four wines in the test set scored 8, so that estimate is less certain.

## Method

1. **Prepare the data.** Removing 240 duplicate rows left 1,359 observations. The analysis used 1,087 for training and held out 272 for testing.
2. **Compare models.** Three linear models used different inputs — alcohol alone, all 11 measurements, and all 11 plus a squared alcohol term. Three decision trees used maximum depths of 3, 5, and 8.
3. **Select and test.** The 11-feature linear model had the lowest mean root mean squared error (RMSE) across five validation folds. Its validation error of 0.6631 points was close to its test error of 0.6658 points.

## Run locally

From the project directory, run the following commands in a Python environment.

```bash
python -m pip install jupyterlab numpy pandas matplotlib scikit-learn
python -m jupyterlab Borminoseg_feleves_projekt.ipynb
```

In JupyterLab, choose **Run → Run All Cells**. The notebook reads the included CSV directly.

## Data source

Cortez et al. (2009), [Wine Quality](https://doi.org/10.24432/C56S3T), UCI Machine Learning Repository. The red wine CSV comes from [Kaggle](https://www.kaggle.com/datasets/uciml/red-wine-quality-cortez-et-al-2009).
