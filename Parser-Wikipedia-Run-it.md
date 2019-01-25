## Cluster Recommendations
The parsing phase is much more compute and memory intensive then the raw file size (15 GB compressed) would indicate.
Spark 2.0+ 

## Required Jars
[XML Data Source for Apache Spark](https://github.com/databricks/spark-xml)
Maven coordinates:  com.databricks:spark-xml_2.11:[version]

## Arguments
### --dumpfile
Full path of dump file.  Path format will vary depending on source system(HDFS, S3, DFS, etc).

Examples:

s3://[bucketname]/enwiki-20190101-pages-articles-multistream.xml.bz2

adl://[account].azuredatalakestore.net/wiki/enwiki-20190101-pages-articles-multistream.xml.bz2

hdfs://wiki/enwiki-20190101-pages-articles-multistream.xml.bz2

/dbfs/wiki/enwiki-20190101-pages-articles-multistream.xml.bz2

### --destdbname 
The name for the folder that will house the generated files

Examples:
wkp
### --destdbloc (optional)
Path to put the database, if null then Spark default will be used. (spark.sql.warehouse.dir)
Generally a relative path will work.
### --destdbformat (optional)
File format for DB tables.  Default is parquet.

Examples:
parquet
json
orc
csv

## Launch in Databricks
Load the Databricks XML library to the server:
Create a new job.  Load this jar to the server.
Supply the arguments as defined above.

