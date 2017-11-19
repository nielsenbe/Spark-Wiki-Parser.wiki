## Data Source
This application reads data from the MediaWiki xml dump files.  These are BZ2 compressed XML files.  Wikipedia is the largest (~ 13 GB compressed).  They also break the files into 50 smaller parts (useful for testing).  
Main site:

[Wikimedia Downloads](https://dumps.wikimedia.org/backup-index.html)

[Mirrors](https://dumps.wikimedia.org/mirrors.html)

* enwiki = English Wikipedia
* enwiki-[date]-pages-articles.xml.bz2 = Full backup
* enwiki-[date]-pages-articles1.xml-p[id].bz2 = Full backup divided into 50 pieces

Do not use these file formats:

* pages-meta-current = Contains user pages and discussion pages.  These are not supported by the parser.
* pages-meta-history = Contains all revisions for a page.  This greatly increases the size and the parser is not set up to handle multiple revisions.

# Domain Classes
The parser converts the xml dump into this hierarchy.  Descriptions can be found in the doc strings.

WikipediaArticle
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
* parentArticleId: Int
* headerId: Int
* title: String
* level: Int
* mainArticle: Option[String]
* isAncillary: Boolean

WikipediaText 
* parentArticleId: Int
* parentHeaderId: Int
* text: String

WikipediaTemplate
* parentArticleId: Int
* parentHeaderId: Int
* elementId: Int
* templateType: String
* isInfoBox: Boolean
* parameters: List[(String, String)]

WikipediaLink
* parentArticleId: Int
* parentHeaderId: Int
* elementId: Int
* destination: String
* text: String
* linkType: String
* subType: String
* pageBookmark: String

WikipediaTag
* parentArticleId: Int
* parentHeaderId: Int
* elementId: Int
* tag: String
* tagValue: String

WikipediaTable
* parentArticleId: Int
* parentHeaderId: Int
* elementId: Int
* caption: String
* html: String