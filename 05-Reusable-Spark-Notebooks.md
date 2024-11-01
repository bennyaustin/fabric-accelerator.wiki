This accelerator comes with pre-built Spark Notebooks that can be called from data factor pipelines with minimal configuration updates. Our overarching design principle is to write resuable code for data pattersn that are reapeatable. Examples of thsi could be upserts, Type 2 SCD, replacing empty values with defaults, time zone conversions 

# 1. CommonTransforms
CommonTransforms is a Python class that uses PySpark to apply common transformations to a Spark dataframe. PySpark has built in capabilities to cleanse and enrich data at column level. This library extends PySpark capability from column to the dataframe scope. As a result, common actvities like trim and repacling empty with default values can be performed witha single function call for the dataframe instead of calling multiple functions for each column. It is adapted from https://github.com/bennyaustin/pyspark-utils/blob/main/CommonTransforms/README.md.

Supported functions at dataframe scope
* trim - Removes leading and trailing spaces from all string columns in the dataframe
* replaceNull - Replace null values in dataframe with a default value. The default value is applied to all columns or a subset of columns passed as a list. The default value could be numeric, string, date, timestamp, boolean or dictionary object. When dictionary object is passed, custom default values can be applied to specified columns. The default value is only applied to the columns of same data type. For e.g. if the default value is a string only the string columns which are null are replaced and the numeric columns are untouched.
* deDuplicate - Delete duplicate records from dataframe with option to consider a subset of key columns.
* utc_to_local - Convert all or a subset of timestamp columns from UTC to timestamp in local timezone
* local_to_utc - Convert all or a subset of timestamp columns from local timezone to UTC
* changeTimezone - Converts all or selected timestamps in dataframe from one timezone to another.
* dropSysColumns - Drop columns that are either system or non-business from dataframe
* addChecksumCol - Create a checksum column using all columns of the dataframe
* julian_to_calendar - Converts a 5-digit or 7-digit Julian date to a calendar date
* addLitCols - Add a set of literal value columns to dataframe passed as dictionary parameter. For e.g adding audit columns to a dataframe


# 2. DeltaLakeFunctions 
DeltaLakeFunctions is a collection of functions for common Lakehouse tasks like reading, writing and upserting data to Lakehouse table.
Supported functions
* readFile - Reads a data file from OneLake and returns as spark dataframe
* insertDelta - Inserts a dataframe to Lakehouse table as append or overwrite. Creates a table with the schema of dataframe if the table doesn't already exist
* upsertDelta - Inserts/Updates a dataframe to Lakehousetable. Inserts record if they don't exist, updates existing if the version is newer than existing
* optimizeDelta - implements the compaction of small files for Lakehouse Tables and removes unused files beyond default retention period


# 3. entra-functions
entra-functions is a collection of functions for common Entra tasks like getting bearer token.
Supported functions 
* getBearerToken - returns a bearer token for a service principal Entra authentication

# 4. Optimize Delta Lake Tables
This notebook iterates through all tables in lakehouse and run OPTIMIZE and VACCUM commands. Recommended to schedule this notebook weekly to keep your lakhouses healthy and performing at their best by addressing the problem of small files and removing unused historical versions.

# 5. L1Transform-Generic-Fabric
This notebook is an example of typical  Level 1 Transformation. 
* It calls functions from commonTransforms notebook to cleanse, enrich and curate the raw data from brone layer of OneLake
* Thens call functions from DeltaLakeFunctions notebook to Insert, Update or Upsert data to Lakehouse in Silver layer of OneLake.
* Return the number of rows impacted back to the calling Pipeline
