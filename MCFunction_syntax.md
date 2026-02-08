Vintage introduces new syntax to `.mcfunction` files.

If you're looking for a compatible syntax-highlighting tool check out [tree-sitter-mcfunction](https://github.com/bbfh-dev/tree-sitter-mcfunction). However, most tools like [Spyglass MC](https://spyglassmc.com/) should still work to a certain extent.

<!-- vim-markdown-toc GFM -->

* [🔖 Definitions](#-definitions)
* [Relative resources](#relative-resources)
* [Inline functions](#inline-functions)
* [Template invocations](#template-invocations)

<!-- vim-markdown-toc -->

# 🔖 Definitions

1. **Resource** — A Minecraft resource path, e.g. `example:my/path/here`.
1. **Indentation** — A repeating sequence of tab (`\t`) or space (` `) characters. Any number of space characters can be used for a single unit of indentation, but it must be consistent throughout the document.

______________________________________________________________________

# Relative resources

Any `./` characters will be expanded to the resource[⁽¹⁾](#-definitions) of the current document (irrelevant of the indentation/nesting).

<table>
<tr><td>📁 Input</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction                          
function ./nested_file
```

</td></tr>
</table>

<table>
<tr><td>📦️ Output</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction                          
function example:test/nested_file
```

</td></tr>
</table>

# Inline functions

Create inline functions by adding indentation[⁽²⁾](#-definitions) to code, subsequent to any function call.

<table>
<tr><td>📁 Input</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction                          
execute as @e run function ./_my_nested_function
    say 123
    kill @s
```

</td></tr>
</table>

<table>
<tr><td>📦️ Output (1/2)</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test.mcfunction                          
execute as @e run function example:test/_my_nested_function
```

</td></tr>
</table>

<table>
<tr><td>📦️ Output (2/2)</td></tr>
<tr><td>

```mcfunction
# File: data/example/function/test/_my_nested_function.mcfunction      
say 123
kill @s
```

</td></tr>
</table>

> [!NOTE]
> Vintage requires that the "parent" line ends with `function <resource>`, this implies that even comments can be used to define functions.
>
> This can be used to create functions without necessarily calling them.
>
> 📁 **Input**:
>
> ```mcfunction
> # File: data/example/function/test.mcfunction
> # function example:create/this/but/dont/call/here
>     say 123
> ```
>
> 📦️ **Output (1/2)**:
>
> ```mcfunction
> # File: data/example/function/test.mcfunction (empty)
> ```
>
> 📦️ **Output (2/2)**:
>
> ```mcfunction
> # File: data/example/function/create/this/but/dont/call/here.mcfunction
> say 123
> ```

# Template invocations

[Inline templates](./Templates#inline-templates) can be called by using `#~><name> <args?...>` syntax.

<table>
<tr><td>🎯 Example</td></tr>
<tr><td>

```mcfunction
#~>for @s tmp ..5
    say 123

# This will call template "for" with arguments ["@s", "tmp", "..5"] and nested line ["say 123"].
```

</td></tr>
</table>
