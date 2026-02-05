Vintage introduces new syntax to `.mcfunction` files.

If you're looking for a compatible syntax-highlighting tool check out [tree-sitter-mcfunction](https://github.com/bbfh-dev/tree-sitter-mcfunction). However, tools like [Spyglass MC](https://spyglassmc.com/) should still work to a certain extent.

<!-- vim-markdown-toc GFM -->

* [Definitions](#definitions)
    * [Indentation](#indentation)
* [Inline functions](#inline-functions)

<!-- vim-markdown-toc -->

# Definitions

## Indentation

A repeating sequence of tab (`\t`) or space (` `) characters.
Any number of space characters can be used for a single unit of indentation, but it must be consistent throughout the document.

------------------

# Inline functions

Create inline functions by adding [indentation](##indentation) to code, subsequent to a function call.

> [!NOTE]
> Vintage requires that the "parent" line ends with `function <resource>`, this implies that comments can be used to define functions without calling them at the same place.
>
> ```mcfunction
> # function example:create/this/but/dont/call/here
>     say 123
> ```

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
