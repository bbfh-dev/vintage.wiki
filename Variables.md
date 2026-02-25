Variables are defined by Vintage and can be used in the following places:

- File & directory names, e.g. `data/%[namespace]/function/load.mcfunction`.
- Inside of MCFunction files, e.g. `execute as @e run say %[id]`.
- Inside of JSON files, e.g. `"key": "%[value]_test"`.

The format is `%[<query>]`, where `<query>` must either be a [GJSON query](https://github.com/tidwall/gjson/blob/master/SYNTAX.md) or an [iterator](./Templates) using `<iterator>.<index?>`.

The value of variable must be a `string`, with the exception of [special case](#special-case).

# Special case

In JSON files, if a value is `"%[<key>]"` (with no additional leading or following text), then it can be expanded into any value.

If the key ends with a question mark `?`, then it will remove the key in the case that is isn't defined.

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
    "example": "%[key2]",
    "may_be_removed": "%[because_it_is_optional?]"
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
