# Planetary Weather Data Analysis
 
### Identifying a mystery planet through rover weather data
 
Can weather readings alone reveal which planet a rover is exploring?
 
This project analyzes 1,894 days of weather data collected by a planetary rover. The planet's name was not given, so the goal was to inspect, clean, and analyze the data, then use the patterns to figure out which planet it came from.
 
---
 
## Questions Explored
 
1. How do temperature and atmospheric pressure change from month to month?
2. How many Earth days long is one year on this planet?
3. Which planet in our solar system is the data from?
 
---
 
## Explore the Project
 
- **[Jupyter Notebook](M6_Planetary_Weather_Data_Analysis.ipynb):** the complete analysis with code and charts
- **[Dataset](planet_weather.csv):** the rover weather data used in the analysis
 
---
 
## Key Findings
 
- **Coldest month:** Month 3, about -83°C average minimum temperature
- **Warmest month:** Month 8, about -68°C average minimum temperature
- **Thin atmosphere:** pressure stays between about 745 and 913 Pa, less than 1% of Earth's
- **Clear seasons:** temperature and pressure rise and fall in a repeating yearly cycle
- **Length of one year:** about 687 Earth days
- **Planet identity:** Mars, since a 687-day year, cold temperatures, and a thin atmosphere all match
 
---
 
## Tools and Skills
 
- **Python:** data cleaning and analysis with Pandas
- **Plotly:** bar and line charts of temperature and pressure
- **Jupyter Notebook:** documenting the code and analysis step by step
 
---
 
## My Process
 
1. **Inspect:** checked the shape, data types, and missing values
2. **Clean:** dropped `wind_speed` (entirely empty) and `atmo_opacity` (almost always "Sunny"), and noted 27 missing values each in `min_temp`, `max_temp`, and `pressure`
3. **Analyze:** grouped the data by month to find average temperature and pressure
4. **Visualize:** built bar charts by month and line charts over time
5. **Communicate:** used the yearly cycle to estimate the length of a year and identify the planet
 
---
 
## Project Files
 
- `M6_README.md`: project overview, questions explored, and key findings
- `M6_Planetary_Weather_Data_Analysis.ipynb`: the complete analysis with code
- `planet_weather.csv`: the dataset used in the analysis
 
---
 
## About the Data
 
The dataset contains 1,894 daily rover records. Each record includes the Earth date, planetary day (sol), solar longitude, month, minimum and maximum temperature (°C), and atmospheric pressure (Pa).
 
---
 
[Back to the Data Analysis Portfolio](../)
 
