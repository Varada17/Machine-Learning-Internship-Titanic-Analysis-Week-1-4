# Machine Learning – Titanic Dataset Exploration

## Project Overview

This project was completed as part of the Machine Learning Winter Internship – Week 1 assignment, titled **Explore a Dataset**.

The objective is to explore the Titanic passenger dataset using Python and Pandas, understand its structure, examine missing values and generate meaningful visualisations using Matplotlib and Seaborn.

## Dataset Information

- **Dataset:** Titanic Passenger Dataset
- **Source:** Seaborn Dataset Repository
- **Total Records:** 891
- **Total Columns:** 15
- **Missing Age Values:** 177
- **Missing Deck Values:** 688
- **Missing Embarked Values:** 2

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Dataset Exploration

The following operations were performed:

1. Imported the required Python libraries.
2. Loaded the Titanic dataset using Pandas.
3. Displayed the first five records.
4. Examined the number of rows and columns.
5. Inspected column names and data types.
6. Identified missing values in each column.
7. Generated descriptive statistical summaries.

## Data Visualisations

Four visualisations were created:

1. **Age Distribution Histogram:** Displays the distribution of passenger ages.
2. **Survival by Gender:** Compares survival counts between male and female passengers.
3. **Average Fare by Passenger Class:** Compares average ticket fares across passenger classes.
4. **Correlation Heatmap:** Displays relationships between numerical variables.

## Key Findings

- The dataset contains 891 passenger records and 15 columns.
- Most passengers with recorded ages were between approximately 20 and 40 years old.
- Female passengers had a substantially higher survival count than male passengers.
- First-class passengers paid the highest average ticket fare.
- Passenger class and fare showed a negative correlation of approximately -0.55.

## Project Files

- `Machine_Learning_Week1_Titanic_Dataset.ipynb` – Google Colab notebook containing the Python code, dataset exploration and visualisations.
- `README.md` – Project documentation.

## Project Link

[Google Colab Notebook](https://colab.research.google.com/drive/1zah9c7g69Py47Zg3ElSGYKQmICmRlawc?usp=sharing)

## Conclusion

This project provided practical experience in dataset loading, data inspection, missing-value analysis, descriptive statistics and data visualisation. It helped develop an understanding of how Python libraries can be used to explore datasets and identify meaningful patterns before applying Machine Learning algorithms.


---

## Week 2 – Prepare the Data

**Task:** Data Preprocessing and Preparation

In Week 2 of the Machine Learning Internship, I worked on preparing the Titanic dataset for machine learning by applying essential data preprocessing techniques.

### Work Completed
- Loaded and explored the Titanic dataset using Python.
- Identified and handled missing values using median and mode imputation.
- Removed columns with excessive missing values and redundant information.
- Applied One-Hot Encoding to convert categorical variables into numerical values.
- Standardised numerical features using StandardScaler.
- Split the dataset into 80% training data and 20% testing data.
- Identified the five most important features using Random Forest feature importance.

### Technologies and Libraries
- Python
- Pandas
- NumPy
- Seaborn
- Scikit-learn
- Matplotlib

### Notebook
`ML_Internship_Week2_Prepare_the_Data.ipynb`
Google colab: https://colab.research.google.com/drive/1HPGzKm1E5I3LMaPsKGt3z9_BkkbtDyd4?usp=sharing
---

## Internship Progress

| Week | Assignment | Status |
|---|---|---|
| Week 1 | Explore a Dataset – Titanic Dataset Exploration | Completed |
| Week 2 | Prepare the Data – Data Preprocessing | Completed |

---

## Author

**Varada Ravindra Hartalkar**

Machine Learning Winter Internship

## Week 3: Train Two Machine Learning Models

### Objective
The objective of this task was to train two machine learning classification models using the Titanic dataset, evaluate their performance, and compare their results using standard classification metrics.

### Dataset
- **Dataset:** Titanic Dataset
- **Source:** Seaborn built-in dataset
- **Target Variable:** `survived`
- **Training Records:** 712
- **Testing Records:** 179
- **Input Features:** 9

### Data Preparation
- Loaded the built-in Titanic dataset using Seaborn.
- Selected relevant input features and the target variable.
- Handled missing values in the `age` column using the median.
- Handled missing values in the `embarked` column using the mode.
- Applied one-hot encoding to categorical features.
- Split the dataset into 80% training and 20% testing data.
- Applied StandardScaler to numerical features.

### Machine Learning Models

**1. Logistic Regression**
- Trained using `LogisticRegression(max_iter=1000)`.
- Generated predictions on the test dataset.
- Evaluated using accuracy, precision, recall, confusion matrix and classification report.

**2. Random Forest Classifier**
- Trained using `RandomForestClassifier(n_estimators=100, random_state=42)`.
- Generated predictions on the test dataset.
- Evaluated using the same classification metrics.

### Model Performance Comparison

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.45% | 81.56% |
| Precision | 78.33% | 79.03% |
| Recall | 68.12% | 71.01% |

### Results and Conclusion
Both models successfully completed training and evaluation.

Random Forest achieved better results across all three evaluation metrics, with an accuracy of 81.56%, compared with 80.45% for Logistic Regression.

Based on the experimental results, Random Forest was identified as the better-performing model for this classification task.

### Technologies and Libraries Used
- Python
- Google Colab
- Pandas
- NumPy
- Seaborn
- Scikit-learn

### Notebook
[Open Week 3 – Train Two Machine Learning Models in Google Colab](https://colab.research.google.com/drive/1HPGzKm1E5I3LMaPsKGt3z9_BkkbtDyd4?usp=sharing)

## Week 4: Improve and Present

### Objective
The objective of this task was to improve the best-performing machine learning model from Week 3, compare its performance before and after improvement, identify important features, and present the findings in a simple and understandable manner.

### Baseline Model
Random Forest Classifier was selected as the baseline model because it performed better than Logistic Regression in Week 3.

**Original Random Forest Results:**
- Accuracy: 81.56%
- Precision: 79.03%
- Recall: 71.01%

### Method 1: Hyperparameter Tuning using GridSearchCV

GridSearchCV was implemented to identify suitable hyperparameter combinations for the Random Forest model.

The following parameters were tested:
- `n_estimators`: 100, 200, 300
- `max_depth`: None, 5, 10, 15
- `min_samples_split`: 2, 5
- `min_samples_leaf`: 1, 2

Five-fold cross-validation was used with accuracy as the scoring metric.

**Best Parameters:**
- `n_estimators`: 300
- `max_depth`: 10
- `min_samples_split`: 2
- `min_samples_leaf`: 2

Best cross-validation accuracy: **83.44%**

**Tuned Model Test Results:**
- Accuracy: 80.45%
- Precision: 80.36%
- Recall: 65.22%

The tuned model improved precision slightly but did not improve test accuracy or recall compared with the original Random Forest.

### Method 2: Feature Engineering using FamilySize

A new feature named `FamilySize` was introduced to represent the total number of family members travelling together.

Formula:

`FamilySize = sibsp + parch + 1`

A new Random Forest model was trained using this additional feature.

**Results:**
- Accuracy: 82.12%
- Precision: 78.46%
- Recall: 73.91%

The addition of FamilySize improved test accuracy and recall compared with the original Random Forest model.

### Model Performance Comparison

| Model | Accuracy | Precision | Recall |
|---|---:|---:|---:|
| Original Random Forest | 81.56% | 79.03% | 71.01% |
| GridSearchCV Tuned Model | 80.45% | 80.36% | 65.22% |
| Random Forest + FamilySize | 82.12% | 78.46% | 73.91% |

### Feature Importance Analysis

Feature importance was extracted from the Random Forest model trained with the FamilySize feature.

The most influential features were:

1. Sex (male)
2. Fare
3. Age
4. Passenger Class
5. FamilySize

The feature importance scores were visualized using a horizontal bar chart created with Matplotlib.

### Management Summary

The project explored whether passenger information could be used to predict survival in the Titanic disaster. The Random Forest model achieved 81.56% accuracy initially. After adding the FamilySize feature, its accuracy increased to 82.12%.

The analysis showed that sex, fare, age and passenger class were among the most influential features. However, the model is based on historical Titanic data, and its predictions may not generalize to other situations. Accuracy also does not guarantee that every individual prediction is correct.

### Conclusion

Two model-improvement approaches were tested. GridSearchCV did not improve test accuracy, whereas feature engineering using FamilySize increased accuracy from 81.56% to 82.12%.

This task provided practical experience in hyperparameter tuning, feature engineering, model evaluation, feature importance analysis and communicating machine learning results.

### Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Seaborn
- Scikit-learn
- Matplotlib

### Google Colab Notebook

[Open Week 4 – Improve and Present](https://colab.research.google.com/drive/1HPGzKm1E5I3LMaPsKGt3z9_BkkbtDyd4)
