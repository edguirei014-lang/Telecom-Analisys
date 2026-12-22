# Telecom Analysis – Sprint 7

This repository contains the analysis carried out during Sprint 7 of the ConnectaTel case study.

## Objective

Evaluate the behavior of customers of ConnectaTel, a telecommunications company in Latin America, using data recorded up to 2024.

## Datasets Used

1. `plans.csv`: Catalog of plans with their prices and benefits.
2. `users_latam.csv`: Information about each user (personal data, plan, registration date, churn).
3. `usage.csv`: User activity: calls, messages, duration, and length.

## Analysis Stages

### 1. Initial Loading and Exploration

The three datasets were loaded with `pandas`, and the structure of each file was reviewed using:

- `.head()`
- `.shape`
- `.info()`

This helped identify columns, data types, number of records, and potential initial issues.

### 2. Identifying Data Quality Issues

Null values, sentinel values, and inconsistent data were reviewed.

New metrics were created:

- `cant_mensajes`: total number of messages
- `cant_llamadas`: total number of calls
- `cant_minutos_llamada`: total call minutes

This table was then joined with `users_latam.csv` to create a `user_profile` table.

### 5. Distribution Visualization and Outlier Detection

Histograms and boxplots were created to examine the data and check for outliers.

The IQR method was also used to detect atypical values.

### 6. Customer Segmentation

Two main segmentations were created: by usage and by age.

Most users fall into the Adult group, followed by Senior and Young.

### 7. Executive Insights

Business conclusions and recommendations were written.

## 📂 Repository Contents

- `notebooks/Sprint 7- Connectatel Data Analisys.ipynb`
  → Main notebook with data cleaning, EDA, distributions, outliers, and conclusions.

## ▶ How to Open the Notebook on GitHub

1. Open the `.ipynb` file on GitHub
2. Click **Open in Colab**

## 📘 How to Reproduce the Analysis

1. Open `notebooks/Sprint 7- Connectatel Data Analisys.ipynb`
2. Run the cells in order
3. The notebook automatically loads the dataset from `/data/` or from a public link (as applicable)

## 🧠 Analysis Goals

- Identify data quality issues
- Build a reproducible cleaning pipeline
- Analyze behaviors, distributions, and outliers
- Generate insights for EverPeak's Strategy and Integration team
