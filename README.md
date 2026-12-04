# Sales Data Engineering Pipeline
Sales data was extracted and transformed to remove duplicate records and missing values, then loaded into both Microsoft SQL Server and PostgreSQL using Python.

## Data Engineering Procedure

I used Python to build a data pipeline that extracts data, transforms and validates it, reconciles the results, and loads the processed data into SQL Server and PostgreSQL.

1. Extract data [Sale_data.xlsx](https://github.com/Bempahdinho/Sales-Analysis/blob/main/CashApp_Report.csv) from the source system using Python and review its structure and schema.

2. Transform the data by cleaning and standardizing values, correcting data types, handling missing values, and applying the required business rules.

3. Validate the data by checking required fields, formats, duplicates, allowed values, and other quality rules.

4. Reconcile the data by comparing record counts and relevant totals before and after transformation to identify missing or inconsistent records.

5.  Load the data into SQL Server, [Sales_Data_loaded_to_MS_SQL_Sever](https://github.com/Bempahdinho/Sales-Analysis/blob/main/Sales_Data_loaded_to_MS_SQL_Sever.png) and PostgreSQL, [Sales_Data_loaded_to_PostgreSQL.png](https://github.com/Bempahdinho/Sales-Data-Engineering-Pipeline/blob/main/Sales_Data_loaded_to_PostgreSQL.png), the destination databases.

6. Verify the load by checking the destination tables and comparing loaded records with the validated data.

7. Log the process and capture errors so issues can be investigated and the pipeline rerun if needed.
