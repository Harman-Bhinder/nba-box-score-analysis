# NBA Box Score Analysis Using Machine Learning

## Project Overview

This project was developed for CSCI 1070 at Saint Louis University in December 2026. It explores the relationship between NBA player and team statistics and overall basketball performance using data analysis and machine learning.

## Research Questions

- Which team box score statistics are most closely associated with winning an NBA game?
- How informative is historical player performance when analyzing scoring outcomes?

## Dataset

The project uses NBA box score data from the 2024–2025 season, including both the regular season and playoffs.

- 28,265 player-game records
- 569 NBA players
- 30 NBA teams
- 27 original data columns

**Dataset file:** `nba_dailyleaders_full_24_25.csv`

**Original source:** [NBA - Player Stats - Season 24/25](https://www.kaggle.com/datasets/eduardopalmieri/nba-player-stats-season-2425) by Eduardo Palmieri on Kaggle.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Methodology

- Data cleaning and preprocessing
- Exploratory data analysis
- Data visualization
- Data aggregation
- Feature engineering
- Logistic and linear regression
- Model evaluation and baseline comparisons

## Key Findings

- Field goal percentage was strongly associated with team success.
- Winning teams averaged a 49.1% field goal percentage, compared to 44.3% for losing teams.
- Logistic regression achieved 98.1% classification accuracy using completed-game statistics.
- The linear regression model performed only slightly better than its baseline.

## Limitations

- The dataset covers only one NBA season.
- Injury and lineup information was unavailable.
- Completed-game statistics cannot be used to interpret classification accuracy as pregame predictive accuracy.
- Season-wide opponent averages introduce potential data leakage.
- Statistical associations do not necessarily establish causation.

## Contributors

- Harman Bhinder
- Rupesh Mansa

## Academic Information

- University: Saint Louis University
- Course: CSCI 1070
- Completed: December 2026
