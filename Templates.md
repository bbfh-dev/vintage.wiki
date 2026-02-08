Templates allow for data-driven and programmatic code generation.

Define a template by creating a `manifest.json` file inside of `templates/<your_template_id>` directory.

<table>
<tr><td>🎯 Example</td></tr>
<tr><td>

```jsonc
// File: templates/my_template/manifest.json
{                                                                      
    "$schema": "https://bbfh.me/vintage/template_manifest_schema.json",
    "type": "generator"
}
```

</td></tr>
</table>

<!-- vim-markdown-toc GFM -->

* [Generator Templates](#generator-templates)
    * [Generator Manifest](#generator-manifest)
    * [Generator Iterators](#generator-iterators)
    * [Generator Definitions](#generator-definitions)
* [Inline Templates](#inline-templates)
* [Collector Templates](#collector-templates)

<!-- vim-markdown-toc -->

# Generator Templates

As the name suggests, it generates files based on a list of definitions.

## Generator Manifest

Use `generator` type with an optional [`iterators` field](#generator-iterators).

<table>
<tr><td>🎯 Example</td></tr>
<tr><td>

```jsonc
// File: templates/my_template/manifest.json
{                                                                      
    "$schema": "https://bbfh.me/vintage/template_manifest_schema.json",
    "type": "generator",
    "iterators": {
        "color": ["red", "green", "blue", "white"],
        "material": [
            ["oak", "oak_planks"],
            ["spruce", "spruce_planks"],
            ["stone", "stone_bricks"],
        ]
    }
}
```

</td></tr>
</table>

## Generator Iterators

Iterators are used to create generated definitions. Using the example above, we are able to define `%[color]_%[material]_couch.json` that will output a couch for every combination of `color` and `material` iterators, or `%[color]_wool` to define wool of every `color`, etc.

> [!NOTE]
> In the example above, `iterators.material` is an array of arrays, so we can access different elements using `%[material.<index>]` (defaults to 0).
>
> e.g. `%[material.1]` would output `oak_planks`, `spruce_planks`, etc.

## Generator Definitions

Create `.json` files inside of `definitions/` directory. The file names can optionally use [defined iterators](#generator-iterators). The file name will be available as an `%[id]` [variable](./Variables).

The contents of that file can contain any keys and values. Each key will be available as a variable for substitution.

<table>
<tr><td>🎯 Example</td></tr>
<tr><td>

```jsonc
// File: templates/my_template/definitions/my_item.json
{                                                                      
    "key1": "Hello World!",
    "recipe": [
        {
            "id": "bread",
            "count": 5
        }
    ]
}
```

</td></tr>
</table>

# Inline Templates

...

# Collector Templates

...
