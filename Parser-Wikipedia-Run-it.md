## Cluster Recommendations
The parsing phase is much more compute and memory intensive then the raw file size (15 GB compressed) would indicate.
Parser is compatible down to 2.0+.

With 20 cores and 100GB of RAM parsing will take 2-3 hours.  Adding more cores will roughly decrease that time in a linear fashion.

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


### --destloc (optional)
The path to where the parser should store the files.

### --destformat (optional)
File format for DB tables.  Default is parquet.

Examples:
parquet
json
orc
csv

### --lowmemorymode (optional)
Caches the intermediate dataset on disk instead of in memory.  User will need to clean up the temp file when run is complete.  Files are stored in [--destformat]/stg   True/false

## Spark submit
Example:

```ShellSession
spark-submit \
--master yarn \
--deploy-mode cluster \
--executor-cores 5 \
--num-executors 6 \
--executor-memory 35g \
--class "com.github.nielsenbe.sparkwikiparser.wikipedia.sparkdbbuild.DatabaseBuildMain" \
--packages com.databricks:spark-xml_2.11:0.5.0 \
"s3://[bucket]/spark-wiki-parser-assembly-0.10.jar" \
"--dumpfile" "s3://[bucket name]/[dump name]" \
"--destloc" "s3://[bucket name]/wkp/"
```


## Launch in notebook
Load the Spark XML and Spark-Wiki-Parser jars to the environment.

```scala
import com.github.nielsenbe.sparkwikiparser.wikipedia.sparkdbbuild._

// Give location of dump file and 
val dumpFile = "s3://[bucket name]/[dump file name]"
val destinationFolder = "s3://[bucket]/wkp/"
val destinationFormat = "parquet"
val lowMemoryMode = false
val args = Arguments(dumpFile, destinationFolder, destinationFormat, lowMemoryMode)

val wf = new DatabaseBuildFull()
wf.parseFileAndCreateDatabase(spark, args)
```

## Launch in notebook.  Retrieve intermediate Dataset.
```scala
import com.github.nielsenbe.sparkwikiparser.wikipedia.sparkdbbuild._
import com.github.nielsenbe.sparkwikiparser.wikipedia.WikipediaPage

val dumpFile = "s3://[bucket name]/[dump file name]"
val destinationFolder = "s3://[bucket]/wkp/"
val destinationFormat = "parquet"
val lowMemoryMode = false

val args = Arguments(dumpFile, destinationFolder, destinationFormat, lowMemoryMode)

val parser = new ParserFunctions()
val parsedItems = parser.getWikipediaAsDataSet(spark, args)
```
