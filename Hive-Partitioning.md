## Before Hive Partitioning

Our initial file structure for the data on AWS S3 was a simple one. We stored data in the following manner:

```
├── Database 1
    ├── Table 1
        ├── Parquet File 1
        ├── Parquet File 2
        ├── .
        └── .
    ├── Table 2
        ├── Parquet File 1
        ├── Parquet File 2
        ├── .
        └── .
    ├── .
    └── .
├── Database 2
    ├── Table 1
        ├── Parquet File 1
        ├── Parquet File 2
        ├── .
        └── .
    ├── Table 2
        ├── Parquet File 1
        ├── Parquet File 2
        ├── .
        └── .
    ├── .
    └── .
├── .
└── .
```

But as this file structure neither had any kind of index nor it offered data within specific time range, the backend team (the core technology that they were using was DuckDB) had to fetch the entire data (millions of rows) and then extract the required data, this in turn made the API very slow.

## Hive Partitioning

To improve the performance & response time of the APIs, we did some research and we found a very easy method to do so. The DuckDB documentation suggested storing the data in a Hive Partitioning Structure, which is as follows:

![Hive Partitioning Diagram](https://cdn.discordapp.com/attachments/1178031891035729990/1183318712737087579/Screenshot_108.png?ex=65daf4ee&is=65c87fee&hm=513db5029dd2449ee29aeac0edc671a88013558ce3fee748de986c6298523b7f&)

## Performing Hive Partitioning

To achieve the hive partitioning file structure, we had thought of two ways:

  1. Using AWS Glue - We had already performed the data migration from Google BigQuery to AWS S3, so had some idea on how we can use this approach to get the desired result.

  2. Using DuckDB - In this approach we thought of fetching the entire data from AWS S3, reconstructing the tables, extracting month wise data and storing the data in the new file structure format.

The cloud team had a better understanding for the first approach while the backend team had a better understanding for the second approach. Since the backend team already had a lot of work, we decided that the cloud team should go ahead with the first approach. Following are the detailed descriptions of each method followed.

### Using AWS Glue -

For the hive partitioning process using AWS Glue, the cloud team wrote a script which involves two main subparts, Script 1 and Script 2.

- ##### Script 1: Determining Date Range

Script 1 is responsible for determining the date range within the dataset, essential for defining partition boundaries. Here is a shorthand pseudocode to understand the logic -

```python
dataset = 'bluesky_social'
table_names = ["likes"]

for table_name in table_names:
    # SQL Query to find time range
    SqlQuery172 = "SELECT MIN(date) AS min_date, MAX(date) AS max_date FROM myDataSource GROUP BY EXTRACT(year FROM date) HAVING COUNT(*) >= 3"
    
    # Execute SQL query
    SQLQuery_node1703166571931 = ExecuteSQL(SqlQuery172)
    
    # Write result to Amazon S3
    WriteToS3(SQLQuery_node1703166571931, f"s3://arbiter.datasets/partitioned-data/{dataset}/{table_name}/test/time-range/")

# Commit the job
CommitJob()

```

In simpler terms, Script 1 performs the following steps:

1. It queries the Google BigQuery dataset to determine the minimum and maximum dates available.
2. The retrieved date range is written to Amazon S3 in a specified format.
3. Once completed, the job is committed, finalizing the process.

:warning: This pseudo code simplifies the script by removing specific Glue and Spark context details and focuses on the **core logic** of determining the date range and writing it to Amazon S3. Implemented script can be found on the AWS Dashboard --> AWS Glue --> ETL Jobs --> Notebooks --> Hive Partitioning

- ##### Script 2: Actual Data Partitioning

With the date range determined, proceed to Script 2 for actual data partitioning. This script iterates through each month within the date range and creates partitions accordingly. 

```python
# Initialize dataset and table_name variables
dataset = 'bluesky_social'
table_name = "likes"

# Define minimum and maximum dates
min_date = '2014-01-01'
max_date = '2024-09-11'

# Calculate number of months
no_of_months = calculate_months(min_date, max_date)

# Iterate through each month
for i in range(0, no_of_months):
    # Calculate from_date and to_date for the current month
    from_date, to_date = calculate_month_range(min_date, i)

    # Execute SQL query to fetch data within the specified date range
    query_result = execute_sql_query(from_date, to_date)

    # Write the retrieved data to Amazon S3 with appropriate partitioning
    write_to_s3(query_result, dataset, table_name, from_date, to_date)

# Commit the job
commit_job()
```

In simpler terms, Script 2 performs the following steps:

1. It iterates through each month within a specified date range.
2. For each month, it calculates the start and end dates.
3. It executes an SQL query to fetch data within that month's date range.
4. The retrieved data is written to Amazon S3 in a partitioned format.
5. Finally, the job is committed to finalize the partitioning process.

Note: Script 2 must be run for each table individually for successful partitioning.

:warning: This pseudocode abstracts away specific implementation details and purely focuses on the **core logic** of Script 2. Implemented script can be found on the AWS Dashboard --> AWS Glue --> ETL Jobs --> Notebooks --> Hive Partitioning

### Using DuckDB -

## After Hive Partitioning

### Performance Comparison: Normal Data vs. Partitioned Data

In this analysis, we compared the query performance between accessing normal data and partitioned data for the `tweets_check` table in the **TruthSocial dataset**. By executing queries on both types of data and measuring the time taken to retrieve results, we aimed to assess the impact of Hive partitioning on query efficiency.

#### Query Execution
1. Query on Normal Data

```python
start = '2022-11-01'
end = '2022-11-30'
file_path_1 = r's3://arbiter.datasets/data/truthsocial_data/tweets_check/*.parquet'
query = f"""SELECT * FROM read_parquet('{file_path2}') WHERE created_at BETWEEN '{start}' AND '{end}';"""
```

2. Query on Partitioned Data

```python
file_path = r's3://arbiter.datasets/partitioned-data/truthsocial_data/tweets_check/*/*/*.parquet'
query = f"""SELECT * as tweets FROM read_parquet('{file_path}', hive_partitioning=1) WHERE year=2022 AND month=11;"""
```

#### Observations

The query execution times were as follows:
- For normal data: 34.87 seconds
- For partitioned data: 3.46 seconds

#### Conclusion

The performance comparison reveals a significant improvement in query execution time when accessing partitioned data compared to normal data. By leveraging Hive partitioning, the query execution time is **reduced by approximately 90.08%** 🎉, highlighting a substantial enhancement in efficiency. This underscores the importance and highlights the efficiency gains achieved through hive partitioning, making it a valuable technique for optimizing query performance in large datasets.