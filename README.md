# SCHOLARO – Smart Student Success Predictor

## 1. Project Overview

**SCHOLARO** is a Class XII machine learning and data analytics capstone project. It demonstrates how student performance data can be organised, analysed and used to generate an educational risk prediction.

The project uses synthetic student records and a Logistic Regression model. It also includes subject-wise performance and weekly progress data for dashboard visualisation.

> **Important:** All data is synthetic and intended only for educational demonstration. SCHOLARO is not a validated assessment tool and must not be used to label real students or make decisions about their education.

## 2. Project Objectives

- Generate and explore student performance data.
- Apply data preprocessing using Pandas and Scikit-learn.
- Train a Logistic Regression classification model.
- Evaluate the model using standard classification metrics.
- Store and retrieve project data using SQLite.
- Display performance summaries through a Streamlit dashboard.
- Practise project documentation and collaboration using GitHub.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data handling and analysis |
| NumPy | Numerical operations and data generation |
| Scikit-learn | Data preprocessing, model training and evaluation |
| Logistic Regression | Classification algorithm |
| Joblib | Saving and loading the trained model |
| SQLite | Storing and querying project data |
| Streamlit | Interactive web dashboard |
| Matplotlib | Charts and visualisations |
| GitHub | Version control and project submission |

## 4. Project Folder Structure

```text
SCHOLARO/
├── app.py
├── generate_data_extended.py
├── train_model.py
├── database.py
├── run_queries.py
├── README.md
├── data/
│   ├── student_performance.csv
│   ├── subject_performance.csv
│   └── weekly_progress.csv
├── models/
│   └── student_risk_model.pkl
├── database/
│   └── scholaro.db
└── outputs/
    ├── model_metrics.json
    ├── confusion_matrix.png
    ├── student_summary.csv
    ├── risk_summary.csv
    ├── subject_summary.csv
    └── weekly_summary.csv
```

Some files and folders are generated automatically when the corresponding scripts are run. The exact contents may vary with your implementation.

## 5. Dataset Description

The project uses three linked synthetic CSV datasets. The `student_id` field connects records belonging to the same student.

### A. `student_performance.csv`

Contains student-level records used for model training.

| Column | Description |
|---|---|
| `student_id` | Unique student identifier |
| `attendance_pct` | Attendance percentage |
| `study_hours` | Average study hours |
| `previous_score` | Previous academic score |
| `test_score` | Test score |
| `assignment_completion` | Assignment completion measure |
| `extracurricular` | Extracurricular participation |
| `parent_support` | Parent support indicator |
| `internet_access` | Internet access indicator |
| `sleep_hours` | Average sleep hours |
| `academic_support` | Academic support indicator |
| `at_risk` | Target class: 0 or 1 |

### B. `subject_performance.csv`

Contains subject-wise records for dashboard analysis.

| Column | Description |
|---|---|
| `student_id` | Student identifier |
| `subject` | Subject name |
| `score` | Subject score |

The sample dataset includes Mathematics, Science, English and Computer Science.

### C. `weekly_progress.csv`

Contains weekly progress records for dashboard analysis.

| Column | Description |
|---|---|
| `student_id` | Student identifier |
| `week` | Week label |
| `week_number` | Week number |
| `progress_score` | Weekly progress score |

The sample dataset contains eight weeks of progress for each student.

**Note:** Subject-wise and weekly progress datasets are used for dashboard analytics. They are not additional input features in the original Logistic Regression model.

## 6. Installation and Setup

### Step 1: Install Python

Install Python 3.10 or a compatible version.

### Step 2: Download or clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd SCHOLARO
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with your GitHub repository URL. Alternatively, download the repository as a ZIP file and extract it.

### Step 3: Install required libraries

```bash
pip install pandas numpy scikit-learn joblib matplotlib streamlit
```

SQLite is available through Python's built-in `sqlite3` module.

## 7. Generate the Datasets

Run this command from the main project folder:

```bash
python generate_data_extended.py
```

The script should create these CSV files inside the `data/` folder:

- `student_performance.csv`
- `subject_performance.csv`
- `weekly_progress.csv`

## 8. Train the Machine Learning Model

Run:

```bash
python train_model.py
```

The training script should:

1. Load `student_performance.csv`.
2. Separate the input features and target column (`at_risk`).
3. Split the records into training and testing sets.
4. Preprocess the data.
5. Train a Logistic Regression model.
6. Evaluate the model.
7. Save the trained model and evaluation outputs.

The model is expected at:

```text
models/student_risk_model.pkl
```

Make sure the model folder exists before saving. In Python, create it with:

```python
import os
os.makedirs("models", exist_ok=True)
```

## 9. SQLite Database

Python's built-in `sqlite3` module can store the datasets in a local database.

Database file:

```text
database/scholaro.db
```

Typical table names:

- `students`
- `subjects`
- `weekly_progress`

Example: connect to the database and run a query:

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect("database/scholaro.db")

query = '''
SELECT subject, AVG(score) AS average_score
FROM subjects
GROUP BY subject
ORDER BY average_score DESC;
'''

result = pd.read_sql_query(query, conn)
print(result)

result.to_csv("outputs/subject_average.csv", index=False)
conn.close()
```

Create the database tables and the `outputs/` folder before running this example.

## 10. Run the Streamlit Dashboard

From the main project folder, run:

```bash
streamlit run app.py
```

Open the local URL displayed in the terminal.

Depending on the app implementation, the dashboard may include:

- Overall student performance summaries.
- Subject-wise performance charts.
- Weekly progress visualisation.
- Student performance records.
- Demonstration risk predictions.
- Reports and dataset downloads.

The prediction page requires the trained model at `models/student_risk_model.pkl`. Other dashboard sections may work without it, depending on the app implementation.

## 11. Running the Project in Google Colab

Install the required libraries:

```python
!pip install pandas numpy scikit-learn joblib matplotlib streamlit
```

Upload the project files or clone your GitHub repository. Then run:

```python
!python generate_data_extended.py
!python train_model.py
```

Start Streamlit:

```python
!streamlit run app.py --server.port 8501 &
```

A tunnelling service can be used to access the Streamlit app from a browser. The tunnel URL is temporary and may stop working when the Colab runtime disconnects.

## 12. Model Evaluation

Evaluate the classification model using:

- **Accuracy:** Overall proportion of correct predictions.
- **Precision:** Proportion of predicted positive cases that are positive in the test data.
- **Recall:** Proportion of actual positive cases correctly identified.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion matrix:** Summary of correct and incorrect classifications.

Do not evaluate a model using accuracy alone. Review the other metrics and the confusion matrix as well.

## 13. Expected Learning Outcomes

By completing SCHOLARO, students should be able to:

1. Explain the basic steps of a machine learning project.
2. Read and analyse CSV datasets using Pandas.
3. Identify input features and a target variable.
4. Explain the purpose of Logistic Regression classification.
5. Train and evaluate a basic machine learning model.
6. Save and load a model using Joblib.
7. Create and query SQLite database tables.
8. Build a basic interactive dashboard using Streamlit.
9. Document and submit a project using GitHub.

## 14. Troubleshooting

| Problem | Suggested solution |
|---|---|
| `FileNotFoundError` | Check that the file exists and that the script is being run from the project folder. |
| Model file not found | Run `train_model.py` and confirm that the model is saved in `models/`. |
| Missing Python library | Install it using `pip install library_name`. |
| CSV file not found | Run `generate_data_extended.py` or check the `data/` folder. |
| SQLite table not found | Run the database creation/import script before executing SQL queries. |
| Streamlit command not found | Install Streamlit using `pip install streamlit`. |
| Dashboard chart is empty | Check that the CSV contains the required columns and records. |

## 15. Ethical Use and Limitations

SCHOLARO is a classroom demonstration built with synthetic data. Its predictions are not evidence of a student's ability, potential, motivation or future performance.

A real educational system would require appropriate consent, privacy safeguards, data-quality checks, bias evaluation and expert oversight. A prediction must never replace a teacher's professional judgement or be used to deny a student an opportunity or support.

## 16. Project Credits

- **Project Name:** SCHOLARO – Smart Student Success Predictor
- **Project Category:** Class XII Capstone Project
- **Core Algorithm:** Logistic Regression
- **Interface:** Streamlit
- **Database:** SQLite

---

*Update this README whenever you change the project files, dataset columns, installation steps or dashboard features.*
