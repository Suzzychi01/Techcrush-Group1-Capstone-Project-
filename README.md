# Medical Insurance Cost Prediction

## Project Overview

This project focuses on exploring the factors associated with individual medical insurance charges and developing machine learning models to predict insurance costs based on an individual's demographic and lifestyle characteristics.

Using Python and machine learning techniques, the project examines patterns in medical insurance expenses, identifies the most influential factors associated with insurance charges, and compares the predictive performance of different regression models.

## Problem Statement

Insurance companies need reliable methods for estimating the medical expenses of their customers to support effective pricing, risk assessment and financial planning.

However, medical insurance charges vary considerably among individuals due to differences in characteristics such as age, BMI and smoking status.

This project aims to analyse these factors and develop predictive models that estimate individual medical insurance charges using available demographic and lifestyle information.

## Project Objectives

- Explore and understand the structure of the medical insurance dataset.
- Investigate the relationships between age, BMI, smoking status, number of children, sex, region and insurance charges.
- Compare the average insurance charges of smokers and non-smokers.
- Perform Exploratory Data Analysis (EDA) to identify patterns and relationships.
- Develop machine learning models to predict medical insurance costs.
- Compare Linear Regression and Random Forest Regression models.
- Identify the most influential features in predicting insurance charges.
- Provide insights and recommendations that can support insurance cost estimation and risk assessment.

## Dataset

The project uses the **Medical Cost Personal Dataset**, obtained from Kaggle.

**Dataset source:** [https://www.kaggle.com/datasets/mirichoi0218/insurance]

The original dataset contains 1,338 records and seven columns.

| Variable | Description 

 age: Age of the individual 
 sex:Sex of the individual 
 bmi: Body Mass Index 
children: Number of dependants 
 smoker: Smoking status (yes/no) 
 region: Residential region 
 charges : Individual medical insurance charges 

The target variable for prediction is `charges`.

After removing one duplicate record, the cleaned dataset contains 1,337 records.

## Tools and Technologies

The following tools and libraries were used:

- **Python:** Main programming language.
- **Pandas:** Data manipulation and analysis.
- **NumPy:** Numerical computations.
- **Matplotlib:** Data visualisation.
- **Seaborn:** Statistical data visualisation.
- **Scikit-learn:** Data preprocessing, machine learning and model evaluation.
- **Jupyter Notebook:** Data analysis and model development.

## Project Workflow

### 1. Data Loading and Inspection
- Load the dataset using Pandas.
- Examine the dataset structure, dimensions and data types.
- Check for missing values and duplicate records.
- Generate descriptive statistics.

### 2. Exploratory Data Analysis (EDA)
- Examine the distribution of medical insurance charges.
- Compare insurance charges between smokers and non-smokers.
- Investigate the relationship between age, BMI and insurance charges.
- Examine the influence of children, sex and region on insurance costs.
- Use visualisations to identify patterns, trends and potential outliers.

### 3. Data Preprocessing
- Separate independent variables from the target variable.
- Encode categorical variables using One-Hot Encoding.
- Split the dataset into training and testing sets.
- Scale numerical features using StandardScaler.
- Combine the processed features for model development.

### 4. Model Development

Two regression algorithms were developed:

- **Linear Regression:** Used as a baseline model to examine linear relationships between the input features and insurance charges.
- **Random Forest Regression:** Used to capture more complex relationships and patterns in the dataset.

### 5. Model Evaluation

The models were evaluated and compared using four regression metrics:

- Mean Absolute Error (MAE).
- Mean Squared Error (MSE).
- Root Mean Squared Error (RMSE).
- R-squared (R²).

### 6. Insights and Recommendations

The project identifies important factors associated with medical insurance charges, compares model performance and provides recommendations that may support insurance cost estimation and risk assessment.

## Model Performance

The models produced the following evaluation results:

| Evaluation Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE | 4,177.05 | 2,631.95 |
| MSE | 35,478,020.68 | 22,055,410.32 |
| RMSE | 5,956.34 | 4,696.32 |
| R² Score | 0.807 | 0.880 |

**Key Finding:** Random Forest Regression outperformed Linear Regression across all four evaluation metrics, achieving an R² score of approximately 0.88.

This indicates that Random Forest provided better predictive performance on the test dataset.

## Key Findings

- Smoking status was the most influential feature in the Random Forest model.
- Smokers recorded considerably higher average insurance charges than non-smokers.
- Age and BMI showed positive relationships with medical insurance charges.
- Sex, geographical region and number of children had relatively smaller contributions to the model's predictions.
- Random Forest performed better than Linear Regression in predicting insurance costs.

## Project Structure

The repository contains the following project files:

- `README.md` – Project overview and documentation.
- `Medical_Insurance_Cost_Prediction_Unified.ipynb` – Main project notebook.
- `Data_loading_inspection_and_cleaning.ipynb` – Data loading, inspection and cleaning.
- `EDA_Medical_Insurance_Saamiah.ipynb` – Exploratory data analysis.
- `Further_Exploratory_Data_Analysis_Rofiah.ipynb` – Additional exploratory analysis.
- `Medical_insurance_preprocessing.ipynb` – Data preprocessing.
- `Medical Insurance Cost Prediction.ipynb` – Additional project analysis.
- `Model_Development_local_backup.ipynb` – Model development backup.
- `Medical_insurance_preprocessing_user_backup.ipynb` – Preprocessing backup.
- `insurance.csv` – Original dataset.
- `insurance_cleaned.csv` – Cleaned dataset.
- `requirements.txt` – Required Python libraries.

## How to Run the Project

Follow these steps to run the project on your computer.

**1. Clone the repository**

```bash
git clone https://github.com/Suzzychi01/Techcrush-Group1-Capstone-Project-.git
```

**2. Navigate into the project folder**

```bash
cd Techcrush-Group1-Capstone-Project-
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the main project notebook**

Open `Medical_Insurance_Cost_Prediction_Unified.ipynb` and run the cells sequentially.

Ensure that the dataset files are available in the project directory.

## Group Members

This project was collaboratively completed by:

1. Nwine Confidence Abednego
2. Nnanyere Success Ihechukwu
3. Adesope Rofiah Olajumoke
4. Igwe Esther Chinasaram
5. Ibiyemi Raab Temitope
6. Agbowo Samiah Motunrayo

## Conclusion

This project demonstrates how exploratory data analysis and machine learning techniques can be applied to understand and predict medical insurance costs.

The findings highlight smoking status, age and BMI as important features associated with insurance charges. Among the two models evaluated, Random Forest Regression demonstrated better predictive performance than Linear Regression.

The project provides useful insights into medical insurance cost prediction and demonstrates the potential of data-driven approaches in supporting insurance risk assessment and decision-making.