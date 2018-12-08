The processing of the library `wtf_wikipedia` can be split into the following 3 jobs:
* [`wtf_fetch`](https://www.github.com/niebert/wtf_fetch), that fetches the wiki source  from Wikipedia, Wikiversity, .... (MediaWiki domain) with the parameters  language (e.g. `en`, `de`,.. ) and domain (e.g. `wikipedia`, `wikiversity`, `wikivoyage`,  ...)
* `wtf_parse`, that parses wiki source into a `Document` object (Abstract Syntax Tree)  
* `wtf_output`, that generates/renders the output for a specific format from a given `Document` object. The output modes are attached to the tree nodes in the Abstract Syntax Tree (AST). Current tree nodes are defined in the `wtf_wikipedia` directory `src`. The order in which they are parsed are indicated in prefix number of the folder name. The tree node have output rendering functions for each available format (plaintext, latex, markdown, html).

The micro library `wtf_fetch` was extracted from `wtf_wikipedia` for performing just the cross-fetch download of the wiki source into the browser for further processing.

* GitHub repository for: `wtf_fetch` https://www.github.com/niebert/wtf_fetch
* [Demo Web-App](https://niebert.github.io//wtf_fetch) showing the `wtf_fetch` with form for populating the parameters of `wtf_fetch`
 