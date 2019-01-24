## Data Source
This application reads data from the MediaWiki xml dump files.  These are BZ2 compressed XML files.  Wikipedia is the largest (~ 15 GB compressed).  They also break the files into 50 smaller parts (useful for testing).  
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
Recommended Spark 2.0+  The parser may work on older versions but they are not supported.

Processing the dump is compute intensive.  For best performance in parsing experience has shown that 40 
cores and 150GB of RAM is a good minimum.  The parsing time decreases in a roughly linear fashion with core count.

Once the database has been built running analysis on it requires far less resources.

## Overview
At its core a Wikipedia page can be broken into 6 fundamental elements: Headers, text, templates, links, tags, and tables.

Header: These render as traditional HTML H1, H2, H3, etc elements.  They are used to divide the text into sections.

Text: Natural language part of the page.  This also includes formatting elements like bold, italics, lists, etc.  This parser focuses on content and not formatting.  The text is retained, but the formatting is discarded.

Templates: These are a way to share common code among pages.  For example a template called example1 may be defined as: 
`[WikiLink][WikiLink2]This is example text`
Whenever a page calls {{example1}} the render will substitute the template for the defined code.  By default this parser does not expand the templates.  We provide code that can achieve this to a limited degree in post processing.

Tags: Mediawiki has the ability to define custom HTML tags.  For the most part, the Sweble parser is not able to handle them and they end up in this bucket.  The most common ones are pre, ref, and math.

Tables: These are converted to standard HTML tables.  Most tables are designed for human and not computer consumption.  Rather than trying to parse all possible combinations we leave the table in its HTML format and let the caller deal with it.

# Data Dictionary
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

WkpParser
* parseWiki(input: InputPage, wkpconfig: WkpParserConfiguration): WikipediaPage

## Dependencies
* org.sweble.wikitext:swc-engine [Site](https://github.com/sweble/sweble-wikitext)

## Other resources
[Paper: Wikipedia as an NLP source](http://yerihyo.wdfiles.com/local--files/yerihyo:profile/LangNStatII_LiteratureReview_TaeYano_KangMoonyoung.pdf)