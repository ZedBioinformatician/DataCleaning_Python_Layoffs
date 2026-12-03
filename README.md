#Layoffs Data Cleaning Project

Project Overview
This project demonstrates a practical data-cleaning workflow using Python and Pandas. The goal is to inspect a real-world layoffs dataset, identify data-quality issues, apply cleaning operations, validate the resulting data, and export a cleaned CSV file.

This is a data-cleaning portfolio project. It is not intended to answer business or analytical questions or to build visualizations.
Files
File	Description
Layoffs.csv	Original source dataset; kept unchanged
Layoffs.ipynb	Jupyter Notebook containing the cleaning workflow
layoffs_cleaned.csv	Output produced by the notebook


Tools and Libraries
- Python
- Pandas
- Jupyter Notebook
Dataset
The source file contains company layoff records and the following nine columns:
- company
- location
- industry
- total_laid_off
- percentage_laid_off
- date
- stage
- country
- funds_raised_millions
The original dataset contains 2,361 rows and 9 columns.
Cleaning Steps Performed
1. Load the dataset and interpret missing-value markers
The CSV was loaded with Pandas. The following text values were interpreted as missing values:
- Empty strings and spaces
- NA and N/A
- NULL
- None
- Unknown
- nan
This makes missing-value checks more consistent.
2. Standardize industry labels
Several labels referring to the cryptocurrency industry were consolidated into one category:
Original value	Standardized value
Crypto	Crypto Currency
Crypto Currency	Crypto Currency
CryptoCurrency	Crypto Currency


This avoids treating spelling and spacing variations as separate industry categories.
3. Standardize column names
All column names were converted to uppercase for consistency. For example, company became COMPANY and total_laid_off became TOTAL_LAID_OFF.
4. Identify and remove duplicate rows
The notebook checked for exact duplicate rows and found 5 duplicates. These were removed using Pandas drop_duplicates().

The dataset therefore contained 2,356 rows after duplicate removal.
5. Convert data types
The notebook applied the following conversions:
- DATE was converted to a datetime type using pd.to_datetime() with invalid or unparseable values coerced to missing.
- COMPANY, INDUSTRY, LOCATION, and COUNTRY were converted to Pandas string types.
- TOTAL_LAID_OFF, PERCENTAGE_LAID_OFF, and FUNDS_RAISED_MILLIONS were converted to numeric types. Values that could not be converted were coerced to missing.
6. Inspect and correct selected industry values
The notebook inspected records for selected companies and filled missing industry values where a value was inferred from another record for the same company:
- Airbnb: missing industry set to Travel.
- Juul: missing industry set to Consumer.
The notebook also assigns Transportation to the industry field for the Carvana record at index 1595. That record already had Transportation as its industry, so this assignment does not change its value.

These are targeted corrections, not a general rule for filling every missing industry value.
7. Filter records with missing layoff figures
The notebook applies:
df.dropna(
    subset=["TOTAL_LAID_OFF", "PERCENTAGE_LAID_OFF"],
    inplace=True
)
This removes a row if either TOTAL_LAID_OFF or PERCENTAGE_LAID_OFF is missing. It is therefore a restrictive filtering step, not simply the removal of rows where both values are missing.

After this operation, the output contains 1,194 rows.

Important limitation: This filtering removes records that may still contain useful information in other columns or in one of the two layoff fields. It was the operation used to produce the current layoffs_cleaned.csv. For a reusable general-purpose cleaned dataset, consider retaining these records and filtering only in a separate analysis-specific DataFrame when both fields are required.
Output and Validation
The current exported dataset has:
- 1,194 rows
- 9 columns
- 0 exact duplicate rows
Missing values remaining in the exported file:
Column	Missing values
DATE	1
STAGE	184
FUNDS_RAISED_MILLIONS	103
All other columns	0


Missing values in STAGE and FUNDS_RAISED_MILLIONS were not filled with assumed values. The one missing date was also retained.

The notebook exports the result with:
df.to_csv("layoffs_cleaned.csv", index=False)
The index=False argument prevents the DataFrame index from being written as an extra CSV column.
Notes and Limitations
- The output is the result of the operations currently present in Layoffs.ipynb.
- The removal of rows missing either layoff measure substantially reduces the dataset from 2,356 rows after duplicate removal to 1,194 rows.
- Missing stage, funding, and date values remain in the output rather than being replaced with unsupported assumptions.
- Company-based industry corrections rely on the notebook's inspection of other records for those companies. They should be reviewed if the dataset is reused for a different purpose.
- No analytical conclusions are drawn in this project.
How to Reproduce
1. Place Layoffs.csv and Layoffs.ipynb in the same folder.
2. Open Layoffs.ipynb in Jupyter Notebook or JupyterLab.
3. Run the notebook cells in order.
4. The notebook will create layoffs_cleaned.csv in the working directory.
Project Status
The README describes the current notebook and current exported CSV. If the filtering strategy is changed, rerun the notebook and update the output row count and missing-value summary in this README.
