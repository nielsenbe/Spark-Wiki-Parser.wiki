The first thing you will need is an Apache Spark cluster.  This application will also work in stand alone / local mode, but you'll probably want to use a partial dump file for testing.

## Cluster configuration
Theoretically the parser should work with any version of Spark.  However, the notebooks have been configured with the assumption that Spark 2.0+ is being used.  Certain frameworks (such as the NLP library) may require a later version.

The minimum size of the cluster will depend on which data source you are utilizing.  The initial parse is by far the most demanding.  If you are using a flexible cluster(EMR, HDInsight) then it may make sense to spin up a stronger cluster for parsing and then scale down for analysis.  Each parser has a section on recommended core count and RAM.

We have provided basic instructions for spinning up clusters in Azure and AWS.

All of the instructions / tutorials are provided in Apache Zeppelin / Jupyter notebooks.  Therefore it would make sense to have this installed on your cluster.  If you are using EMR or HDInsight then Zeppelin comes pre-installed.

## Data Source
See each parser's page for details on acquiring the data dumps.

## Next Steps
[EMR Create Cluster](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Setup-Spark-Cluster-EMR)