# Cricket Player Performance Analysis

# Project Description
Cricket Player Performance Analysis is a data analysis project that explores batting records to understand and compare the performance of cricketers across different countries and career periods. Using Python and its data analysis and visualization libraries, the project cleans and prepares the cricket dataset, calculates career-related metrics, performs grouped statistical analysis, and presents key findings through charts. The analysis focuses on batting statistics such as runs, highest innings score, batting average, strike rate, centuries, half-centuries, fours, and sixes. It also examines career length and compares player performance across countries. The project demonstrates a practical data analytics workflow, from loading and preprocessing raw CSV data to generating meaningful insights and visualizations.

# Project Objectives
- Explore cricket batting statistics and player records.
- Clean missing values and prepare columns for analysis.
- Extract career start year, end year, and country from existing fields.
- Convert numeric-looking text fields into suitable numeric data types.
- Calculate each player's career length.
- Compare batting performance across players, countries, and career durations.
- Communicate findings through clear statistical summaries and visualizations.

# Technologies and Libraries
- Python – main programming language.
- Jupyter Notebook – interactive development and analysis environment.
- Pandas – data loading, cleaning, transformation, and analysis.
- NumPy – numerical operations.
- Matplotlib – chart creation and customization.
- Seaborn – statistical data visualization.

# Dataset
The notebook loads a CSV file named cricket-data.csv. Keep this file in the same directory as the Jupyter Notebook before running the analysis.

The dataset includes batting and career information such as:
- Player and country
- Career span / start year / end year
- Matches, innings, and not-out innings
- Total runs and highest innings score
- Batting average and strike rate
- Hundreds, fifties, and ducks
- Balls faced, fours, and sixes

Note: The notebook uses the column name Highest_Strike for the highest innings score. In this project, it represents the player's highest individual innings score, not batting strike rate.

# Analysis Workflow
1. Import libraries and load data – import NumPy, Pandas, Matplotlib, and Seaborn, then read the CSV file into a DataFrame.
2. Initial inspection – review the dataset and examine its columns, data types, and missing values.
3. Data cleaning – replace missing values in selected columns with zero and check for duplicate records.
4. Data transformation – split the career span into start and end years, extract the country from the player field, and remove formatting characters such as * and + from
5.selected statistical fields.
6. Data type conversion – convert the relevant year and batting-statistic columns to numeric types for calculations.
7. Feature creation – calculate Career_Length by subtracting Start_Date from End_Date.
8. Exploratory analysis – calculate average career length, average strike rate for players with careers longer than 10 years, the number of players who started before 1960, and each country's maximum highest innings score.
9. Visualization – create charts to explore strike-rate distribution, career length versus batting average by country, and the top 10 players by highest innings score.

# Key Questions Explored
- What is the average career length of the players in the dataset?
- What is the average batting strike rate among players whose careers lasted more than 10 years?
- How many players began their careers before 1960?
- What is the maximum highest innings score recorded for each country in the dataset?
- Which 10 players have the highest individual innings scores?
- How is batting strike rate distributed across the dataset?
- How does career length relate to batting average across countries?

# Findings from the Notebook
The current notebook produces the following results:

# Analysis	Result
Average career length	12.97 years
Average batting strike rate for careers longer than 10 years	47.80
Players who started before 1960	23

The country-wise highest-innings-score calculation and top-10 player ranking are also displayed in the notebook output.

# Visualizations
The notebook generates three main visualizations:
1. Distribution of Batting Strike Rate – a histogram with a KDE curve to show the distribution of batting strike rates.
2. Career Length vs Batting Average by Country – a scatter plot that compares career duration with batting average, using country to distinguish groups.
3. Top 10 Players by Highest Innings Score – a bar chart showing the ten highest individual innings scores in the dataset.

# How to Run the Project
1. Download or clone this project repository.
2. Place cricket-data.csv in the same folder as the notebook.
3. Install the required libraries:
   pip install numpy pandas matplotlib seaborn jupyter
4. Start Jupyter Notebook:
   jupyter notebook
5. Open cricket-player-performance-analysis.ipynb and run the cells from top to bottom.

# Project Structure
Cricket-Player-Performance-Analysis
cricket-player-performance-analysis.ipynb
cricket-data.csv
README.md

# Skills Demonstrated
- Data loading and inspection
- Data cleaning and preprocessing
- Handling missing and duplicate values
- String manipulation and data type conversion
- Feature engineering
- Exploratory Data Analysis (EDA)
- Grouping, aggregation, filtering, and sorting with Pandas
- Data visualization with Matplotlib and Seaborn
- Interpreting statistical results

# Author
Aniruddh Chougule
