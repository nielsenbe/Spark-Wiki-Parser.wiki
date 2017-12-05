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

In general it is probably better to go with the DBpedia data unless you have some special needs.  See the [DBpedia Parser](https://github.com/nielsenbe/Spark-Wiki-Parser/wiki/Parser-DBpedia) page for more info.

## Data Source
This application reads data from the MediaWiki xml dump files.  These are BZ2 compressed XML files.  Wikipedia is the largest (~ 13 GB compressed).  They also break the files into 50 smaller parts (useful for testing).  
Main site:

[Wikimedia Downloads](https://dumps.wikimedia.org/backup-index.html)

[Mirrors](https://dumps.wikimedia.org/mirrors.html)

* enwiki = English Wikipedia
* enwiki-[date]-pages-articles.xml.bz2 = Full backup
* enwiki-[date]-pages-articles1.xml-p[id].bz2 = Full backup divided into 50 pieces

Caution using this file format:
* pages-meta-history = Contains all revisions for a page.  This greatly increases the size (into terabytes) and for most tasks is not needed.

Do not use this file format:
* pages-meta-current = Contains user pages and discussion pages.  These are not supported by the parser.

The basic element of the dump files is the 'page'.  All pages have roughly the same element layout.  A page can be a redirect (no wikitext), a standard Wikipedia article, a template, or a variety of other constructs.

## Spark Requirements
Processing the dump is memory and processing intensive.  For best performance in parsing experience has shown that 40 cores and 300GB of RAM is a good minimum.  The processing is very parallel as parsing time decreases in a roughly linear fashion with core count.  Practical experience shows that the total time to parse is 2400 minutes divided by core count.

One the dump has been converted to Parquet or another compressed format then cluster size can drop dramatically.  Good performance has been show on clusters as small as 16 cores and 100 GB of RAM.

## Overview
At its core a Wikipedia page can be broken into 6 fundamental elements: Headers, text, templates, links, tags, and tables.

Header: These render as traditional HTML H1, H2, H3, etc elements.  They are used to divide the text into sections.

Text: Natural language part of the page.  This also includes formatting elements like bold, italics, lists, etc.  This parser focuses on content and not formatting.  The text is retained, but the formatting is discarded.

Templates: These are a way to share common code among pages.  For example a template called example1 may be defined as: 
`[WikiLink][WikiLink2]This is example text`
Whenever a page calls {{example1}} the render will substitute the template for the defined code.  By default this parser does not expand the templates.  We provide code that can achieve this to a limited degree in post processing.

Tags: Mediawiki has the ability to define custom HTML tags.  For the most part, the Sweble parser is not able to handle them and they end up in this bucket.  The most common ones are pre, ref, and math.

Tables: These are converted to standard HTML tables.  Most tables are designed for human and not computer consumption.  Rather than trying to parse all possible combinations we leave the table in its HTML format and let the caller deal with it.

# Domain Classes
The parser converts the xml dump into this hierarchy.  Descriptions can be found in their doc strings.

WikipediaPage
* id: Long
* title: String
* redirect: String
* nameSpace: String
* pageType: String
* lastRevision Id: Long
* lastRevisionDate: Long
* parserMessage: String
* headerSections: List[WikipediaHeader]
* texts: List[WikipediaText]
* templates: List[WikipediaTemplate]
* links: List[WikipediaLink]
* tags: List[WikipediaTag]
* tables: List[WikipediaTable]

WikipediaHeader
* parentPageId: Int
* headerId: Int
* title: String
* level: Int
* mainArticle: Option[String]
* isAncillary: Boolean

WikipediaText 
* parentPageId: Int
* parentHeaderId: Int
* text: String

WikipediaTemplate
* parentPageId: Int
* parentHeaderId: Int
* elementId: Int
* templateType: String
* isInfoBox: Boolean
* parameters: List[(String, String)]

WikipediaLink
* parentPageId: Int
* parentHeaderId: Int
* elementId: Int
* destination: String
* text: String
* linkType: String
* subType: String
* pageBookmark: String

WikipediaTag
* parentPageId: Int
* parentHeaderId: Int
* elementId: Int
* tag: String
* tagValue: String

WikipediaTable
* parentPageId: Int
* parentHeaderId: Int
* elementId: Int
* caption: String
* tableType: String
* html: String

## Configuration
Descriptions can be found in the doc strings.

WkpParserConfiguration
* parseText: Boolean
* parseTemplates: Boolean
* parseLinks: Boolean
* parseTags: Boolean
* parseTables: Boolean
* parseRefTags: Boolean

## Parser
The Wikipedia parser has one public method: parseWiki.  It takes an input case class and a configuration object.  It assumes some other process has converted the xml element to the case class.  In most cases this will be Spark.  However, the parser has no dependencies on Spark and can be used by other frameworks or even locally.

WkpParser
* parseWiki(input: InputPage, wkpconfig: WkpParserConfiguration): WikipediaPage

## Dependencies
* org.sweble.wikitext:swc-engine [Site](https://github.com/sweble/sweble-wikitext)

## Other resources
[Paper: Wikipedia as an NLP source](http://yerihyo.wdfiles.com/local--files/yerihyo:profile/LangNStatII_LiteratureReview_TaeYano_KangMoonyoung.pdf)