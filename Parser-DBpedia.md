Dbpedia data is Wikipedia data that has been preparsed.  The choice between using the Wikipedia parser and DBpedia parser depends on your needs.
#### Dbpedia
* 6-12 months out of date
* Does not contain revision history.
* Elements tend to be heavily sanitized and cleaned.
* Faster to ingest (as the hard part: Wikitext parsing, has already been done.)

#### Wikipedia
* 1-2 weeks out of date
* You can pull all revision history if needed.
* Contains more information on element location in article(which header it belongs to and in which order)
* Parser offers more flexibility in how things are interpreted.
* Good for exploration if you are not sure exactly what you want.

In general it is probably better to go with the DBpedia data unless you have some special needs.  See the [Wikipedia Parser](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Parser-Wikipedia) page for more info.