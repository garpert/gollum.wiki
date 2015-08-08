## MISCELLANEOUS

1. Page filenames may contain any printable UTF-8 character except space (U+0020) and forward slash (U+002F). If you commit a page with any of these characters in the name, it will not be accessible via the web interface.
2. Pages can be link/include one another with filenames but there is only a single namespace for pages, so all page filenames should be globally unique.

**TODO**: many many more limitations across different formats and not only that.

## ASCIIDOC: DIRECTIVES

There are two ways of using AsciiDoc documents with Gollum:

1. Gollum is the only tool in your chain that renders your AsciiDoc documents. In this case, you can use the Gollum macros as added functionality to your wiki.
2. Gollum is **not** the only tool in your chain that renders your AsciiDoc documents (you're also using e.g. `docbook`) and you're using Gollum as an editor for your documents. In this case, it is imperative that you limit yourself to AsciiDoc syntax - you should not be using Gollum macros.

The Asciidoc `include` directive is an example of where there is also a Gollum alternative. See #1010 for current limitations.

## RESTRUCTURED: INCLUDE DIRECTIVE

For example,

```
.. code-block:: bash
    :include: src/sample.rb
```

will not work because Gollum's philosophy at the moment is to provide its own facilities for things like this. In this very case, Gollum provides its own [include directive](https://github.com/gollum/gollum/wiki#include-other-pages).

## TODO: more and more limitations