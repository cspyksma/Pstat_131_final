  # MBA Admissions Prediction

  A final project for PSTAT 131 analyzing MBA admissions data with exploratory data analysis and machine learning in R.

  ## Overview

  This project studies which applicant characteristics are most associated with MBA admission outcomes and compares several classification models
  for predicting whether an applicant is admitted.

  The analysis is written in `Final_131.Rmd` and uses applicant features such as GPA, GMAT score, gender, race, work experience, and undergraduate
  major.

  ## Authors

  - John Nicholson
  - Cole Spyksma

  ## Project Questions

  This project focuses on two main questions:

  - What patterns appear in the profiles of admitted MBA applicants?
  - Which classification model best predicts admission outcomes from applicant data?

  ## Methods

  The workflow includes:

  - Data cleaning and preprocessing
  - Exploratory data analysis
  - Dummy-variable encoding for categorical predictors
  - Train/test split
  - 10-fold cross-validation
  - Model comparison using classification accuracy
  - ROC and AUC evaluation
  - Final test-set evaluation with a confusion matrix

  ## Models Used

  The following models are compared:

  - Logistic Regression
  - Random Forest
  - Gradient Boosting
  - Support Vector Machine (SVM)
  - K-Nearest Neighbors (KNN)

  ## Key Results

  The analysis found that:

  - Logistic Regression and SVM performed best in cross-validation
  - SVM was used for ROC analysis and final evaluation
  - The reported AUC is approximately `0.781`
  - The final test accuracy is approximately `85.6%`

  These results suggest that standard applicant features contain useful predictive signal, though the model still struggles with class imbalance and
  identifying positive admission outcomes consistently.

  ## Data

  The project uses an MBA admissions dataset loaded from `mba.csv`.

  Key variables include:

  - `gpa`
  - `gmat`
  - `gender`
  - `race`
  - `work_exp`
  - `major`
  - `admission`

  ### Preprocessing

  The analysis:

  - Replaces blank values with missing values
  - Fills missing admission values as `Deny`
  - Fills missing race values as `International`
  - Removes remaining missing rows
  - Removes duplicate rows
  - Converts character columns to factors
  - Creates a binary admission target
  - Encodes categorical predictors for modeling

  ## File Structure

  ```text
  .
  ├── Final_131.Rmd
  └── mba.csv

  ## Requirements

  This project uses R and the following packages:

  - tidyverse
  - fastDummies
  - gbm
  - randomForest
  - e1071
  - rsample
  - ROCR
  - caret
  - kknn
  - class
  - knitr
  - pROC
  - ggplot2
  - gridExtra

  Install them with:

  install.packages(c(
    "tidyverse",
    "fastDummies",
    "gbm",
    "randomForest",
    "e1071",
    "rsample",
    "ROCR",
    "caret",
    "kknn",
    "class",
    "knitr",
    "pROC",
    "ggplot2",
    "gridExtra"
  ))

  ## How To Run

  1. Clone the repository.
  2. Make sure mba.csv is available locally.
  3. Update the dataset path in Final_131.Rmd if needed.
  4. Open Final_131.Rmd in RStudio.
  5. Knit the file to generate the report.

  ## Recommended Improvement

  The current script reads data from:

  read.csv("~/Downloads/mba.csv")

  For portability, this should be changed to:

  read.csv("mba.csv")

  so the project runs directly from the repository root.

  ## Course Context

  This repository was created as a final project for PSTAT 131.

  ## License

  No license is currently specified in this repository.
