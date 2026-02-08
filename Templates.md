Templates allow for data-driven and programmatic code generation.

> [!CAUTION]
> Never use templates from other developers without reading their source code.
>
> Certain templates can be calling arbitrary binaries with unrecoverable side-effects.
>
> If a template contains a binary file, then it is best adviced to avoid using it. Always compile it from source yourself!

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
    * [Inline Manifest](#inline-manifest)
    * [Inline Arguments](#inline-arguments)
    * [Inline Snippets](#inline-snippets)
    * [Inline Program](#inline-program)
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

The contents of that file can contain any keys and values. Each key will be available as a [variable](./Variables) for substitution.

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

______________________________________________________________________

# Inline Templates

Inline templates are used to [extend MCFunction syntax](./MCFunction_syntax#template-invocations) with custom contents/logic/side-effects.

The template must either define a [snippet](#inline-snippets) or a [program](#inline-program) to be executed when called.

## Inline Manifest

Use `inline` type with an optional [`arguments` field](#inline-arguments).

<table>
<tr><td>🎯 Example</td></tr>
<tr><td>

```jsonc
// File: templates/my_template/manifest.json
{                                                                      
    "$schema": "https://bbfh.me/vintage/template_manifest_schema.json",
    "type": "inline",
    "arguments": [
        "name",
        "objective",
        "range"
    ]
}
```

</td></tr>
</table>

## Inline Arguments

When specified, forces `.mcfunction` files to call this template with these space-separated positional arguments. They then become available as `%[<argument_name>]` as [variables](./Variables).

When ommited, any arguments provided to the template will be provided untouched as the first argument. It is then program's responsibility to split it by space if needed.

## Inline Snippets

Snippets replace the template invocation with the specified code by creating a `snippet.mcfunction` file.

`%[...]` [variable](./Variables) can be used to insert any nested lines.

<table>
<tr><td>📁 Input (1/2)</td></tr>
<tr><td>

```mcfunction
# File: templates/my_template/snippet.mcfunction
scoreboard players set #%[name] %[objective] 0
function ./_for_%[name]
    %[...]
    scoreboard players add #%[name] %[objective] 1
    execute if score #%[name] %[objective] matches %[range] run function ./_for_%[name]
```

</td></tr>
</table>

<table>
<tr><td>📁 Input (2/2)</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction                        
#~>for x my.tmp ..5
    #~>for y my.tmp ..10
        say 123
        say "abc"
```

</td></tr>
</table>

<table>
<tr><td>📦️ Output</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction
scoreboard players set #x my.tmp 0
function ./_for_x
    scoreboard players set #y my.tmp 0
    function ./_for_y
        say 123
        say "abc"
        scoreboard players add #y my.tmp 1
        execute if score #y my.tmp matches ..10 run function ./_for_y
    scoreboard players add #x my.tmp 1
    execute if score #x my.tmp matches ..5 run function ./_for_x
```

</td></tr>
</table>

## Inline Program

Programs are arbitrary executables that generate code. It must be an executable file named `call` (any extension works).

- [Positional arguments](#inline-arguments) are provided as command-line arguments.
- Any nested lines can be read from `stdin`.
- All generated code should be written into `stdout`.
- Any errors can be written to `stderr`.
- Return a non-zero exit code for Vintage to interrupt the build process.

<table>
<tr><td>📁 Input (1/3)</td></tr>
<tr><td>

```jsonc
// File: templates/my_template/manifest.json
{                                                                      
    "$schema": "https://bbfh.me/vintage/template_manifest_schema.json",
    "type": "inline",
    "arguments": [
        "resource"
    ]
}
```

</td></tr>
</table>

<table>
<tr><td>📁 Input (2/3)</td></tr>
<tr><td>

```python
#!/bin/python
# File: templates/my_template/call.py
import sys

resource_arg = sys.argv[1]

if resource_arg == "something wrong":
    print("invalid input!", file=sys.stderr)
    sys.exit(1)

print(f"function {resource_arg} with storage minecraft:example input")

# Write nested lines without modification
for line in sys.stdin:
    print(line, end="")
```

</td></tr>
</table>

<table>
<tr><td>📁 Input (3/3)</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction
#~>my_template example:path
    say 123
```

</td></tr>
</table>

<table>
<tr><td>📦️ Output</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction
function example:path with storage minecraft:example input
    say 123
```

</td></tr>
</table>

______________________________________________________________________

# Collector Templates

...
