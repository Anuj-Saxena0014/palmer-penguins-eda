
# Palmer Penguins EDA

## Overview

This project performs Exploratory Data Analysis (EDA) on the Palmer Penguins dataset. The goal is to understand the dataset, handle missing values, analyze feature distributions, detect outliers, and identify relationships between variables.

## Dataset

The Palmer Penguins dataset contains measurements for different penguin species, including:

* Species
* Island
* Culmen Length (mm)
* Culmen Depth (mm)
* Flipper Length (mm)
* Body Mass (g)
* Sex

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Google Colab

## EDA Steps Performed

### 1. Data Understanding

* Examined dataset structure using `head()`, `info()`, and `describe()`.

### 2. Data Cleaning

* Renamed columns for better readability.
* Identified missing values.
* Filled numerical missing values using median.
* Filled categorical missing values using mode.

### 3. Distribution Analysis

* Created histograms to understand the distribution of numerical features.
* Observed that flipper length shows a bimodal distribution.

### 4. Outlier Analysis

* Used boxplots to detect potential outliers.
* No significant outliers were observed in body mass.

### 5. Correlation Analysis

* Generated a correlation heatmap.
* Found a strong positive correlation (0.87) between flipper length and body mass.

## Key Insights

* Penguins with longer flippers tend to have higher body mass.
* Flipper length exhibits a bimodal distribution, indicating multiple species groups.
* Culmen depth shows moderate negative correlation with flipper length and body mass.
* The dataset contains well-distributed numerical features with minimal missing data.

## Repository Structure

├── Penguin_EDA.ipynb
├── README.md

## Author

Anuj Kumar Saxena
B.Tech Computer Science Student

