# ❤️ Heart Disease Prediction System Using Machine Learning

An end-to-end Machine Learning project that uses classification algorithms to predict the presence or absence of heart disease based on the UCI Cleveland Heart Disease Dataset.

## 📌 About the Project

The Heart Disease Prediction System is a beginner-friendly Machine Learning project developed using Python and Scikit-learn.

The project analyses healthcare-related data, performs data preprocessing, trains classification models, evaluates their performance, and saves the final trained model for future predictions.

Two Machine Learning algorithms, Logistic Regression and Random Forest, were implemented and compared. Random Forest was selected as the final model based on its overall evaluation performance.

This project demonstrates the practical implementation of a Machine Learning workflow, from dataset loading and preprocessing to model training, evaluation, saving, and prediction.

**Disclaimer:** This project is developed for educational purposes only. It is not a medically validated diagnostic tool and must not be used for medical decision-making.

## 🎯 Project Objective

The main objectives of this project are:

- Analyse the UCI Cleveland Heart Disease Dataset.
- Perform data cleaning and preprocessing.
- Handle missing values using SimpleImputer.
- Prepare features and target variables for classification.
- Train Logistic Regression and Random Forest models.
- Evaluate and compare model performance using standard metrics.
- Select and save the final trained Machine Learning pipeline.
- Generate predictions using the saved model.

## 📊 Dataset Information

**Dataset:** UCI Cleveland Heart Disease Dataset

**Source:** UCI Machine Learning Repository

**Dataset Size:** 303 rows × 14 columns

**Problem Type:** Binary Classification

The dataset contains medical attributes associated with heart disease.

### Features and Their Meanings

| Feature | Description |
|---|---|
| age | Age of the patient |
| sex | Sex category |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol level |
| fbs | Fasting blood sugar indicator |
| restecg | Resting electrocardiographic results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression induced by exercise |
| slope | Slope of the peak exercise ST segment |
| ca | Number of major vessels |
| thal | Thalassemia-related category |

### Target Variable

The original target variable was converted into binary classification:

- `0` – Negative class
- `1` – Positive class

Target distribution:

| Class | Number of Records |
|---|---:|
| 0 | 164 |
| 1 | 139 |

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning, preprocessing, and evaluation |
| Joblib | Saving and loading the trained model |
| Jupyter Notebook | Development and experimentation |
| Git | Version control |
| GitHub | Project hosting and portfolio |

## ⚙️ Project Workflow

The project follows the following Machine Learning workflow:

1. Dataset Loading
2. Dataset Understanding
3. Data Preprocessing
4. Missing Value Identification
5. Missing Value Handling using Median Imputation
6. Feature and Target Separation
7. Train-Test Split
8. Logistic Regression Model Training
9. Random Forest Model Training
10. Model Evaluation and Comparison
11. Final Model Selection
12. Complete Pipeline Creation
13. Model Saving using Joblib
14. Loading the Saved Model
15. Prediction Generation

### Data Preprocessing

- Missing values were identified in the `ca` and `thal` columns.
- Missing values were handled using `SimpleImputer(strategy="median")`.
- The dataset was divided into features (`X`) and target (`y`).
- Train-test split was performed using an 80:20 ratio.
- `random_state=42` was used for reproducibility.
- Stratified splitting was applied to preserve class distribution.
- Preprocessing was incorporated into the final Machine Learning pipeline.

## 🤖 Machine Learning Algorithms

### 1. Logistic Regression

Logistic Regression is a supervised Machine Learning classification algorithm used as a baseline model in this project.

It estimates the probability of a record belonging to a particular class.

### 2. Random Forest Classifier

Random Forest is an ensemble Machine Learning algorithm that combines multiple decision trees to generate predictions.

It was selected as the final model because it achieved better overall performance than Logistic Regression on the evaluation dataset.

## 📈 Model Evaluation Results

The models were evaluated using Accuracy, Precision, Recall, and F1-Score.

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 86.89% | 88.52% |
| Precision | 81.25% | 83.87% |
| Recall | 92.86% | 92.86% |
| F1-Score | 86.67% | 88.14% |

### Confusion Matrices

**Logistic Regression**

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 27 | 6 |
| Actual 1 | 2 | 26 |

**Random Forest**

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 28 | 5 |
| Actual 1 | 2 | 26 |

### Final Model Selection

Random Forest was selected as the final model based on its overall evaluation performance.

It achieved:

- Accuracy: 88.52%
- Precision: 83.87%
- Recall: 92.86%
- F1-Score: 88.14%

These results represent performance on the project's held-out test dataset and do not establish clinical reliability.

## 📊 Visualizations

The following visualizations were created using Matplotlib and Seaborn:

1. Logistic Regression Confusion Matrix Heatmap
2. Random Forest Confusion Matrix Heatmap
3. Model Performance Comparison Bar Chart

The visualizations are stored in the `visualizations/` directory.

## 💾 Model Saving and Prediction

The final preprocessing and Random Forest model pipeline was saved using Joblib.

**Saved model file:**

`models/heart_disease_model.joblib`

The saved pipeline was successfully loaded and verified.

Predictions were generated using the loaded model, including a demonstration with a new input record.

The model returns:

- `0` – Negative class
- `1` – Positive class

## 📁 Project Structure

```text
Heart-Disease-Prediction-System/
│
├── data/
│   └── processed.cleveland.txt
│
├── notebooks/
│   └── 01_dataset_loading.ipynb
│
├── models/
│   └── heart_disease_model.joblib
│
├── visualizations/
│   ├── logistic regression.png
│   ├── random forest.png
│   └── model performance comparison.png
│
├── README.md
├── requirements.txt
└── .gitignore
```


## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone <https://github.com/thelatika-22/Heart_Disease_Prediction_System.git>
```

### 2. Navigate to the Project Directory

```bash
cd Heart-Disease-Prediction-System
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Mac/Linux:**

```bash
source venv/bin/activate
```

### 5. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 6. Open the Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook inside the `notebooks/` directory to explore the project implementation.

### 7. Load the Saved Model

The saved model can be loaded using Joblib:

```python
import joblib

model = joblib.load("models/heart_disease_model.joblib")
```

The loaded pipeline can be used to generate predictions for appropriately formatted input records.

## 🔮 Future Improvements

Possible future improvements include:

- Developing an interactive Streamlit application.
- Adding model explainability techniques.
- Improving the user interface.
- Performing additional validation on independent datasets.
- Exploring additional classification algorithms.
- Adding automated testing.

These improvements are not part of the current completed implementation.

## ⚠️ Limitations and Disclaimer

- The model was trained using a relatively small dataset of 303 records.
- The dataset may not represent all populations or clinical conditions.
- Model performance depends on the quality and characteristics of the dataset.
- Evaluation results are based on a single train-test split.
- The model has not undergone clinical validation.
- The predictions must not be considered medical diagnoses.
- This project is intended strictly for educational and learning purposes.

**This system must not be used to diagnose, treat, or make medical decisions regarding heart disease. Always consult a qualified healthcare professional for medical concerns.**

## 👩‍💻 Author

**Latika Sharma**

B.Tech – Computer Science and Engineering



---

⭐ If you find this project interesting, feel free to explore the repository.
