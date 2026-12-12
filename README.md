username.
# Spotify Hit Prediction 🎧

A beginner-friendly machine learning project exploring whether a song can be classified as a hit based on its audio characteristics.

![Python](https://img.shields.io/badge/Python-3.9%2B-pink)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-pink)
![ML](https://img.shields.io/badge/ML-Classification-pink)

## Project Overview

This project walks through a basic supervised machine learning classification workflow, from exploring raw data to making predictions on new observations.

Two classification models are trained and compared:

- **Logistic Regression** — estimates the probability of a song belonging to a particular class.
- **Random Forest** — combines multiple decision trees to make classification predictions.

## Dataset

[Spotify Hit Predictor Dataset (1960–2019)](https://www.kaggle.com/datasets/theoverman/the-spotify-hit-predictor-dataset)

The dataset contains historical song information and audio characteristics. It is downloaded directly from Kaggle within the notebook.

### Input Features

| Feature | Description |
|---|---|
| Danceability | Suitability of a track for dancing |
| Energy | Perceived intensity and activity |
| Loudness | Overall loudness in decibels |
| Speechiness | Presence of spoken words |
| Acousticness | Confidence that a track is acoustic |
| Instrumentalness | Likelihood of having no vocals |
| Liveness | Likelihood of a live audience |
| Valence | Musical positivity |
| Tempo | Estimated beats per minute |
| Duration | Track duration in milliseconds |

### Target Variable

This is a binary classification problem:

- `0` — Non-hit
- `1` — Hit

## Machine Learning Workflow

### 1. Import Libraries

- Pandas and NumPy for data manipulation
- Matplotlib and Seaborn for data visualization
- Scikit-learn for machine learning

### 2. Exploratory Data Analysis and Data Cleaning

- Explore the dataset structure
- Examine descriptive statistics
- Check for missing values
- Remove duplicate tracks
- Analyze the target distribution
- Visualize feature correlations

### 3. Preparing Data for Modeling

- Define input features (X) and target variable (y)
- Split the dataset into 80% training and 20% testing data
- Standardize numerical features for Logistic Regression
- Preserve class proportions using stratified sampling

### 4. Model Training

Train two supervised machine learning models:

- Logistic Regression
- Random Forest with 200 decision trees

### 5. Model Evaluation

Compare model performance on unseen test data using:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

A majority-class baseline is also included to provide a reference point for model performance.

Run the notebook to reproduce the evaluation results.

### 6. Feature Importance

Explore which audio characteristics contribute most to the Random Forest model's predictions.

### 7. Making Predictions

Use the trained Logistic Regression model to predict the class and estimated hit probability of a hypothetical new song.

## Repository Structure

```text
spotify-hit-prediction/
├── Spotify_Hit_Prediction.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Getting Started

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/spotify-hit-prediction.git
cd spotify-hit-prediction
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook Spotify_Hit_Prediction.ipynb
```

Run the notebook cells sequentially.

An internet connection is required to download the dataset. If the automatic Kaggle download fails, download the dataset manually using the link provided above and update the data-loading cell.

## What You Will Learn

- How to approach a binary classification problem
- How to explore and prepare real-world data
- How to prevent data leakage during preprocessing
- How to train machine learning classification models
- How to evaluate and compare model performance
- How to interpret feature importance
- How to generate predictions on new observations

## Project Limitations

Song popularity is influenced by many factors beyond audio characteristics, including artist recognition, marketing, playlist placement, and listener preferences.

This project is intended for educational purposes and demonstrates a basic machine learning classification workflow rather than a production-ready hit forecasting system.

A random train-test split measures classification performance on held-out historical data, not the ability to predict future commercial success.

Feature importance indicates predictive contribution, not causation.
