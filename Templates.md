Templates allow for data-driven and programmatic code generation.

Define a template by creating a `manifest.json` file inside of `templates/<your_template_id>` directory.

For example:

```jsonc
// templates/my_template/manifest.json
{
    "$schema": "https://bbfh.me/vintage/template_manifest_schema.json",
    "type": "generator"
}
```

<!-- vim-markdown-toc GFM -->

* [Substitution](#substitution)
* [Generator Templates](#generator-templates)
    * [Generator Manifest](#generator-manifest)
    * [Generator Definitions](#generator-definitions)
* [Inline Templates](#inline-templates)
* [Collector Templates](#collector-templates)

<!-- vim-markdown-toc -->

# Substitution

Any `%[<variable>]` pattern will be replaced with the referenced variable value. That value **must be a string**, with only 1 exception:

In JSON files, if a string contains `%[<variable>]` and nothing else, then the value can be of any type.

The `<variable>` may contain a [JSON query](https://github.com/tidwall/gjson/blob/master/SYNTAX.md).

<table>
<tr><td>📁 Input (Definition file)</td></tr>
<tr><td>

```jsonc
// definitions/my_definition.json
{
    "key1": "Hello World!",
    "key2": {
        "abc": true
    }
}
```

</td></tr>
</table>

<table>
<tr><td>📁 Input (Some other file)</td></tr>
<tr><td>

```json
{
    "example": "%[key2]"
}
```

</td></tr>
</table>

<table>
<tr><td>📦️ Output</td></tr>
<tr><td>

```json
{                                                 
    "example": {
        "abc": true
    }
}
```

</td></tr>
</table>

# Generator Templates

As the name suggests, it generates files based on a list of definitions.

## Generator Manifest

Use `generator` type with an optional `iterators` field that can either be an **array of strings** or **array of string arrays**.

Iterators are used to create generated definitions. Using the example below, we are able to define `%[color]_%[material]_couch.json` that will output a couch for every combination of `color` and `material` iterators, or `%[color]_wool` to define wool of every `color`, etc.

> [!NOTE]
> `iterators.material` is an array of arrays, so we can access different elements using `%[material.<index>]` (defaults to 0).

```jsonc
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

## Generator Definitions

Create `.json` files inside of `definitions/` directory. The file names can optionally use [defined iterators](##generator-manifest). The file name will be available as `%[id]` variable.

The contents of that file can contain any keys and values. Each key will be available as a variable for substitution.

# Inline Templates

...

# Collector Templates

...
