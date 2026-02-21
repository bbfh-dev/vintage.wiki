Vintage can optionally use [Smithed Weld](https://weld.smithed.dev/) that needs to be [manually installed](https://docs.smithed.dev/weld/#local-usage) on your system to merge with **other packs known as libraries**.

<!-- vim-markdown-toc GFM -->

* [File structure](#file-structure)
* [Manual](#manual)
* [Automatic](#automatic)

<!-- vim-markdown-toc -->

# File structure

Must be `.zip` or `.json` files inside of `libs/data_packs` and/or `libs/resource_packs`.

<table>
<tr><td>🎯 Example</td></tr>
<tr><td>

```
libs
├── data_packs
│   ├── pack1_DP.json
│   ├── pack2_DP.zip
│   └── pack3_DP.zip
└── resource_packs
    └── pack1_RP.zip
```

</td></tr>
</table>

# Manual

Any `.zip` files inside of a `libs/data_packs` or `libs/resource_packs` directories will be merged as-is.

# Automatic

Vintage can automatically download and remove libraries based on namespaces used in the code.

Simply create a `<namespace>.json` file with a `download` field pointing to the file download URL.

<table>
<tr><td>🎯 Example</td></tr>
<tr><td>

```jsonc
// libs/data_packs/bs.---.json
{
    "download": "https://github.com/mcbookshelf/bookshelf/releases/download/v3.2.2/%[namespace]-1.21.11-v3.2.2.zip"
}
```

</td></tr>
</table>

> [!NOTE]
> Namespace can use `---` to match any sequence of characters. `%[namespace]` can then be used to reference the matched namespace in the URL.

Once a library has been added, Vintage will modify this file to list the installed dependencies:

<table>
<tr><td>📦️ Output</td></tr>
<tr><td>

```json
{
    "download": "https://github.com/mcbookshelf/bookshelf/releases/download/v3.2.2/%[namespace]-1.21.11-v3.2.2.zip",
    "installed": [
        "bs.id-1.21.11-v3.2.2.zip",
        "bs.math-1.21.11-v3.2.2.zip"
    ]
}
```

</td></tr>
</table>

If a namespace is no longer referenced, Vintage will append `.disabled` to the file name to prevent it from being merged into the output.

> [!NOTE]
> `--delete-unused-libs` can be used to automatically delete all `*.disabled` libraries.
