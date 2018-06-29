``` yaml
# config.yml v0.2
core:
  dist: site
  src: src
  currentNamespace: default
  modules:
    static: on
    collections: on
    alias: on
    pages: on
    mixin: on
  main:
    module: main
    options:
scan:
  order:
  - pages
  - data
  - static
  types:
  - page:
      folder: pages
      extractData: true
      rules:
      - fileMask = *.html
      - regExp = \.page\.
  - data:
      extractData: true
      rules:
      - fileMask = *.yml
      - regExp = \.data\.
  - static:
      extractData: false
      rules:
      - fileMask = *.*

modify:
  order:
  - alias
  - collections
  - loads
  - pages
  options:
  - pages:
      folder: pages
      dontCopy:
      otherAsStatic: true


builders:
  renders:
  - plain:
  - mustache:
  order:
    - static
    - pages
  static:
    folder: static
  pages:
  - noRename:
    - fileMask = index.html
  - rename:
    - ~\.page~~ # remove substring '.page' from filename
    - ~((.*)\.html)~\1/index.html~
```
