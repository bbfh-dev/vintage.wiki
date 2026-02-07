Vintage can optionally use [Smithed Weld](https://weld.smithed.dev/) that needs to be [manually installed](https://docs.smithed.dev/weld/#local-usage) on your system to merge with other packs known as libraries.


<!-- vim-markdown-toc GFM -->

* [File structure](#file-structure)
* [Manual dependencies](#manual-dependencies)
* [Automatic dependencies](#automatic-dependencies)

<!-- vim-markdown-toc -->

# File structure

```
libs
├── data_packs
│   ├── file1.json
│   ├── file2.zip
│   └── file3.zip
└── resource_packs
    └── file1.zip
```

# Manual dependencies

Manual dependencies are `.zip` files inside of a `libs/data_packs` or `libs/resource_packs` directory, the pack will simply be merged as-is.

# Automatic dependencies

Vintage can automatically download and remove dependencies based on namespaces used in the code.

Simply create a `<namespace>.json` file with a `download` field pointing to the file download URL.

> [!NOTE]
> Namespace can use `*` to match any sequence of characters. `%[namespace]` can be used to reference the matched namespace in the URL.

```json
{
    "download": "https://github.com/mcbookshelf/bookshelf/releases/download/v3.2.2/%[namespace]-1.21.11-v3.2.2.zip"
}
```

Once a library has been added, Vintage will modify this file to list the installed dependencies:
```json
{
    "download": "https://github.com/mcbookshelf/bookshelf/releases/download/v3.2.2/%[namespace]-1.21.11-v3.2.2.zip",
    "installed": [
        "bs.id-1.21.11-v3.2.2.zip",
        "bs.math-1.21.11-v3.2.2.zip"
    ]
}
```

If a namespace is no longer referenced, Vintage will append `.disabled` to the file name to prevent it from being merged into the output.

> [!NOTE]
> `--delete-unused-libs` can be used to automatically delete all `*.disabled` libraries.
