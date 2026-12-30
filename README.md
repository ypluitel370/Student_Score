# Student Performance Analysis & Pass/Fail Prediction

An end-to-end data analysis and machine-learning project using a student marks dataset. The notebook covers data cleaning, academic performance analysis, visual storytelling, classification model comparison, hyperparameter tuning, and an example prediction.

## Project highlights
- Cleaned the dataset from **105 records to 100 records**.
- Removed **5 duplicate rows** and standardized gender categories.
- Filled missing values in age and selected subject columns using median imputation; validated the cleaned data with no remaining missing values or duplicate rows at the cleaning stage.
- Calculated total marks, percentage, pass/fail result, grade, division, and rank.
- Compared 9 available classifiers using a stratified 5-fold cross-validation.
- **Gradient Boosting achieved the highest mean Pass-class F1-score: 0.9595 (95.95%).**
- The tuned Gradient Boosting model achieved 1.0000 accuracy, precision, recall, and F1-score on the 20-record holdout test set.

## Important interpretation
The target `Result` is created by a rule: a student passes only when **every subject mark is at least 35**. The model receives those same subject marks as input features. Therefore, the very high test score is expected because the model is learning a rule already encoded in the input columns. This is a useful demonstration of classification workflows, but it is **not independent evidence that the model can predict future academic outcomes from early-term information**. The test set contains only 20 records, so the 100% score should not be generalized.

The notebook also reports a 5-fold cross-validation mean F1-score of 0.9595 for Gradient Boosting. This is a more informative stability check, although it still evaluates the same rule-derived target.

## Repository structure
```text
student_score_github_project/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── student_performance_analysis.ipynb
├── reports/
│   ├── Student_Performance_Analysis_Report.pdf
│   └── Student_Performance_Analysis_Report.docx
└── figures/
    ├── subject_average.png
    ├── pass_fail.png
    ├── cv_model_comparison.png
    ├── feature_importance.png
    ├── gender_average.png
    └── city_average.png
```

## Dataset
The notebook uses a student-score CSV file from a local path. The original CSV was not included with this upload, so it is not bundled here. Before publishing, add the dataset only if you own it or have permission to redistribute it. Otherwise, provide a source link or instructions for obtaining it and keep private student information out of the repository.

## Run the notebook
1. Clone or download this repository.
2. Create and activate a Python virtual environment.
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Place the authorized CSV dataset in a `data/` directory and update the notebook's CSV path to a relative path such as `../data/students_score_dataset.csv`.
5. Open `notebooks/student_performance_analysis.ipynb` in Jupyter or VS Code and run the cells in order.

## Methods
- Data quality checks, median imputation, duplicate removal, category standardization
- Feature engineering: total, percentage, result, grade, division, rank
- Exploratory analysis and visualizations
- One-hot encoding and standard scaling in an sklearn pipeline
- Stratified train/test split (80/20)
- Logistic Regression, Decision Tree, Random Forest, KNN, SVM, Naive Bayes, Gradient Boosting, AdaBoost, and Extra Trees
- Stratified 5-fold cross-validation and GridSearchCV

## Key findings
- 47 students passed and 53 failed under the notebook's all-subjects-at-least-35 rule.
- Average overall percentage was 64.22%; total marks ranged from 315 to 578 out of 700.
- Nepali had the highest subject mean (69.64), while Computer had the lowest (58.84).
- Health had 100 students meeting the 35-mark threshold; Computer had the fewest subject passes (83).
- Gender averages were close: Male 64.93% and Female 63.32%.
- Among the four cities, Taplejung had the highest average percentage (64.86%) and Kathmandu the lowest (63.43%); the differences are small and should not be overinterpreted.
- Math (0.2745), Computer (0.2141), Science (0.1812), and English (0.1742) were the leading model feature-importance values.

## Limitations and next steps
- Dataset is small (100 cleaned records) and may not represent a wider student population.
- Names are present in the notebook dataset; anonymize them before public sharing.
- The target is rule-derived from the same subject marks used as predictors.
- A stronger early-warning study should predict a future outcome using only information available earlier (for example, attendance, previous-term marks, or formative assessments), with a clearly separated outcome period.
- Consider collecting more records, checking class balance, and reporting per-class metrics and confidence intervals.
