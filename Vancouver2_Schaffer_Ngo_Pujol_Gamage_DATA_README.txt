Greenhouse Gas Emissions and Temperature

Data Sources:

This project uses two datasets: the EPA’s Inventory of U.S. Greenhouse Gas Emissions and Sinks and NASA’s GISTEMP temperature data. The EPA data shows greenhouse gas emissions and sinks, while NASA provides global temperature anomaly data. Our goal is to compare changes in greenhouse gas emissions with changes in global temperatures over time.

	•	EPA: https://www.epa.gov/ghgemissions/inventory-us-greenhouse-gas-emissions-and-sinks-1990-2022
	•	NASA: https://data.giss.nasa.gov/gistemp/

Data Cleaning and Joining:

The EPA data was cleaned by removing notes and extra rows, renaming columns, and changing the years and emission values into numbers. The data was also reorganized so each year could be matched with NASA’s data. The NASA data was cleaned by converting values to numbers, removing missing or invalid values, and keeping only the annual average temperature column (J-D). Both datasets were limited to 1990–2014.
The datasets were joined using an inner join on Year because both contain year information. The final dataset, “joined_emissions_temp.csv”, covers 25 years from 1990 to 2014 and is used to compare emissions with temperature changes.

Storage:

The original CSV files are kept as source data, and the cleaned dataset is saved as “joined_emissions_temp.csv”. The data dictionary and data flow diagram are stored in the project’s Documentation folder on GitHub.
