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


## ContentList 
Paragraph and Section object have one thing in common. Section have a content list, that consists of an array of paragraphs only, while a paragraph is just a `contentlist` but does not have `section.title` and `section.depth`attribute. The difference mainly appear if the output is rendered e.g. in LaTeX or HTML.

So the object `ContentList` could be generate in a following way:
* Create a subdirectory `src/contentlist` 
* a content list is generate in the file `src/contentlist/ContentList.js` 
* `paragraphs` inherit all the methods and attributes from the `contentlist`.
* the method `doSection()` splits into paragraphs and store the paragraphs in order of appearance in the `contentlist`
* output to HTML, LaTeX, ... generate the section, subsection, ... with the title according to the depth then 