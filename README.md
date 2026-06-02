# Flight Delay Severity Prediction

A machine learning project that predicts flight delay severity using flight information available before departure.

## Overview

This project uses U.S. domestic flight delay data to classify arrival delay severity into multiple categories. Instead of predicting the exact number of delay minutes, the problem is framed as a multi-class classification task.

The goal is to predict whether a flight will fall into categories such as no delay, minor delay, moderate delay, or significant delay using only pre-departure information.

## Dataset

The dataset comes from U.S. airline on-time performance data and includes flight information such as:

- Month
- Day of month
- Day of week
- Scheduled departure time
- Carrier
- Origin airport
- Destination airport
- Distance
- Arrival delay

The project uses a 100,000-row subset of the delayed flights dataset.

## Problem Statement

Given flight data available before departure, build a model that predicts the severity of the arrival delay.

This can help travelers, airlines, and airport operations teams better understand delay risk before a flight arrives.

## Features Used

The model uses pre-departure features such as:

- Date information
- Scheduled departure time
- Airline carrier
- Origin airport
- Destination airport
- Flight distance

Categorical features are converted using dummy variables before training.

## Target Variable

Arrival delay is grouped into severity categories:

- No delay / very minor delay
- Minor delay
- Moderate delay
- Significant delay

This transforms the problem into a multi-class classification task.

## Models Tested

The project compares multiple machine learning approaches:

- Baseline model
- K-Nearest Neighbors
- Decision Tree Classifier

## Results

The Decision Tree model performed better than the baseline model.

The baseline accuracy was approximately 28.8%, while the Decision Tree achieved approximately 34% test accuracy.

Although the accuracy is modest, the model improves over simple guessing and shows that pre-departure flight details contain useful information for estimating delay severity.

## Tools Used

- Python
- pandas
- NumPy
- scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Key Skills Demonstrated

- Data cleaning
- Feature engineering
- Multi-class classification
- Model comparison
- Cross-validation
- Confusion matrix analysis
- Machine learning evaluation
- Data visualization

## Future Improvements

Potential improvements include:

- Adding weather data
- Adding airport congestion data
- Testing Random Forest or Gradient Boosting models
- Improving class balance
- Creating an interactive delay prediction app
- Deploying a simple web demo


The full notebook is available in this repository:

`Flight_Delay_Prediction.ipynb`
