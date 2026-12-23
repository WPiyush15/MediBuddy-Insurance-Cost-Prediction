# MediBuddy – Healthcare Insurance Cost Prediction

A Machine Learning project that analyzes healthcare insurance data and predicts individual insurance charges using Python.

## Project Overview

This project focuses on analyzing healthcare insurance data to understand the factors that influence insurance costs and developing a machine learning model to predict insurance charges.

The project includes data cleaning, exploratory data analysis (EDA), data visualization, model training, hyperparameter tuning, and model evaluation.

## Objectives

- Analyze the relationship between age, gender, BMI, smoking status, dependents, and insurance charges.
- Study regional differences in insurance costs.
- Identify important factors associated with higher insurance charges.
- Build and evaluate machine learning models.
- Develop a tuned model to predict insurance charges.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab
- Jupyter Notebook

## Dataset Description

The dataset contains 1,338 insurance records.

**Features include:**
- Age
- Gender
- BMI (Body Mass Index)
- Number of children/dependents
- Smoking status
- Geographic region
- Insurance charges (INR)

## Exploratory Data Analysis

The analysis covers:

- Gender-wise insurance charges
- Average and median insurance costs
- Region-wise insurance charges
- Impact of dependents on insurance costs
- Relationship between BMI and insurance charges
- Impact of smoking status
- Relationship between age and insurance charges

### Key Findings

- Average insurance charges: INR 13,270.42
- Median insurance charges: INR 9,382.03
- Smoking status shows a substantial association with insurance charges.
- The Southeast region has the highest average insurance charges among the four regions.
- Age and BMI show positive correlations with insurance charges.

## Machine Learning Workflow

1. Load and combine the datasets.
2. Clean and prepare the data.
3. Perform exploratory data analysis.
4. Separate input features and target variable.
5. Split the dataset into training and testing sets (80:20).
6. Apply numerical scaling and categorical encoding.
7. Train machine learning models.
8. Tune the Random Forest model using GridSearchCV.
9. Evaluate the final model using MAE, RMSE, and R².

## Model Performance

**Final Tuned Random Forest Model**

| Evaluation Metric | Result |
|---|---:|
| MAE | INR 2,516.64 |
| RMSE | INR 4,372.91 |
| R² Score | 0.8768 |

The model achieved an R² score of 87.68% on the test dataset. This indicates that the model explains approximately 87.68% of the variation in insurance charges in the test data. It should not be interpreted as prediction accuracy.

## Project Files

| File | Description |
|---|---|
| MediBuddy_Insurance_Cost_Prediction.ipynb | Complete project notebook |
| MediBuddy_Final_Dataset.csv | Processed dataset |
| MediBuddy_Insurance_Prediction_Model.pkl | Trained machine learning model |
| MediBuddy_Model_Performance.csv | Model evaluation results |
| MediBuddy_Final_Project_Report.docx | Detailed project report |
| MediBuddy_Final_Project_Report.pdf | PDF version of the report |

## How to Run

1. Download or clone this repository.
2. Open the `.ipynb` notebook in Google Colab or Jupyter Notebook.
3. Upload the dataset CSV if required by the notebook.
4. Run the notebook cells in sequence.

## Conclusion

This project demonstrates how data analysis and machine learning can be used to study healthcare insurance costs and predict insurance charges.

The tuned Random Forest model achieved an R² score of 0.8768, showing promising predictive performance on the test dataset.

## Author

**Piyush Warghade**

Computer Engineering

Pillai College of Engineering, New Panvel

---

*Academic Machine Learning Project | 2026–2027*
