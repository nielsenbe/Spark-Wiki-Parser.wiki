## What does this app do?
This application uses Apache Spark to parse a Wikipedia dump, clean it, and convert it a flattened series of files.

## How is this software different from other parsers?
It is true that there are many [Wikipedia parsers](https://www.mediawiki.org/wiki/Alternative_parsers) out there. This parser offers the following:
- Native Spark integration
- Does significant cleaning and formatting of the parser output
- Flattens the output into more manageable formats

## Why Spark?
Apache Spark was chosen for a number of reasons.  The primary reason is that it offers excellent support for working with numerous data formats.  Reading the compressed BZ2 Wikipedia dump is just a few lines of code.  The secondary reason is taking advantage of the utility of Spark's data frame and machine learning libraries.  The data frame / data set library makes analyzing and joining data simple.  The machine learning library is a wealth of useful tools and utilities.  Lastly Spark is useful in handling the data dump sizes.  An uncompressed Wikipedia dump is around 80GB.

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