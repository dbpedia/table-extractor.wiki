## Introduction to table extractor

Wikipedia is full of data hidden in tables. The aim of this project is to explore the possibilities of exploiting all the data represented with the appearance of tables in Wiki pages, in order to populate the different chapters of DBpedia through new data of interest. The Table Extractor has to be the engine of this data “revolution”: it would achieve the final purpose of extracting the semi structured data from all those tables now scattered in most of the Wiki pages.

## Idea behind table extractor
As said previously, Wikipedia is full of data hidden in tables, so we need a general software that can run over different domains and languages. That's the target of the project of this year.
To reach this objective, I need a help from user in order to know all `mapping rules` that are defined in a particular domain.
(Remember that `mapping rule` stands for an association between a table's header and a dbpedia ontology property).
I have built two modules that can be summarized in this way:
* `pyDomainExplorer`: this module has the purpose to surf over resources of domain chosen by user (single resource, dbpedia mapping class or a SPARQL where) and it collect every section and table met during its work. Then it print in output a file (default called `domain_settings.py`) that contains all sections ( that are grouped to simplify user's work) and table's headers. When you open this file you can see that each section has its own dictionary that has to be filled. You can observe that some fields are already full. This means that `pyDomainExplorer` has found that header in `pyTableExtractor` dictionary or there is a dbpedia property that has same name. After you have written mapping rules that you need, you can start `pyTableExtractor` (that doesn't need any parameters).
* `pyTableExtractor`: this module takes parameters (like chapter or verbose) from `domain_settings.py`. Then it reads all rules defined by user and update its own dictionary. After that it pick up resources analyzed in `pyDomainExplorer` and extract all tables from wikipedia pages. With a simple research over dictionary of mapping rules it can create RDF triples: firstly it creates a bridge between actual resource and table rows (in this point I'm using `sectionProperty` of `domain_settings`) and secondly it map all row's data with respective table's row.

## Example of result

### Basketball domain - English

### Basketball domain - Italian


## Future development
In my opinion there are only two points of project that can be improved:
* **Facilitate user in his work**: I have already added comments, progress bars, a search on dbpedia ontology properties, but maybe there are other ways to help user in filling `domain_settings.py` file.
* **Html Table Parser**: I think that the actual parser (firstly implemented by Simone, then improved a bit by me) is really performing, but as in all parsers, it can be improved. For example it could filtering tables that are used as legend instead of giving errors (many E2  errors depend on this aspect).

## Progress
If you want to read all steps done in this two years project, take a look to:
 *  [GSoC 2017 progress page](https://github.com/dbpedia/table-extractor/wiki/GSoC-2017:-Luca-Virgili-progress)
 *  [GSoC 2016 progress page](https://github.com/dbpedia/extraction-framework/wiki/GSoC_2016_Progress_Simone "Progress")