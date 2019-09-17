The plugin also comes packaged with some additional built-in extended themes:

* [Docusaurus](#Docusaurus)
* [VuePress](#VuePress)
* [Gitbook](#GitBook)
* [Bitbucket](#BitBucket)

## Docusaurus

### Setup

The plugin should be run against a Docusaurus `docs` directory (installation instructions can be found at https://docusaurus.io/docs/en/installation).

### Usage

```shell
typedoc --theme docusaurus ./src --out root-directory/docs
```

### Output

Given the output path `root-directory/docs`, the resulting structure will look like:

#### Directory

```
root-directory
├── docs
│   ├── myapi
│   |   ├── classes
│   │   ├── enums
│   │   ├── interfaces
│   │   ├── index.md
│   │
└── website
    ├── sidebars.json

```

#### Sidebars

The plugin will append relevant JSON to `website/sidebars.json` so docs become available in the sidebar.

```json
{
  "typedoc-plugin-markdown": {
    "Introduction": [
      "myapi/index",
    ],
    "Classes": [
      "myapi/classes/animal"
    ],
    "Enums": [
      "myapi/enums/direction"
    ],
    "Interfaces": [
      "myapi/interfaces/squareconfig"
    ]
  }
}
```

#### Header fields 

Each page will be prepended with appropriate markdown header fields as per https://docusaurus.io/docs/en/doc-markdown#documents.

```
---
id: animal
title: Animal
sidebar_label: Animal
---
```

#### Adding links in siteconfig

Manually add the index page to headerLinks to access the api from header.

```js
headerLinks: [
  { doc: "myapi/index", label: "My API" },
],
```

## Vuepress

### Usage

```shell
typedoc --theme vuepress [args]
```

### Output

- Adds metadata to rendered Markdown.
- If the out directory is recognised as a VuePress `/docs` directory, the plugin will create
  - `.vuepress/api-sidebar.json` to be used with [sidebar](https://vuepress.vuejs.org/default-theme-config/#sidebar).
  - `.vuepress/api-sidebar-relative.json` to be used with [multiple sidebars](https://vuepress.vuejs.org/default-theme-config/#multiple-sidebars). 
  - `.vuepress/config.json`

### Examples

```js
const apiSideBar = require('./api-sidebar.json');

// Without groups
module.exports = {
  themeConfig: {
    sidebar: ['some-content', ...apiSideBar],
  },
};

// With groups
module.exports = {
  themeConfig: {
    sidebar: ['some-content', { title: 'API', children: apiSideBar }],
  },
};
```

```js
const apiSideBarRelative = require('./api-sidebar-relative.json');

// Multiple sidebars
module.exports = {
  themeConfig: {
    sidebar: {
      '/guide/': ['some-content'],
      '/api/': apiSideBarRelative,
      '/': ['other'],
    },
  },
};
```

## Gitbook

### Usage

```shell
typedoc --theme gitbook [args]
```

### Output

Adds SUMMARY.md file to generate a book's table of contents.

## Bitbucket

### Usage

```shell
typedoc ---theme bitbucket [args]
```

#### Output

Support Bitbucket specific anchor linking. 

*Note this is applicable to Bitbucket Cloud. If using Bitbucket Server please use the `--namedAnchors` argument to fix anchor links.*



