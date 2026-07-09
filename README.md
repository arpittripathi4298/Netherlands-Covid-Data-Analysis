# Netherlands COVID-19 Data Analysis

This project processes and analyzes COVID-19 data specific to the Netherlands, derived from a larger European COVID-19 dataset.

## Project Overview
The analysis performs the following steps:
1.  **Data Loading**: Reads the European COVID-19 dataset from a CSV file.
2.  **Filtering**: Isolates data records where the administrative area is the 'Netherlands'.
3.  **Data Cleaning**: 
    - Converts date strings into datetime objects for chronological analysis.
    - Fills missing values in key columns (`confirmed`, `deaths`, `recovered`, `vaccines`, `people_fully_vaccinated`) with 0.
4.  **Summary Statistics**: Generates descriptive statistics for the cleaned Netherlands dataset.
5.  **Visualization**: Creates a line plot using Seaborn to visualize the trend of confirmed cases and deaths over time.
6.  **Export**: Saves the processed and cleaned data to an Excel file (`Netherlands_Covid_Data.xlsx`) for further use.

## Dependencies
The project utilizes the following Python libraries:
- `pandas`: For data manipulation and analysis.
- `matplotlib`: For creating static visualizations.
- `seaborn`: For enhanced statistical data visualization.

## Setup
To run the analysis:
1. Ensure the required libraries are installed (`pip install pandas matplotlib seaborn`).
2. Update the file path in the Jupyter notebook (`Netherlands_Covid_Data_Cleaning.ipynb`) to point to the correct location of `Europe_Covid_Data.csv` on your machine.
3. Run the notebook cells sequentially.

## Output
- The primary output is `Netherlands_Covid_Data.xlsx`, containing the cleaned data for the Netherlands.
- The visualization generated provides insights into the progression of confirmed cases and deaths from 2020 to 2022.
