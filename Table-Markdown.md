# Survey of Candidate Markdown to use for Scaladoc Tables

## GitHub

https://help.github.com/articles/organizing-information-with-tables/

| Structure Definition | Column Alignment | Header Definition |
| --- | --- | --- |
| Pipes and hyphens | Mnemonic colons and hyphens | Extra Markdown Line |

### Comments

Can be difficult to get table structure correct at first requiring iteration which will not work well with a lengthy Scaladoc creation cycle.

Requires the line after the opening line to synchronized in terms of the number of cells. Failure to do so results in a failure to style the table. This non-local consistency requirement has the potential to inflate the edit-build-review cycle or, worse, result in silent non-rendering left for the user to encounter.

## Confluence

https://confluence.atlassian.com/doc/confluence-wiki-markup-251003035.html#ConfluenceWikiMarkup-Tables

| Structure Definition | Column Alignment | Header Definition |
| --- | --- | --- |
| Pipes and double pipe| n/a | Inline double pip |

### Comments

Easy to use. Supports header cells in rows or columns. Has a second type of table definition using {section} and {column} tags which is more like markup than markdown.

## Kramdown

https://kramdown.gettalong.org/syntax.html#tables

| Structure Definition | Column Alignment | Header Definition |
| --- | --- | --- |
| Pipes, hyphens, pluses and equals | Mnemonic colons and hyphens | Extra Markdown Line |

### Comments

Also supports footers

## Redcarpet

TODO: Find out what redcarpet parses

| Structure Definition | Column Alignment | Header Definition |
| --- | --- | --- |

## Pandoc

Four styles of table definition: http://pandoc.org/MANUAL.html#tables

TODO: Review each style

## Creole

http://www.wikicreole.org/wiki/Tables

TODO: Review

## MediaWiki

https://www.mediawiki.org/wiki/Help:Tables
http://www.tablesgenerator.com/mediawiki_tables

TODO: Review
TODO: Look up MediaWiki specification.

### Comments

Has a low maintenance vertical layout. The use of a delimited vertical block would make parsing less complex than a pipes format.

This is a very attractive option.

MediaWiki markdown for text styling and headers appears on brief inspection to be the same as Scaladoc. It's likely Scaladoc markdown originates from MediaWiki. Certainly Scaladoc markdown is sometimes called wiki markdown.