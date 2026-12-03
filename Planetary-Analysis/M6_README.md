🪐 Planetary Weather Data Analysis

Identifying a mystery planet through rover weather data

Can weather readings alone reveal which planet a rover is exploring?

This project analyzes 1,894 days of weather data from a planetary rover using Python. The planet's name was not given, so the goal was to inspect, clean and analyze the data, then use the patterns to identify it.

🔎 Explore the Project

💻 Explore the Jupyter Notebook

View the Python code, charts and analysis directly on GitHub.

💡 Key Findings
Extremely cold: average minimum temperatures range from about -68°C (Month 8) to about -83°C (Month 3).

Very thin atmosphere: average pressure stays between about 745 and 913 Pa, far below Earth's roughly 101,000 Pa.

Clear seasons: temperature and pressure rise and fall in a repeating yearly cycle.

A year lasts about 687 Earth days, based on the peaks in the daily charts.

The planet is Mars: a 687-day year, cold temperatures and a thin atmosphere all match.

🧹 Data Cleaning

Dropped wind_speed, which was entirely empty

Dropped atmo_opacity, which was almost always "Sunny"

Found 27 missing values each in min_temp, max_temp and pressure

🛠️ Tools Used
Python
Pandas
Plotly
Jupyter Notebook

📁 Repository Contents
M6_Planetary_Weather_Data_Analysis.ipynb — Complete Python analysis

planet_weather.csv — Rover weather dataset

README.md — Project overview

📊 About the Data

The dataset covers 1,894 daily rover records. Each record includes the Earth date, planetary day (sol), solar longitude, month, minimum and maximum temperature (°C) and atmospheric pressure (Pa).
