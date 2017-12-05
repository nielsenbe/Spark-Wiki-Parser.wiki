## Does this application make sense for your needs?

This application is designed to be used with Apache Spark and a cluster.  This application will also work in local mode, but you'll probably want to use a partial dump file for testing.  You can parse a full file using a single node, it'll just take a while. (8+ hours)  If you have no intention to use a cluster then you may want to look into these projects:
* [json-wikipedia](https://github.com/diegoceccarelli/json-wikipedia)
* [wikiextractor](https://github.com/attardi/wikiextractor)

There are some advantages to using this project over the others even in a single node.  You get to take advantage of Spark data interoperability and export to a variety of formats.

The output of this parser is designed to be consumed by computers and aggregated.  While the output text is mostly human readable all formatting has been stripped out.  We also do not try to be super accurate in the parsing.  Trying to track down every edge case of a mis-parsed article is not worth while.

## Which data source to use?

### Wikipedia
The pros and cons can be found on the (Wikipedia parser)[https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Parser-Wikipedia] page.  In general, using the raw Wikipedia dump is a good place to get started.  It is also an ideal choice if you have special parsing needs.

### DBpedia
The pros and cons can be found on the (DBPedia parser)[https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Parser-DBpedia] page.  DBpedia data has already been parsed and cleaned.  It is usually preferably to use this data over the raw Wikipedia parser.  

## Cluster configuration
Theoretically the parser should work with any version of Spark.  However, the notebooks have been configured with the assumption that Spark 2.0+ is being used.  Certain frameworks (such as the NLP library) may require a later version.

The minimum size of the cluster will depend on which data source you are utilizing.  The Wikipedia parser is by far the most demanding.  If you are using a flexible cluster(EMR, HDInsight) then it may make sense to spin up a stronger cluster for parsing and then scale down for analysis.  Each parser has a section on recommended core count and RAM.

We have provided basic instructions for spinning up clusters in Azure and AWS.

All of the instructions / tutorials are provided in Apache Zeppelin notebooks.  Therefore it would make sense to have this installed on your cluster.  If you are using EMR or HDInsight then Zeppelin comes pre-installed.

## Acquiring the data dumps
See each parser's page for details on acquiring the data dumps.

## Next Steps
[EMR Create Cluster](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Setup-Spark-Cluster-EMR)
[Azure Create Cluster](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Setup-Spark-Cluster-Azure)