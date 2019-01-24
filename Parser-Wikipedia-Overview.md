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

## Overview
At its core a Wikipedia page can be broken into 6 fundamental elements: Headers, text, templates, links, tags, and tables.

Header: These render as traditional HTML H1, H2, H3, etc elements.  They are used to divide the text into sections.

Text: Natural language part of the page.  This also includes formatting elements like bold, italics, lists, etc.  This parser focuses on content and not formatting.  The text is retained, but the formatting is discarded.

Templates: These are a way to share common code among pages.  For example a template called example1 may be defined as: 
`[WikiLink][WikiLink2]This is example text`
Whenever a page calls {{example1}} the render will substitute the template for the defined code.  By default this parser does not expand the templates.  We provide code that can achieve this to a limited degree in post processing.

Tags: Mediawiki has the ability to define custom HTML tags.  For the most part, the Sweble parser is not able to handle them and they end up in this bucket.  The most common ones are pre, ref, and math.

Tables: These are converted to standard HTML tables.  Most tables are designed for human and not computer consumption.  Rather than trying to parse all possible combinations we leave the table in its HTML format and let the caller deal with it.

## Parser work flow
1. Decompress dump file
2. Separate XML elements into pages
3. For each page extract metadata and parse using the Sweble Engine
4. Break page into components (headers, links, text, templates, etc)
5. Use Spark SQL to clean and format
6. Save to Spark tables (default is Parquet, user can override)

## Cleaning steps

## Data Dictionary
This is the format of the database when the default settings are used.

## Other resources
[Paper: Wikipedia as an NLP source](http://yerihyo.wdfiles.com/local--files/yerihyo:profile/LangNStatII_LiteratureReview_TaeYano_KangMoonyoung.pdf)