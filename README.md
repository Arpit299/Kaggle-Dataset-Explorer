# California Housing Market Exploration

This project provides an exploratory data analysis (EDA) of the California Housing dataset, focusing on identifying key trends in housing prices relative to location, demographics, and income levels.

## Project Overview
The goal of this analysis is to visualize and understand the factors that influence housing prices in California. Using Python libraries like `pandas`, `seaborn`, and `matplotlib`, we explore the relationships between geographic location, population density, and median house values.

## Dataset Description
The dataset used is the `california_housing_train.csv` (typically provided in Google Colab samples), which contains information from the 1990 California census.

### Key Features:
- **Longitude/Latitude:** Geographic coordinates.
- **Housing Median Age:** Median age of houses in a block.
- **Total Rooms/Bedrooms:** Aggregated room counts per block.
- **Population/Households:** Population and number of households per block.
- **Median Income:** Median income for households within a block of houses (measured in tens of thousands of US Dollars).
- **Median House Value:** Median house value for households within a block (Target variable).

## Visualizations and Insights

### 1. Distribution of House Values
We analyzed the distribution of `median_house_value`, which reveals a significant peak at the $500,000 cap, suggesting a right-censored dataset.

### 2. Geographic Distribution
The scatter plot of coordinates shows a clear concentration of high-value homes along the California coastline and in major metropolitan hubs (San Francisco, Los Angeles).

### 3. Correlation Analysis
The heatmap reveals a strong positive correlation between `median_income` and `median_house_value`, identifying income as a primary predictor of home prices.

## Requirements
- Python 3.x
- Pandas
- Seaborn
- Matplotlib
