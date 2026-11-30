# CSCN8000 - Assignment 2

## Boston Housing Price Prediction Using Machine Learning Models

### Project Overview

In this assignment, I use the Boston Housing dataset to train 
and compare seven different machine learning models to predict 
house values.

The main purpose is to understand how different machine learning 
models perform using the same dataset and identify the best model 
based on the evaluation results.

### Dataset

The Boston Housing dataset contains 506 samples, 13 input features, 
and one target variable (MEDV).

MEDV represents the median value of owner-occupied homes in 
thousands of dollars.

Since the dataset does not contain column headers, I manually 
assign the column names based on the dataset information on Kaggle.

**Dataset Reference:**  
[Boston Housing Dataset - Kaggle](https://www.kaggle.com/code/prasadperera/the-boston-housing-dataset/input)

### Project Steps

1. Data preprocessing and outlier detection
2. Training and testing data split (80% training and 20% testing)
3. Model training
4. Model predictions on testing data
5. Predictive system for new data
6. Model evaluation and comparison
7. Exporting test predictions to a CSV file

### Machine Learning Models

- Linear Regression
- Lasso Regression (L1 Regularization)
- Ridge Regression (L2 Regularization)
- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

Since Logistic Regression is a classification model, I divide 
house values into three categories and use the predicted 
probabilities to estimate house values.

### Libraries Used

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

### Model Evaluation

I use the following metrics to evaluate and compare model performance:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-Squared (R²)

### Results

XGBoost shows the best performance on the testing data, 
followed closely by Random Forest.

| Evaluation Metric | XGBoost |
|---|---:|
| MAE | 1.9618 |
| RMSE | 2.8001 |
| R² | 0.8931 |

Based on these results, XGBoost is the best-performing model 
for this dataset split.

### Project Structure

```text
CSCN8000-Assignment_2/
│
├── data/
│   └── housing.csv
│
├── notebook/
│   ├── Zeynep_Ozdemir_Assignment_2.ipynb
│   └── Zeynep_Ozdemir_Assignment_2.html
│
├── outputs/
│   └── test_predictions.csv
│
├── .gitignore
├── requirements.txt
└── README.md
```

### Project Files

- `data/housing.csv`: Boston Housing dataset.
- `notebook/`: Jupyter Notebook containing the code, explanations, 
  visualizations, results, and HTML version.
- `outputs/test_predictions.csv`: Actual and predicted house values 
  from all seven models.
- `requirements.txt`: Required Python libraries and dependencies.
- `.gitignore`: Excludes unnecessary files and folders from GitHub.
- `README.md`: Project overview and instructions.

### How to Run

#### Step 1: Download or Clone the Repository

Download or clone this repository and open the main project 
folder in Visual Studio Code.

Make sure Python is installed on your computer.

#### Step 2: Create a Virtual Environment

Create a virtual environment to keep the project dependencies 
separate from other Python projects.

```bash
python -m venv .venv
```

#### Step 3: Activate the Virtual Environment

For Windows (PowerShell):

```powershell
.\.venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
source .venv/bin/activate
```

#### Step 4: Install Dependencies

Install all required libraries using the requirements.txt file.

```bash
python -m pip install -r requirements.txt
```

#### Step 5: Run the Jupyter Notebook

1. Make sure the dataset is available in the `data` folder.
2. Open `Zeynep_Ozdemir_Assignment_2.ipynb` from the `notebook` folder.
3. Select `.venv` as the Python kernel.
4. Run all cells in order.
5. The test predictions will be saved in the `outputs` folder.

#### Step 6: Export the Notebook as HTML

Make sure nbconvert is installed.

```bash
python -m pip install nbconvert
```

Run the following command from the main project folder:

```bash
jupyter nbconvert --to html "notebook/Zeynep_Ozdemir_Assignment_2.ipynb"
```

The HTML file will be saved in the `notebook` folder.

#### Step 7: Deactivate the Virtual Environment

After completing the project, deactivate the virtual environment.

```bash
deactivate
```

### Conclusion

This assignment helped me understand the importance of data 
preprocessing, model training, and performance evaluation.

By comparing seven different machine learning models, I observed 
that different algorithms can produce different results using 
the same dataset. XGBoost showed the best overall performance 
for house price prediction in this assignment.
