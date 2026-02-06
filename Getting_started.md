Use [CLI / init](./CLI#init) to initialize a new project.

<!-- vim-markdown-toc GFM -->

* [Fields](#fields)
    * [Name](#name)
    * [Minecraft](#minecraft)
    * [Version](#version)
    * [Dependencies](#dependencies)

<!-- vim-markdown-toc -->

# Fields

This section describes various fields of `meta` object inside of the `pack.mcmeta` file.

## Name

Must be a `string`. This value will be used inside of the generated `.zip` file.

## Minecraft

Must be either a `string` or an object containing `min` & `max` fields.

It is used to generate `pack_format` and related fields inside of `pack.mcmeta` files.

> [!NOTE]
> The version must be supported by Vintage. If you want to use a version that isn't yet supported, provide `pack.pack_format` manually and append `-custom` to the version
> ```jsonc
> {
>     "pack": {
>         "pack_format": 100.0
>     },
>     // ...
>     "meta": {
>         // ...
>         "minecraft": "26.1-custom"
>     }
> }
> ```

```jsonc
{
    // ...
    "meta": {
        // ...
        "minecraft": {
            "min": "1.20",
            "max": "1.21.1"
        }
    }
}
```

## Version

Must be a `string`. This value will be used inside of the generated `.zip` file.

It is recommended to use semver; **do not prepend "v", as it's going to be added automatically**

## Dependencies

Must be an array of objects.
