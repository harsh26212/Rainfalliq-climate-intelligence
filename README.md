
# Rainfall Prediction and Pattern Analysis Using Machine Learning

## Project Overview
This project focuses on analyzing historical rainfall data and predicting future rainfall using Machine Learning techniques. It uses Python and Jupyter Notebook to perform data preprocessing, exploratory data analysis, visualization, model training, and performance evaluation.

The main objective is to identify rainfall patterns, understand regional variations, and develop a predictive model using historical rainfall records.

## Objectives
- Analyze historical rainfall data.
- Perform data cleaning and preprocessing.
- Explore yearly and regional rainfall patterns.
- Apply different Machine Learning algorithms.
- Compare model performance using evaluation metrics.
- Predict rainfall based on historical trends.

## Dataset
- Time Period: 1901–2017
- Coverage: 36 subdivisions of India
- Data Type: Historical rainfall observations

## Machine Learning Models
The following algorithms were implemented and compared:

1. Linear Regression
2. Support Vector Regression (SVR)
3. Random Forest Regressor
4. Gradient Boosting Regressor
5. Neural Network (MLP)

## Model Performance

| Model | RMSE | MAE | R² Score |
|---|---:|---:|---:|
| Neural Network (MLP) | 286.27 | 209.23 | 0.8870 |
| Linear Regression | 289.39 | 205.62 | 0.8845 |
| SVR | 303.79 | 216.98 | 0.8728 |
| Random Forest | 305.69 | 227.68 | 0.8712 |
| Gradient Boosting | 319.92 | 239.04 | 0.8589 |

**Best Overall Model:** Neural Network (MLP), based on the lowest RMSE and highest R² score.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Feature Engineering
6. Machine Learning Model Training
7. Model Evaluation and Comparison
8. Rainfall Prediction

## Repository Structure

```text
Rainfall-Prediction-ML/
│
├── Rainfall_Prediction.ipynb
├── dataset/
│   └── rainfall_data.csv
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/your-username/rainfalliq-climate-intelligence.git
```

2. Navigate to the project directory:

```bash
cd rainfalliq-climate-intelligence
```

3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Rainfall_Prediction.ipynb` and run the cells.

## Conclusion
This project demonstrates how Machine Learning can be used to analyze historical rainfall patterns and forecast rainfall. Among the evaluated models, Neural Network (MLP) achieved the best overall performance based on RMSE and R² score.

## Author
**Harsh Kumar**  
B.Tech. – Data Science

## Project Guide
**Dr. Saqib UI Sabha**

---
*Developed for academic and learning purposes as part of a Machine Learning project.*
