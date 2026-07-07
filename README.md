## Data Cleaning Methodology

- Inspect the Raw Dataset
Loaded the raw dataset into Excel.
Reviewed the structure, column names, data types, and record count.
Identified missing values, duplicates, formatting issues, and irrelevant records.
- Remove Irrelevant Records
Filtered the dataset to retain only records relevant to the analysis.
Removed 2,621 out of 5,806 rows representing years 1945–2017 and 2022, leaving only the required analysis period.
- Insight: Removing unnecessary records reduced dataset size by about 45%, making the analysis more focused and efficient.
- Standardize Column Headers
Converted all column headers from lowercase to uppercase using the UPPER() function.
Replaced formulas with values for consistency.
- Insight: Standardized headers improve readability and reduce errors when referencing fields during analysis.
  
- Correct Data Types
Changed each column to the appropriate data type:
Text for IDs and titles
Number for runtime, IMDb score, votes, and release year
- Insight: Correct data types ensure accurate calculations, sorting, filtering, and pivot table creation.

- Clean Corrupted Titles
Identified movie/show titles containing unreadable or corrupted characters.
Used the title ID along with online sources to verify and manually replace incorrect titles.
- Insight: Restoring corrupted text preserved data integrity and ensured meaningful visualizations and reports.
  
- Investigate Duplicate Records
Found 109 duplicate titles.
Determined these entries had different IDs or attributes (genre, runtime, IMDb score, country, etc.).
Retained them because they represented different versions rather than true duplicates.
- Insight: Approximately 3.42% of the dataset contained repeated titles, but they reflected legitimate variations rather than duplicate records.
  
- Standardize Text Values
Converted values in the Type column from uppercase to Proper Case using the PROPER() function.
Ensured consistent naming across categorical variables.
- Insight: Consistent categorical values improve grouping accuracy in pivot tables and dashboards.

  
## Insights Data Cleaning Process
Nearly half (45%) of the original dataset was irrelevant to the project's scope and was removed.
Data consistency improved significantly through standardized headers, text formatting, and corrected data types.
Duplicate records required investigation rather than deletion, highlighting the importance of understanding the context before removing duplicates.
Manual validation was necessary for corrupted titles, demonstrating that some data quality issues cannot be solved through automation alone.
The cleaned dataset became analysis-ready, enabling accurate descriptive statistics, pivot tables, dashboards, and visualizations.
