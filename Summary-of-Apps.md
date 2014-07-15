**ergm-flomarriage**
* specifically for flomarriage network (within florentine dataset)
* available ergm terms: `edges`, `triangle`, `nodecov(wealth)`
* attributes in dropdown menus are static
* no plots in diagnostics tab

**ergm-mesa**
* specifically for faux.mesa.high network
* available ergm terms: `edges`, `gwesp`, `degree`, `nodematch`
* uses dynamic UI to specify attributes of network and when options appear
* only allows numeric attributes as sizing option
* node sizes are scaled
* plot coordinates fixed (to avoid replotting for each display option)
* no plots in diagnostics tab

**ergm-common** 
* various sample networks are available
* navbar instead of tabs for cleaner, more open interface
* dynamically retrieves vertex attributes for plotting options
* only allows numeric attributes as sizing option
* node sizes are scaled
* plot coordinates fixed
* [ergm common terms](http://statnet.csde.washington.edu/EpiModel/nme/2014/d2-ergmterms.html) are available
* can detect whether to show terms for directed or undirected network
* future: will detect whether network is directed/bipartite/independent and show correct terms
* future: conditional panels for each term that requires additional arguments
