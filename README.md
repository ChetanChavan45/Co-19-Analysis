🌍 Global COVID-19 Data Analysis
📌 Project Overview

This project focuses on analyzing global COVID-19 data to understand country-wise and WHO region-wise trends.
The analysis highlights confirmed cases, active cases, weekly growth, death rates, and recovery performance using Python data analysis and visualization techniques.

The goal of this project is to extract meaningful insights from real-world data and present them using clear visualizations.

🎯 Objectives

Analyze global COVID-19 confirmed, active, recovered, and death cases

Identify the most affected countries

Compare weekly growth in cases

Perform WHO region-wise comparison

Visualize trends using bar plots and count plots

📂 Dataset Information

Dataset Name: country_wise_latest.csv

Description: Country-wise COVID-19 statistics including confirmed cases, deaths, recoveries, active cases, and weekly changes.

Rows: 187 countries

Key Columns:

Country/Region

Confirmed

Deaths

Recovered

Active

New cases

New deaths

New recovered

Confirmed last week

1 week change

Deaths / 100 Cases

Recovered / 100 Cases

WHO Region

🛠️ Tools & Technologies Used

Python

Pandas – Data manipulation and analysis

Matplotlib – Plot rendering

Seaborn – Bar plots and count plots

⚠️ Only bar plots and count plots are used for visualization, as per project constraints.

📊 Analysis & Visualizations

The following analyses were performed:

🔹 Country-wise Analysis

Total number of countries in the dataset

Country with highest confirmed cases

Top 10 countries by confirmed cases

Top 10 countries by active cases

🔹 Weekly Trend Analysis

Countries with the highest weekly increase in cases

Identification of worsening COVID-19 situations

🔹 Death & Recovery Analysis

Countries with death rate greater than 5%

Countries with recovery rate above 80%

🔹 WHO Region-wise Analysis

Number of countries per WHO region (count plot)

Total confirmed cases by WHO region

Active cases by WHO region

Average recovery rate by WHO region

All insights are visualized using Seaborn bar plots and count plots for clear comparison.

📈 Key Insights

The Americas region has the highest confirmed and active cases

United States of America is the most affected country

Some countries show high death rates, indicating critical conditions

South-East Asia demonstrates strong recovery performance

Weekly growth analysis helps identify regions where the situation worsened

📁 Project Structure
COVID19_ANALYSIS_PROJECT/
│
├── data/
│   └── country_wise_latest.csv
│
├── Co_19.ipynb
│
└── README.md

▶️ How to Run the Project

Clone the repository

Open Co_19.ipynb in Jupyter Notebook or VS Code

Ensure required libraries are installed:

pip install pandas matplotlib seaborn


Run the notebook cells step by step

🧠 What I Learned

Real-world data cleaning and analysis

Country-wise and region-wise comparison techniques

Using bar plots and count plots effectively

Translating raw data into meaningful insights

🎤 Interview Ready Summary

“In this project, I analyzed global COVID-19 data using Python and Pandas. I performed country-wise and WHO region-wise analysis and visualized trends using Seaborn bar plots and count plots to identify high-risk regions, recovery performance, and weekly growth patterns.”

📌 Author

[Chetan Chavan]
Data Analyst | Python | Pandas | Data Visualization
