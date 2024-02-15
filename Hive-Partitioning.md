## Before Hive Partitioning

Our storage structure for the data on AWS S3 was a simple one. We stored data in the following manner:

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

But as this structure neither had any kind of index nor it offered data within specific time range, the backend team (the core technology that they were using was DuckDB) had to fetch the entire data (millions of rows) and then extract the required data, this in turn made the API very slow.

## Hive Partitioning

To improve the performance & response time of the APIs, we did some research and we found a very easy method to do so. The DuckDB documentation suggested storing the data in a Hive Partitioning Structure, which is as follows:

![Hive Partitioning Diagram](https://cdn.discordapp.com/attachments/1178031891035729990/1183318712737087579/Screenshot_108.png?ex=65daf4ee&is=65c87fee&hm=513db5029dd2449ee29aeac0edc671a88013558ce3fee748de986c6298523b7f&)

##