**NB: If after upgrading to `gollum 3.1` your wiki is unexpectedly using the page's file path as its title, please use the `--h1-title` command line option. Before `3.1`, gollum was [erroneously using the `--h1-title` logic](https://github.com/gollum/gollum/issues/888) even if the option was not passed.**

By default, a page's title will be the same as the complete file path (minus the file extension) to the page in the repository (e.g. `/mordor/Sauron`). This behavior can be changed by passing the `--h1-title` command line option. In that case, the first `<h1>` on the page will be promoted to be the page's title. So for example, a markdown page containing the following:

```markdown
# This is my title
# This is the first h1 that will be displayed
```

...will have `This is my title` as title. The first header rendered in the page's text will be `This is the first h1 that will be displayed`.