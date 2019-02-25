The following [[main HTML files|main-html-files]]

- `.../edoc/view.html?`
- `.../edoc/query.html?`
- `.../edoc/search.html?`
- `.../edoc/start.html?`

all use the same parameters to identify a file or project:
- project: `ed`
- file: `id`

If both `ed` and `id` are present, the `id` parameter will take precedence. To avoid surprises, you should ensure that only one is used in any page call, though.