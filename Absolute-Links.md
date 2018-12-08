In the default config of `wtf_wikipedia` local links in the MediaWiki (e.g. Wikipedia, Wikiversity, ...) are treated as local links in the converted output (e.g. in HTML format). This might be not the desired output, due to the fact that the converted content of the Wiki source is moved outside the web context where the relative links will work.

## Options 
The alsolute link is a boolean Key/Value pair in`options.source` (not implemented in 7.0): 
```javascript 
option.source = {
   "language":"en",
   "domain":"wikiversity",
   "article":"Water",
   "absolutelinks":true 
}
```

This means that the [source of the article](https://en.wikiversity.org/wiki/Water) was the article `Water` fetched from Wikiversity and the language of the article was `english`. This allows the expansion of the relative link to  [Swarm Intelligence](https://en.wikiversity.org/wiki/Swarm_intelligence) to be expanded to https://en.wikiversity.org/wiki/Swarm_intelligence.

## WikiID
The WikiID is just the concatenation of the `language` and `domain` variable. Fetching the [Water article](https://en.wikipedia.org/wiki/Water) will lead to the following setting of `option.source`:
```javascript 
option.source = {
   "language":"en",
   "domain":"wikipedia",
   "article":"Water",
   "absolutelinks":true 
}
```
