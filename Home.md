## Introduction
The goal of the Spark-Wiki-Parser project is to enable researchers and machine learning experts to quickly extract insights and value from the Wikipedia data dumps.  The Wikipedia data is stored in an custom markdown language called [Wikitext](https://www.mediawiki.org/wiki/Wikitext).  While it is user friendly and provides a huge amount of flexibility to editors, it is notoriously difficult to parse with a machine.

This framework does not contain code for the raw parsing of the Wiki markup.  Rather it acts as a wrapper for the Sweble parser.  Sweble produces a deep and complex abstract syntax tree.  Most of the parser code in this project revolves around taking that syntax tree and flattening, cleaning, and enriching it.

The output of the parser is a simplified syntax tree or simple tree for short.
Once the simple tree has been generated it is easy to save it to the desired format.  The framework's default persistence method is Parquet, but many others will work.

The other half of the project is the data science notebooks.  These showcase simple and complex use cases for the parser.

Apache Spark was chosen to host this code for a number of reasons.  The primary reason is that it offers excellent support for working with numerous data formats.  Reading the compressed BZ2 Wikipedia dump is just a few lines of code.  The secondary reason is taking advantage of the utility of Spark's data frame and machine learning libraries.  The data frame / data set library makes analyzing and joining data simple.  The machine learning library is a wealth of useful tools and utilities.  Lastly Spark is useful in handling the data dumps sizes.  An uncompressed Wikipedia dump is around 70GB.

## Project Goals
* Grant researchers easy access to the data stored in the Wikipedia data dump.
  * This project aims at abstracting away the complexity of data preparation so the researchers can focus on analysis.
  * A heavy focus is put on taking advantage of Spark's dataframe/dataset API.  
* Focus on content and semantics over formatting and syntax.
  * This project assumes that the user is less concerned about formatting (bold, italics, element positioning) and more about what the content.
  *  We also assume that this data will be used in bulk and that minor parsing errors are not a huge concern.
* Take advantage of Spark's built in data import and export functionality.
  * No need to reinvent the wheel.

## Next Steps

[Getting Started](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Getting-Started)