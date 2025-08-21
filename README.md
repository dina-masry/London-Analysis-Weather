# London Weather Analysis: A Time Series Study 📈

This project is a time series analysis of London's weather data, focusing on practical data manipulation and visualization techniques using Python. The goal is to answer specific questions by preparing the data and creating clear, customized plots.

## Part 1: Data Preparation 🧹

The first step is to get the data ready for analysis. This involves:

- Loading the Data: Importing the weather data from a CSV file into a pandas DataFrame.

- Creating a Datetime Index: Converting the date column into a proper datetime format and setting it as the DataFrame's index. This is crucial for all time series operations.

- Filtering and Selecting Data: Keeping only the data from the year 2000 onward and selecting only the relevant features: precipitation, mean_temp, min_temp, max_temp, and snow_depth.

- Handling Missing Values: Imputing any empty values to ensure the data is complete. Interpolation is used for imputation.

## Part 2: Visualizing the Findings 📊

This part uses the prepared data to answer two key questions, each with its own visualization.

### Question 1: What month had the most precipitation between 2000 and 2010? 🌧️
To answer this, the precipitation data is resampled monthly using the sum of precipitation for each month. The resulting plot shows monthly precipitation totals, with a vertical line highlighting the month with the highest precipitation.

<img width="1486" height="357" alt="q1" src="https://github.com/user-attachments/assets/20dc51c1-8abf-4cb7-b9d6-eb2fb4012923" />


### Question 2: Which year between 2000 and 2020 had the coolest average temperature? 🥶
For this question, the mean_temp data is resampled yearly using the average temperature for each year. The plot displays the annual average temperatures, and a vertical line points to the year with the lowest average temperature.

<img width="1482" height="482" alt="q2" src="https://github.com/user-attachments/assets/d814bb73-2c8d-4df6-b06e-c4b9113a9312" />

