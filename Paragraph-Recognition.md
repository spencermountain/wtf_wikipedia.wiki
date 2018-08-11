## Way forward to implement the support of paragraph
To follow the `wtf_wikipedia` structure the following implementation is suggested.
* Create a subdirectory `src/paragraph` 
* a section has basically a `title` `depth` and `paragraphs`.
* output to HTML, LaTeX, ... generate the section, subsection, ... with the title according to the depth then iterates over the paragraph
* a paragraph consist of array of content elements of that are stored in order of appearance.
* content elements of the section are just an array paragraphs, while content elements of a paragraph are images, mathematical expressions, tables, lists, ...
* output generation checks the type of on content element and determines the appropriate method for output generation.

## Order of Content Elements are lost during parsing - Release 5.0 and before
During the parsing in the wiki source text the order of content element gets lost.

```markdown
==Soccer==
The soccer game consists of the following components:
* 2 Teams with 11 players each,
* 3 referees
The game last 90 min.
```
The output will be rendered in HTML
```html
<h1>Soccer</h1>
<ul>
  <li>2 Teams with 11 players each,</li>
  <li>3 referees</li>
</ul>
The soccer game consists of the following components:
The game last 90 min.
```
Especially when the preceeding text `The soccer game ...` must appear before the list and concluding remarks must appear after the list to be logically comprehensive, then order of appearance must be preserved by the paragraphs. Even if paragraphs are not introduced, then order of appearance must be preserved in a `contentlist`.

The key challenges is anyway to preserve the order of appearing in `Section` object. 

## Proposed Steps to implement Paragraphs
* change `doSection()` 
```javascript
const paragraph_reg = /\n[\s]*\n[\n\s]+/g; // two or more newline -> one pargraph
//const paragraph_reg = /\n[\s\S]*\n/g; // just 2 newline with optional blanks,tabs, ... between \n

const doSection = function(section, wiki, options) {
  // parse XML templates
  wiki = parse.xmlTemplates(section, wiki, options);
  //parse-out all {{templates}}
  wiki = parse.templates(section, wiki, options);
  
  // the aggregation of reference is currently done in the section resp. on the section level
  // * to preserve the design of Spencer, provide 'section' as parameter of pargraph parsing
  // * handle the <ref></ref> tags on deeper levels of the AST (Abstract Syntax Tree) with
  // wiki = parse.references(section, wiki, options);
  
  // now split the paragraphs and add them to the ContentList
  let split = wiki.split(paragraph_reg); //.filter(s => s);
  let paragraphs = new ContentList();
  for (let i = 0; i < split.length; i++) {
    let paragraph = {
      type: 'paragraph',
      contentlist: new ContentList()
    };
    // contentlist of a paragraph could contains different types of content element: "table", "list", "image", ...
    content = split[i] || '';
    // section is a parameter of doParagraph, so that references and citations can be handled
    // on deeper levels of parsing the AST and it is still possible to add references, citations 
    // to the corresponding section, the paragraph belongs to.
  
    // parse the content of the paragraph and populate the paragraph.contentlist
    paragraph = doParagraph(section, paragraph, content , options);
    // add the parsed paragraph to the contentlist
    paragraphs.push(paragraph); 
    // push is a method of ContentList, to emulate the expected behaviour of arrays
  }
  return paragraphs
} 
```


## ContentList 
In an object-oriented view `Paragraph` and `Section` classes extend the class `ContentList`. The `Section` class has a content list for store paragraphs only, while a paragraph is just a `contentlist` but does not have `section.title` and `section.depth` attribute. The difference mainly appear if the output is rendered e.g. in LaTeX or HTML.

So the object `ContentList` could be generate in a following way:
* Create a subdirectory `src/contentlist` 
* a content list is generate in the file `src/contentlist/ContentList.js` 
* `paragraphs` inherit all the methods and attributes from the `contentlist`.
* the method `doSection()` splits into paragraphs and stores the paragraphs in order of appearance in the `contentlist`
* then methods for generation of output of plain text, HTML, LaTeX, ... is dependend on the content element type.
* generation output call the output method of each content element of the ContentList. In classical Javascript syntax it will look like this:
```javascript
  
  let contentlist = new ContentList();
  // here populate the contentlist

  const toHTML = function(mypar1,mypar2,...) {
    var out = '';
    for (var i = 0; i < contentlist.length; i++) {
      out += contentlist[i].toHTML();
    }
    return out
  }
  
  const toLatex = function(mypar1,mypar2,...) {
    var out = '';
    for (var i = 0; i < contentlist.length; i++) {
      out += contentlist[i].toLatex();
    }
    return out
  }

  const toMarkdown = function(mypar1,mypar2,...) {
    var out = '';
    for (var i = 0; i < contentlist.length; i++) {
      out += contentlist[i].toMarkdown();
    }
    return out
  }
 
```

To implement the content list in a generic way with a software design that allows adding new output formats the refactoring could be implemented in the following way (see possible other output formats on [PanDoc Website](https://www.pandoc.org/try) ).
```javascript
  
  let contentlist = new ContentList();
  // here populate the contentlist

  const toOutput = function(format,mypar1,mypar2,...) {
    var out = '';
    for (var i = 0; i < contentlist.length; i++) {
      out += contentlist[i].toOutput(format);
    }
    return out
  }
  
```

Even the headers of the sections can be designed as first contents element of a `ContentList`. The introduction of `ContentList` 
* fixes the `loss of content element order` on the section level
* builds a generic structure for building the Abstract Syntax Tree (AST)