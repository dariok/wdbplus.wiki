Scripts that are used by default – XSLTs and index definitions for full text search – need to make some assumptions about the basic laoyut of a TEI file. While it is perfectly okay and in some cases even necessary for projects to use a different structure, we cannot foresee all use cases. At the same time, every exception makes index definitions and fsat searches more complex or even impossible.

If your structure differs from these assumptions, you may have to write your own XSLTs or create your own index definitions. This may also include overriding the way the search is done in `rest-search.xql`. Be careful to always also store these customizations in some place outside eXist’s configuration collection – or, even better, outside of eXist, e. g. in a git repo – as updates to wdb+ may replace your files.

The following basic assumptions have been made when writing the default XSLTs and index definitions as it was assumed these will reflect most use cases while still providing a starting point for further development without making definitions too complex.

## Semantic content is always contained within a structure
For the purpses of this rule, `front`, `body`, `back` or `div` do not count as structure. This rule applies, amongst others, to

- `salute`, which is assumed to always be within an `opener`, `closer`, or `lg`