The first thing you will need is an Apache Spark cluster.  This application will also work in stand alone / local mode, but you'll probably want to use a partial dump file for testing.

## Cluster configuration
Theoretically the parser should work with any version of Spark.  However, the notebooks have been configured with the assumption that Spark 2.0+ is being used.

You will want at least 40 cores and 100 GB of RAM in your cluster.  The initial parse is by far the most demanding.  If you are using transient clusters(EMR, HDInsight) then it may make sense to spin up a stronger cluster for parsing and then scale down for analysis.

For reference in EMR a cluster of 7 M4.xlarge worker nodes (56 cores, 224 GB RAM)  Took 55 minutes to do a full Wikipedia parse and consumed 300 GB of RAM.

We have provided instructions for spinning up clusters in Azure and AWS.

All of the instructions / tutorials are provided in Apache Zeppelin / Jupyter notebooks.  Therefore it would make sense to have this installed on your cluster.  If you are using EMR or HDInsight then Zeppelin comes pre-installed.

## Data Source
See each parser's page for details on acquiring the data dumps.

## Next Steps
[EMR Create Cluster](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/EMR---Create-Cluster)