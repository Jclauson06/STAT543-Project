# STAT543-Project
Hotel Booking Cancellation Project

# STAT 796 – Categorical Data Analysis Graduate Project

# Predicting Hotel Booking Cancellations

## Executive Summary

This project investigates whether hotel booking cancellations can be predicted using reservation and customer information from two hotels in Portugal. The analysis examines factors associated with cancellations, including booking lead time, hotel type, deposit type, customer characteristics, and reservation details. Logistic regression models are developed and compared to evaluate their ability to identify bookings that are likely to be canceled, including an approach that addresses class imbalance. The goal is to identify meaningful cancellation patterns and provide practical insights that could help hotels reduce uncertainty, improve reservation management, and make better business decisions.

**[View the Full Analysis Report (HTML)](analysis.html)**

## Project Overview

Hotel booking cancellations can create uncertainty for hotels by affecting expected occupancy, revenue, and staffing decisions. When reservations are canceled, hotels may have limited time to fill the available rooms with other guests.

The purpose of this project is to analyze hotel booking data and develop statistical models that predict whether a reservation will be canceled. In addition to evaluating predictive performance, the analysis examines which booking characteristics are associated with cancellation risk and how these findings may inform hotel reservation management.

The primary research question is:

**Can hotel booking information be used to accurately predict whether a reservation will be canceled?**

## Data Description

This project uses the Hotel Booking Demand dataset from Antonio, de Almeida, and Nunes (2019).

**Data source:** [Hotel Booking Demand Dataset](https://raw.githubusercontent.com/rfordatascience/tidytuesday/master/data/2020/2020-02-11/hotels.csv)

The dataset contains approximately 119,000 hotel bookings from two hotels in Portugal:

- Resort Hotel (H1)
- City Hotel (H2)

The bookings have arrival dates between July 2015 and August 2017. Each observation represents one hotel reservation.

The response variable is `is_canceled`:

- `0` = Booking was not canceled.
- `1` = Booking was canceled.

Potential predictors include booking lead time, hotel type, arrival information, length of stay, customer history, market segment, deposit type, average daily rate, and special requests.

To prevent data leakage, `reservation_status` and `reservation_status_date` are excluded from the predictive models because they directly reveal the booking outcome.

## Statistical Methods

The analysis includes the following procedures:

1. Data cleaning and preparation.
2. Exploratory data analysis to identify patterns in hotel booking cancellations.
3. Feature engineering to create additional variables, including total nights and total guests.
4. Logistic regression to predict booking cancellation.
5. An 80/20 training and testing split to evaluate predictive performance.
6. Downsampling to investigate the effect of class imbalance on model performance.
7. Model evaluation using accuracy, sensitivity, specificity, precision, and ROC-AUC.
8. Interpretation of important predictors and discussion of practical business implications.

## Repository Contents

The repository contains the following project files:

```text
hotel-booking-cancellation/
│
├── README.md
├── analysis.Rmd
├── analysis.html
├── download_data.R
└── data/
    └── hotels.csv
```

- `README.md`: Project overview and executive summary.
- `analysis.Rmd`: R Markdown source file containing the analysis and code.
- `analysis.html`: Rendered HTML report containing the statistical analysis, results, and visualizations.
- `download_data.R`: Script for retrieving the original dataset.
- `data/hotels.csv`: Hotel Booking Demand dataset used in the analysis, if included.

## Reproducibility

The analysis was conducted using R and R Markdown. To reproduce the project:

1. Clone or download this repository.
2. Open the project folder in RStudio.
3. Run `download_data.R` to retrieve the dataset if it is not already included.
4. Open `analysis.Rmd`.
5. Knit the R Markdown file to HTML to reproduce the report.

The analysis uses R packages including:

- `tidyverse`
- `readr`
- `ggplot2`
- `patchwork`
- `tidymodels`
- `themis`
- `broom`

Install any missing packages using `install.packages("package_name")`.

## References

Antonio, N., de Almeida, A., & Nunes, L. (2019). Hotel booking demand datasets. *Data in Brief, 22*, 41–49. https://doi.org/10.1016/j.dib.2018.11.126

Sanchez-Rebull, M. V., et al. (2018). Predicting hotel booking cancellations to decrease uncertainty and increase revenue. *Tourism & Management Studies, 13*(2), 25–39.
