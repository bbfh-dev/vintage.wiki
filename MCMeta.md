`pack.mcmeta` files for both data & resource packs are automatically generated with the appropriate format based on supported Minecraft versions.

Check out [Getting started](./Getting_started) for more information.

<table>
<tr><td>📁 Input</td></tr>
<tr><td>

```json
{                                                 
    "pack": {
        "description": "This is my pack"
    },
    "meta": {
        "name": "example",
        "minecraft": {
            "min": "1.20",
            "max": "1.21.1"
        },
        "version": "0.1.0-alpha"
    }
}
```

</td></tr>
</table>

<table>
<tr><td>📦️ Output</td></tr>
<tr><td>

```json
{                                                 
    "pack": {
        "description": "This is my pack",
        "pack_format": 48,
        "min_format": [48, 0],
        "max_format": [94, 1]
    },
    "meta": {
        "name": "example",
        "minecraft": {
            "min": "1.20",
            "max": "1.21.1"
        },
        "version": "0.1.0-alpha"
    }
}
```

</td></tr>
</table>
