# Docusaurus

## Setup

The plugin should be run against a Docusaurus `docs` directory (installation instructions can be found at https://docusaurus.io/docs/en/installation).

## Usage

```shell
typedoc --theme markdown --platform docusaurus --out <path/to/docs/directory>  <path/to/src>
```

## Example repo

To get example running locally check out example repo https://github.com/tgreyuk/typedoc-plugin-markdown-examples

## Output

Given the output path `root-directory/docs/myapi`, the result will look like:

### Directory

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

### Sidebars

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

### Header fields 

Each page will be prepended with appropriate markdown header fields as per https://docusaurus.io/docs/en/doc-markdown#documents.

```
---
id: animal
title: Animal
sidebar_label: Animal
---
```

### Adding links in siteconfig

Manually add the index page to headerLinks to access the api from header.

```js
headerLinks: [
  { doc: "myapi/index", label: "My API" },
],
```
