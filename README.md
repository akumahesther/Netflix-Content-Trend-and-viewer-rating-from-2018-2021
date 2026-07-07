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




# Key Insights

- Content Production Peaked in 2019
Netflix released 848 titles in 2019, the highest among the years analyzed (2018–2021).
Content production declined slightly in 2020 and 2021, likely reflecting industry disruptions during that period.

- Movies Dominated the Catalog
Out of 3,185 titles:
Movies: 1,967 (61.8%)
Shows: 1,218 (38.2%)
This indicates that movies formed the majority of Netflix's content library during the study period.

- Drama Was the Most Produced Genre
Drama had 760 titles, making it the most frequently produced genre.
This suggests Netflix heavily invested in drama to meet broad audience demand.

- Documentary Received the Highest Viewer Ratings
Documentary achieved the highest average IMDb rating of 6.98, outperforming all other genres.
Although documentaries were not the most produced genre, they delivered the highest audience satisfaction.

- TV Shows Were Rated Higher Than Movies
Average IMDb scores:
Shows: 6.85
Movies: 6.17
This indicates viewers generally rated Netflix shows more favorably than movies.

- More Content Does Not Mean Better Ratings
   
- The correlation between the number of titles produced and IMDb scores was 0.023, indicating virtually no relationship.
Producing more content alone does not improve quality or audience ratings.

- Viewer Votes Had Only a Weak Positive Relationship with Ratings
The correlation between IMDb votes and IMDb scores was 0.31.
Higher-rated titles tend to receive more votes, but popularity alone is not a strong predictor of quality.



# Recommendations
- Prioritize High-Quality Content Over High Volume
Since there is almost no relationship (r = 0.023) between production volume and ratings, Netflix should focus on producing fewer, higher-quality titles instead of increasing content quantity.

- Invest More in Documentaries
Documentaries achieved the highest average IMDb rating (6.98). Increasing investment in this genre could improve audience satisfaction and strengthen Netflix's reputation for quality content.

- Continue Expanding High-Performing TV Shows
Because TV shows consistently received higher ratings (6.85) than movies (6.17), Netflix should continue investing in original series and multi-season productions.

- Maintain Drama While Diversifying the Content Portfolio
Although Drama is the most produced genre (760 titles), Netflix should continue supporting it while also increasing production in other highly rated genres to meet diverse audience preferences.

- Use Audience Ratings to Guide Content Strategy
Regularly monitor IMDb ratings and viewer feedback to identify successful genres and formats. Data-driven decisions can help allocate production budgets more effectively.

- Investigate the Decline in Content Releases After 2019
Since releases dropped after the 2019 peak, Netflix should assess whether the decline resulted from production disruptions, strategic changes, or shifting consumer demand, and adjust future planning accordingly.
