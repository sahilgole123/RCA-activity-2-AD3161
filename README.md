# RCA-activity-2-AD3161
CIE 2 – Activity 2: Binary Classification Using Logistic Regression
Student Details
- Name: Sahil Gole
- Roll Number: AD3161
- Course: Regression and Classification Algorithms (RCA)
- Department: Artificial Intelligence and Data Science
- College: Zeal College of Engineering and Research
- Activity: 2 – Binary Classification
1. Objective
To build a Logistic Regression model for a two-class classification problem, convert model predictions into class labels, and evaluate the model using classification metrics.
2. Dataset Details
- Dataset file: StudentPerformanceFactors.csv
- Number of records: 6,607
- Number of columns: 20
- Target source column: Exam_Score
- Created target column: Pass_Fail
The notebook creates Pass_Fail using the median Exam_Score (67):
- 1 = Exam_Score is greater than or equal to 67 (higher-score group)
- 0 = Exam_Score is below 67 (lower-score group)
Important: These labels are defined using the dataset median. They represent higher-score and lower-score groups in this activity, not an independently specified official school pass/fail rule.

The dataset contains 6,607 student records. The notebook checks missing values and uses preprocessing pipelines to impute missing numerical values with the median and missing categorical values with the most frequent value.

Dataset source: Add the exact source/download URL for StudentPerformanceFactors.csv here before submitting.
3. Tools and Libraries
- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
4. Features Used
The model uses the available student-related columns as input features, excluding Exam_Score and the derived Pass_Fail target.

Numerical features include:
- Hours_Studied
- Attendance
- Sleep_Hours
- Previous_Scores
- Tutoring_Sessions
- Physical_Activity
Categorical features include:
- Parental_Involvement
- Access_to_Resources
- Extracurricular_Activities
- Motivation_Level
- Internet_Access
- Family_Income
- Teacher_Quality
- School_Type
- Peer_Influence
- Learning_Disabilities
- Parental_Education_Level
- Distance_from_Home
- Gender
5. Work Completed
1. Imported the required Python libraries.
2. Loaded and inspected the student performance dataset.
3. Checked the dataset shape, column names, data types and missing values.
4. Created the binary target Pass_Fail using the median exam score.
5. Visualised the distribution of the two target classes.
6. Separated numerical and categorical input features.
7. Built preprocessing pipelines:
   - Numerical missing values are filled using the median and features are standardised.
   - Categorical missing values are filled using the most frequent value and categories are one-hot encoded.
8. Split the data into training and testing sets using an 80:20 split with stratification and random_state=42.
9. Trained a Logistic Regression model using a scikit-learn pipeline.
10. Generated predictions for the test set.
11. Evaluated the model using accuracy, a classification report and a confusion matrix.
12. Predicted the class and probability for one new student example.
6. Train-Test Split
- Training records: 5,285
- Testing records: 1,322
- Split: 80% training and 20% testing
- Stratification: Used to preserve the class proportions in both sets.
7. Model Evaluation Results
The executed notebook reports:
Metric	Result
Test accuracy	97.73%


Classification report:
Class	Precision	Recall	F1-score	Support
0 – Lower-score group	0.98	0.97	0.97	577
1 – Higher-score group	0.98	0.98	0.98	745
Macro average	0.98	0.98	0.98	1,322
Weighted average	0.98	0.98	0.98	1,322


The confusion matrix is displayed as a heatmap in the notebook.
8. Example Prediction
The notebook tests a sample student profile and reports:
- Predicted class: PASS / HIGHER PERFORMANCE (class 1)
- Predicted probability of class 1: 100.0%
This is a model estimate for the supplied example, not a guaranteed result.
9. Conclusion
A Logistic Regression pipeline was trained to classify student records into lower-score and higher-score groups based on a median Exam_Score threshold of 67. The executed notebook reports 97.73% test accuracy. The result indicates strong performance on this test split. However, the target is a median-based grouping, so it should not be interpreted as an official pass/fail decision. Predictions are estimates and should not be used as the only basis for decisions about students.
10. Project Files
- logistic_regression_model.ipynb – Notebook containing the Python code, outputs and visualisations.
- StudentPerformanceFactors.csv – Dataset used for the activity.
- README.md – Project description and summary.
- https://github.com/complexiota
