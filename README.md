# Titanic Survival Prediction

Predicting passenger survival from the Titanic disaster using Machine Learning.

## Kaggle Score
**Public Score: 0.76794** | Competition: [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic)

## What this project does
- Loads and explores real Kaggle Titanic dataset (891 passengers)
- Performs EDA to understand who survived and why
- Engineers new features from raw data:
  - Extracts Title from passenger Name (Mr, Mrs, Miss, Master)
  - Creates FamilySize and IsAlone from SibSp and Parch
  - Converts Age into AgeBand (Child, Teen, Adult, MiddleAge, Senior)
  - Converts Fare into FareBand (Budget, Mid, High, Luxury)
  - Creates HasCabin from missing Cabin data
  - Creates Pclass_Sex interaction feature
- Builds a full sklearn Pipeline with preprocessing and XGBoost
- Uses 5-Fold Cross Validation for honest accuracy measurement
- Generates submission file for Kaggle

## Model Performance
| Metric | Score |
|--------|-------|
| Cross Validation Accuracy | 0.829 |
| Kaggle Public Score | 0.76794 |

## Tech Stack
- Python, Pandas, NumPy
- Scikit-learn (Pipeline, ColumnTransformer, OneHotEncoder)
- XGBoost
- Matplotlib, Seaborn

## How to run
1. Download data from [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data)
2. Place train.csv and test.csv in the project folder
3. Install dependencies: `pip install -r requirements.txt`
4. Open and run `titanic_model.ipynb` cell by cell

## Author
Adarsh Sahu | [GitHub](https://github.com/addaarrssh) | [Kaggle](https://www.kaggle.com/addaarrssh)
