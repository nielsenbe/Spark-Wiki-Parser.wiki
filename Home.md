## Introduction
Spark-Wiki-Parser is an Apache Spark based framework for parsing and extracting MediaWiki dumps (Wikipedia, Wiktionary, Wikidata).  It uses the Sweble parser to do the initial syntax tree generation.  The app then cleans, enriches, and condenses the tree down to a flattened format.  From there it can be exported to JSON, CSV, Parquet, etc.

Apache Spark makes sense because parsing these data dumps is a highly parallel task.  In addition the data frame/data set API make joining and cross analysis extremely easy.

MediaWiki is a large family, but at the moment the framework can parse the following MW sources:
* Wikipedia (In progress)
* WikiSource (Future)
* Wiktionary (Future)
* Wikidata (Future)
* DBPedia (Future)

This framework does not contain code for the raw parsing of the Wiki markup.  Rather it acts as a wrapper for the Sweble parser.  Sweble produces a deep and complex abstract syntax tree.  Most of the code in this project revolves around taking that syntax tree and flattening, cleaning, and enriching it.

The output of the parser is a simplified syntax tree or simple tree for short.
Once the simple tree has been generated it is easy to save it to the desired format.  The framework's default persistence method is Parquet, but many others will work.

The other half of the project is the data science notebooks.  These showcase simple and complex use cases for the parser.

## Project Goals
* Grant researchers easy access to the data stored in the MediaWiki family.
  * Unfortunately the MediaWiki syntax is not trivial to parse.  In addition each member of the MediaWiki family interprets the MediaWiki markup in a slightly different way.
  * This project aims at abstracting away the complexity of data preparation so the researchers can focus on analysis.
  * A heavy focus is put on taking advantage of Spark's dataframe/dataset API.  
* Focus on content and semantics over formatting and syntax.
  * This project assumes that the user is less concerned about formatting (bold, italics, element positioning) and more about what the content.
  *  We also assume that this data will be used in bulk and that minor parsing errors are not a huge concern.
* Take advantage of Spark's built in data import and export functionality.
  * No need to reinvent the wheel.
* Provide Apache Zeppelin notebooks (for Azure HDInsight and AWS EMR) to minimize hassle of data prep and provide examples for ways to utilize the data.

## Next Steps

[Getting Started](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Getting-Started)