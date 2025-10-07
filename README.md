🫀 Heart Disease Prediction Project
A machine learning project focused on predicting heart disease using a comprehensive dataset. This notebook covers the entire machine learning pipeline, from initial data exploration and preprocessing to training and comparing different classification models.

🌟 Key Features
Data Exploration & Cleaning: Initial inspection, checking for missing values, and analyzing column data types.

Exploratory Data Analysis (EDA): Visualizing key feature distributions and relationships.

Preprocessing: Data scaling and handling of categorical features.

Model Training & Comparison: Building and evaluating Logistic Regression and Random Forest classification models.

📊 Dataset Overview
The dataset contains 303 entries with 14 columns. All columns are non-null, indicating a clean dataset for immediate use.





Feature	Data Type	Description (Inferred)
age	int64	Age of the patient
sex	int64	Gender (Binary)
cp	int64	Chest pain type
trtbps	int64	Resting blood pressure
chol	int64	Serum cholesterol in mg/dl
thalachh	int64	Maximum heart rate achieved
oldpeak	float64	ST depression induced by exercise relative to rest
output	int64	Target Variable (0: No Heart Disease, 1: Heart Disease)
... and 6 more features		

Export to Sheets
🔬 Exploratory Data Analysis (EDA) Highlights

Age Distribution: The data is mostly concentrated in the 50-60 age range, as shown by the histogram.



Average Age by Heart Disease: Patients without heart disease (0) have a slightly higher average age (around 56-57) than those with heart disease (1) (around 52-53).



Cholesterol vs. Blood Pressure: A scatter plot showed a general spread, suggesting no strong linear relationship between chol and trtbps.


Cholesterol Distribution: The median cholesterol value appears slightly lower for the heart disease group (1) compared to the no heart disease group (0), though both show several outliers (the dots above the boxes).


Correlation Matrix: The heat map provides a comprehensive view of feature interdependencies, which is crucial for feature selection and model interpretation.

⚙️ Preprocessing Steps

Missing Value Check: No missing values were found, so no imputation or dropping was needed.


Categorical Encoding: The df.info() check revealed no 'object' type columns. Therefore, the One-Hot Encoding step was skipped.





Data Splitting: The dataset was split into training and testing sets with a test size of 20%.

X_train shape: (242, 13)

X_test shape: (61, 13)


Feature Scaling: Standard Scaling was applied to the features (X) to normalize the data, which is especially beneficial for models like Logistic Regression.

📈 Model Performance
Two models were trained and evaluated on the test set:

Model	Accuracy	Precision	Recall	F1-score
Logistic Regression (Unscaled)	0.8033	0.7692	0.9091	0.8333
Random Forest Classifier	0.8361	0.7805	0.9697	0.8649
Logistic Regression (Scaled)	0.8033	0.7692	0.9091	0.8333

Export to Sheets
The Random Forest Classifier was the best-performing model, achieving the highest Accuracy (0.8361) and F1-score (0.8649).

It also had a very high Recall (0.9697), meaning it was excellent at correctly identifying actual positive cases of heart disease (reducing false negatives).

In this instance, scaling did not improve the performance of the Logistic Regression model.
