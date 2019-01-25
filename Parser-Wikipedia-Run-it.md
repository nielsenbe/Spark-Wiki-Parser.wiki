## Cluster Recommendations
The parsing phase is much more compute and memory intensive then the raw file size (15 GB compressed) would indicate.
Spark 2.0+ 

## Required Jars
[XML Data Source for Apache Spark](https://github.com/databricks/spark-xml)
Maven coordinates:  com.databricks:spark-xml_2.11:[version]

## Arguments
--dumpfile  Full path of dump file.  Path format will vary depending on source system(HDFS, S3, DFS, etc).

--destdbname The name for the folder that will house the generated files

--destdbloc (optional)Path to put the database, if null then Spark default will be used.

--destdbformat (optional)File format for DB tables.  Default is parquet.

## Launch in Databricks
Load the Databricks XML library to the server:
Create a new job.  Load this jar to the server.
Supply the arguments as defined above.

