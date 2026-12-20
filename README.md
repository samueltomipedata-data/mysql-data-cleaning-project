## MySQL Data Cleaning Project
### Overview
This project uses a layoffs dataset to practise data cleaning with MySQL. The goal is to prepare the data for further analysis by identifying duplicate records, standardizing inconsistent values, handling missing information, and removing records that do not contain useful layoff figures.
Tools and SQL concepts
- MySQL
- Staging tables
- Common table expressions (CTEs)
- ROW_NUMBER() and window functions
- TRIM() and pattern matching with LIKE
- UPDATE, DELETE, and ALTER TABLE
- JOIN
- Date conversion with STR_TO_DATE()
- NULL and blank-value checks
Cleaning steps represented in the SQL script
1. Create staging tables so the original table is not directly modified.
2. Identify duplicate records using ROW_NUMBER() over selected columns.
3. Populate a second staging table with row numbers and remove duplicate rows.
4. Standardize company names, industry labels, and country values.
5. Convert date strings to a MySQL DATE column.
6. Identify blank and NULL industry values and fill some missing industry values by matching records from the same company.
7. Remove records where both total_laid_off and percentage_laid_off are NULL.
8. Remove the helper row_num column.
Learning note
This project was completed as part of a guided learning journey. Some queries were adapted from a tutor's instruction, while others were written during independent practice. The purpose was to understand and practise the SQL techniques used in a data-cleaning workflow.
Files
- Data_Cleaning_Project.sql — SQL statements used for the cleaning workflow.
Notes
- The dataset itself is not included in this repository. Add the dataset's original source and attribution here before redistributing or sharing the data.
- Review the SQL script against your local MySQL version and dataset schema before running it. The script is a learning project and should be tested on a copy of the data.
