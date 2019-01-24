

The output of this parser is designed to be consumed by computers and aggregated.  While the output text is mostly human readable all formatting has been stripped out.  We also do not try to be super accurate in the parsing.  Trying to track down every edge case of a mis-parsed article is not worth while.

## Which data source to use?

### Wikipedia
The pros and cons can be found on the (Wikipedia parser)[https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Parser-Wikipedia] page.  In general, using the raw Wikipedia dump is a good place to get started.  It is also an ideal choice if you have special parsing needs.

## Cluster configuration
Theoretically the parser should work with any version of Spark.  However, the database generator and example code have been configured with the assumption that Spark 2.0+ is being used.  Certain frameworks (such as the NLP library) may require a later version.

The minimum size of the cluster will depend on which data source you are utilizing.  The Wikipedia parser is by far the most demanding.  If you are using a flexible cluster(EMR, HDInsight) then it may make sense to spin up a stronger cluster for parsing and then scale down for analysis.  Each parser has a section on recommended core count and RAM.

We have provided basic instructions for spinning up clusters in Azure and AWS.

## Acquiring the data dumps
See each parser's page for details on acquiring the data dumps.

## Next Steps
[EMR Create Cluster](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Setup-Spark-Cluster-EMR)
[Azure Create Cluster](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Setup-Spark-Cluster-Azure)