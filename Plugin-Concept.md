The plugin concept allows to add additional features to `wtf_wikipedia` without touching the source code. The benefit of plugins is, that the evolution of the underlying `wtf_wikipedia` and the plugins can be performed independently and requires no forking and merging into the underlying `wtf_wikipedia`. The `wtf_wikipedia` plugins require an update if the the interface for generating plugins changes or the structure of the parse nodes in the Abstract Syntax Tree (AST) has e.g. new nodes, that must be handled also from the plugin.

## How to add Plug-ins to `wtf_wikipedia`
Plugins I stored in the Ford plug-in. Analyse the plug-in of the HTML export and adapter plug into your preferred file format as output. If you want to analyse the structure of exported format you can try the [online converter](https://www.pandoc.org/try) based on [Pandoc by John MacFarlane](https://www.pandoc.org).

## Update Plug-ins
Assume you have created a plug-in with the name `wtf_my_plugin` on GitHub. Update your plug-in as usual with the standard `git` procedures.
Now you can install your plugin after an `npm publish` for plug-in `wtf_my_plugin` and install the module `wtf_wikipedia` and require the plugin of the repository `wtf_my_plugin` in the following way, by extending the `wtf` with the method `extend()`: 

## Update `wtf_wikipedia` with your own plugins

## Create and share new plugins on GitHub or GitLab

## List of available 3rd-Party Plugins