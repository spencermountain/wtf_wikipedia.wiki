
# Citation Management
The citations in the Wiki markdown are parsed by `wtf_wikipedia`.
```javascript
wtf.fetch("Swarm intelligence", 'en', function (wikimarkdown, page_identifier, lang_or_wikiid) {
  var options = {
    page_identifier:page_identifier,
    lang_or_wikiid:lang_or_wikiid
  };
  var data = wtf.parse(wikimarkdown,options);
  console.log(JSON.stringify(data, null, 2));
});
```
The JSON hash `data` contains all parsed citation from the Wiki Markdown article in `data.citations`, which is an array of all collected citations during the `wtf.parse(...)`-Call.

## Parsing Citations/References
If you want to analyse how `wtf_wikipedia` parses the citations you should look at `/src/section/references.js`. The parsing process is part of section parsing method for the section body
```javascript 
doSection(section, wiki, options) 
```
in `/src/section/index.js` via the call of  
```javascript 
wiki = parse.references(section, wiki, options);
```
The method of parsing the references is defined in `/src/section/references.js` - see also the basic structure of parsing method in [Parsing Wiki Source](https://github.com/spencermountain/wtf_wikipedia/wiki/Parsing--Wiki-Source))

## Helpful Links for Citation Handling in JavaScript
* Use the template mechanismn of the MediaWiki to render a output in a specific format. `wtf_wikipedia` is able to resolve a template.
* (Alternative) https://citation.js.org/demo/ how to convert citations with a specific style into an output format.
* (Alternative) [HandleBarsJS](https://handlebarsjs.com/) as a template engine might be helpful to convert JSON data about a citation into a specific output format.

## Where to add the Citation Management - Output Format
The way how citations are handled is depending on the Output Format and the preferences of the user of `wtf_wikipedia`
* export all citations in a BibTeX-format (use [FileSaver.js](https://www.npmjs.com/package/filesaver.js) by Eli Grey to generate a file save as Download for exporting generated BibTex-files in a browser).
* generate a bibliography and inject this bibliography into the output text at the marker `{{Reflist|2}}`.
```latex
\bibliography{mybib}{}
\bibliographystyle{apalike}
```
The replacement inserts all cited literature in the bibliography.
* create a citation helper function that is performed whenever a citation is found. It determines, what to inject at the location where the location is found in the Wiki markdown text.

**Conclusion:** A solution for the citation management could be a `citation.js` for all output formats in `/src/output` (e.g. `/src/output/latex/citation.js`). This library processes
* **(RefList)** the reference list at the marker `{{Reflist|2}}` or at the end of the document (see https://www.mediawiki.org/wiki/Template:Reflist ) and
* **(Ref-Tag)** replaces all citations with an appropriate marker that handles the citation in the corresponding output format - e.g. `(OER, 2013)` (see also https://www.mediawiki.org/wiki/Extension:Cite ).
```html
<ref>{{cite web|title=What is OER?|url=http://wiki.creativecommons.org/What_is_OER|work=wiki.creativecommons.org|publisher=Creative Commons|accessdate=18 April 2013}}</ref>
```

## LaTeX Citation Handling
Replace the citation in Wiki Markdown with a cite-command in LaTeX that uses the `id` of the citation record.
```javascript
citations : [
  {
      "id": "C1D20180327T1503",
      "type": "book",
      "title": "Swarm Intelligence: From Natural to Artificial Systems",
      "author":[
        {
          "given": "Eric",
          "family": "Bonabeau",
        },
        {
          "given": "Marco",
          "family": "Dorigo",
        },
        {
          "given": "Guy",
          "family": "Theraulaz",
        }
    ],
     "year": 1999,
     "isbn": "0-19-513159-2"
   },
   ....
]
```
The citation mechanism of BibTex will work if the citations in the JSON array is part of the BibTeX database of your LaTeX enviroment. So alteration and/or export of the collected citations in `wtf_wikipedia` is necessary.
```latex
\cite{C1D20180327T1503}
```
The cite command will be replaced by LaTeX according to your selected citation style (e.g. APA with `(Bonabeau, 1999)`).

## Citation JSON Post-Processing (ToDo)
The citations in the parse JSON by `wtf_wikipedia.js` needs some post-processing.

### Alteration of the current JSON format
The current JSON format for the citation array is a result of the storage of citations in the Wiki markdown language
```javascript
citations : [
  {
     "cite": "book",
     "title": "Swarm Intelligence: From Natural to Artificial Systems",
     "first1": "Eric",
     "last1": "Bonabeau",
     "first2": "Marco",
     "last2": "Dorigo",
     "first3": "Guy",
     "last3": "Theraulaz",
     "year": 1999,
     "isbn": "0-19-513159-2"
   },
   {
       "cite": "journal",
       "last1": "Bertin",
       "first1": "E.",
       "last2": "Droz",
       "first2": "M.",
       "last3": "Grégoire",
       "first3": "G.",
       "year": 2009,
       "arxiv": 907.4688,
       "title": "Hydrodynamic equations for self-propelled particles: microscopic derivation and stability analysis",
       "journal": "[[J. Phys. A]]",
       "volume": 42,
       "issue": 44,
       "page": 445001,
       "doi": "10.1088/1751-8113/42/44/445001",
       "bibcode": "2009JPhA...42R5001B"
     }
]
```
must be converted into
The citations in the parse JSON by `wtf_wikipedia.js` needs some post-processing.
```javascript
citations : [
  {
      "id": "C1D20180327T1503",
      "type": "book",
      "title": "Swarm Intelligence: From Natural to Artificial Systems",
      "author":[
        {
          "given": "Eric",
          "family": "Bonabeau",
        },
        {
          "given": "Marco",
          "family": "Dorigo",
        },
        {
          "given": "Guy",
          "family": "Theraulaz",
        }
    ],
     "year": 1999,
     "isbn": "0-19-513159-2"
   },
   {
     "id": "C1D20180327T1503",
     "type": "journal",
     "author":[
       {
         "family": "Bertin",
         "given": "E.",
        },
       {
         "family": "Droz",
         "given": "M.",
       },
       {
         "family": "Grégoire",
         "given": "G.",
       }
     ],
       "year": 2009,
       "arxiv": 907.4688,
       "title": "Hydrodynamic equations for self-propelled particles: microscopic derivation and stability analysis",
       "journal": "[[J. Phys. A]]",
       "volume": 42,
       "issue": 44,
       "page": 445001,
       "doi": "10.1088/1751-8113/42/44/445001",
       "bibcode": "2009JPhA...42R5001B"
     }
]
```
After this conversion is done, the citations can be cross-compiled in the output format with a template or added to a BibTeX-file that is used for creating a LaTeX document.

* Create an attribute `author` in all bibliographic records in the author array `citations`,
```javascript
  var c = data.citations;
  for (var i = 0; i < c.length; i++) {
    // add to author array to all bibitem records b=c[i]
    c[i]["author"] = [];
    var b = c[i];
    // add an unique ID for bibitem records b=c[i]
    if (!(b.hasOwnProperty("id"))) {
      // if bibitem has no id-key add a unique id
      const now = new Date();
      b["id"] = "T"+now.getTime()+"R"+i;
      // e.g. T1508330494000R2
    };
    var count = 1;
    var family = "";
    var given = "";
    var delkeys = [];
    var key = "";
    for (var k in c[i]) {
      key = "first"+count;
      if (b.hasOwnProperty(key)) {
        // store given name
        given = b[key];
        // store the key for delete
        delkeys.push(key);
      } else {
        given = ""  
      };
      key = "last"+count;
      if (b.hasOwnProperty(key)) {
        // store family name
        family =  c[i]][key];
        // store the key for delete
        delkeys.push(key);
        // add author to author array with family and given name
        (b["author"]).push({"family":family,"given",given})
      };
      count++;
    };
    // clean up key/value pairs
    // remove first1, last1, ... as key/value pairs from bibitem records b=c[i]
    for (var i = 0; i < delkeys.length; i++) {
      // delete keys first1, last1, first2, last2, ... if they exist.
      delete c[i][delkeys[i]];
    };
  }
```
* HandleBarsJS can be used to generated the citation in a specific format. E.g. the content of the `data.citations[i]["title"]` will replace the key marker `{{title}}` in a HTML template. The wrapped HTML-tags will render the title in italics.

```html
... <i>{{title}}</i>, ({{year}}), {{journal}} ...
```

## HTML Citations - Replacement of Reflist-Marker
In the Wiki Markdown the reference are stored either at the very end of Wiki markdown text or at the reference marker `{{Reflist|2}}` as the two column reference list of all citations found in the Wiki markdown article. The compilation of the citations in the parsed JSON file of `wtf_wikipedia` will be converted e.g. with a [HandleBarsJS](https://handlebarsjs.com/) template into an appropriate output format. A citation reference `(Bertin2009)` will be inserted that links to a HTML page anchor in the reference list:


## LaTeX Citations - BibTex or Bibliography
LaTeX has its own citation management system BibTex. If you want to use the BibTex, convert the collected citation in the array `data.citations`.
```javascript
wtf.from_api("Swarm intelligence", 'en', function (wikimarkdown, page_identifier, lang_or_wikiid) {
  var options = {
    page_identifier:page_identifier,
    lang_or_wikiid:lang_or_wikiid
  };
var data = wtf.parse(wikimarkdown,options);
console.log(JSON.stringify(data, null, 2));
});
```
### Convert Citations in BibTex-Database or Bibliography
The JSON hash `data` contains an array with all parsed citations from the Wiki Markdown article. Loop over `data.citations` and convert all bibitem records from the array of all collected citations into the BibTex format (e.g. with [HandleBarsJS](https://handlebarsjs.com/) ).
Without BibTex it is possible to render the citation in the array `data.citations` into an `bibitem` in the bibliography. This is the same procedure without a database and explicit list of collected citations similar to an direct approach mentioned for HTML. The bibliography can be added to the end of the LaTeX file to add the citation.
(see [Bibiography in LaTeX](https://www.sharelatex.com/learn/Bibliography_management_with_bibtex) )

## Citation and References
In the Wiki markdown syntax the citation is inserted in the Wiki text at a position where the citation is mentioned. Later in the HTML generated output in the MediaWiki the collected citations are listed at the very end of the document or (if applicable) at the marker position (e.g. `{{Reflist|2}}`) in the Wiki markdown source.

In LaTeX this marker can be replaced by the appropriate LaTeX command (see http://www.bibtex.org/Using/ )
```latex
\bibliography{mybib}{}
\bibliographystyle{plain}
```