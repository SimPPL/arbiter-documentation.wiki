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

The cloud team had a better understanding for the first approach while the backend team had a better understanding for the second approach. Since the backend team already had a lot of work, we decided that the cloud team should go ahead with the first approach.

#### Using AWS Glue

#### Using DuckDB

## After Hive Partitioning