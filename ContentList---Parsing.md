The `ContentList` is the most generic element for Abstract Syntax Tree (AST). This document explains the parsing elements done in the content list. 

## Main Parsing Steps for ContentList
* The parsing of Vicky document is based on the line split of the wiki source.
* a iteration over lines populate an array of line `line_array` until a specific content elements ends (e.g. a `TextBlock`, `List` (e.g. `BulletList`, `EnumList`), `InfoBox`, `Table`, `Indentation` or mathematical expression, ...
* If the next line indicates, that the new content element starts (e.g. `TextBlock` ends and `BulletList` starts), then previously populated array of lines is concatenated and send to the appropriate message for parsing
```javascript
let split = wiki.split("\n");
let i=0;
let line_array = [];
while (i<split.length) {
  switch (split[i].charAt(0)) {
      case ":":
         // aggregate all indentation as block
         while ((i<split.length) && (split[i].length > 0) && (split[i].charAt(0) == ":")) {
           line_array.push(split[i]);
           i++
         };
         wiki_block = line_array.join("\n")
         // parse indentation()
      break;
      default:
  };
  line_array = [];
  i++;
}
...


``Are all add
