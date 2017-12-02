Dbpedia data is Wikipedia data that has been preparsed.  The choice between using the Wikipedia parser and DBpedia parser depends on your needs.
#### Use Wikipedia if
* You need fresh data.  Wikipedia is 1-2 weeks lag, whereas DBPedia is 6-12 months.
* You need to analyze revision history.
* You need to know which header an element belongs to.
* You need to know element order in a page.
* You need flexibility in how the parser operates.
* You don't know exactly what you need and want to explore.

#### Use Dbpedia if:
* None of the special cases for using Wikipedia apply.

In general it is probably better to go with the DBpedia data unless you have some special needs.  See the [Wikipedia Parser](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Parser-Wikipedia) page for more info.