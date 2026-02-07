Vintage CLI is the official way to build and manage Vintage projects.

<!-- vim-markdown-toc GFM -->

* [Installation](#installation)
    * [Method 1: Pre-built binaries](#method-1-pre-built-binaries)
    * [Method 2: Install from source](#method-2-install-from-source)
* [Usage](#usage)
    * [Build](#build)
    * [Init](#init)

<!-- vim-markdown-toc -->

# Installation

## Method 1: Pre-built binaries

1. Download the [latest release](https://github.com/bbfh-dev/vintage/releases/latest) for your OS and architecture.
1. (Optionally) Make it discoverable in your `$PATH`.

## Method 2: Install from source

1. Install [Go](https://go.dev/) if you haven't already.
1. Run `go install github.com/bbfh-dev/vintage@latest`

# Usage

## Build

<table>
<tr><td>💻️ vintage --help</td></tr>
<tr><td>

```
Minecraft data-driven vanilla data & resource pack
development kit with minimum boilerplate and abstraction

[?] Usage:
    vintage [options...] <work-dir?>

[>] Commands:
    init
        # Initialize a new Vintage project

[#] Options:
    --help
        # Print this help message and exit
    --output, -o <string> (default: ./build)
        # Output directory relative to the pack working dir
    --zip, -z
        # Export data & resource packs as .zip files
    --debug, -d
        # Print verbose debug information
    --force, -f
        # Force build even if the project was cached
```

</td></tr>
</table>

<table>
<tr><td>🎯 Example Usage</td></tr>
<tr><td>

```bash
$ vintage -o /tmp/vintage-build --zip --debug ./examples/01_basic
```

</td></tr>
</table>

## Init

<table>
<tr><td>💻️ vintage init --help</td></tr>
<tr><td>

```
Initialize a new Vintage project

[?] Usage:
    init [options...] <work-dir?>

[#] Options:
    --help
        # Print this help message and exit
    --name, -n <string> (default: untitled)
        # Specify the project name that will be used for exporting
    --minecraft, -m <string> (default: 1.21.11)
        # Specify the target Minecraft version. Use '-' to indicate version ranges, e.g. '1.20-1.21'
    --version, -v <string> (default: 0.1.0-alpha)
        # Specify the project version using semantic versioning
    --description, -d <string>
        # Specify the project description
```

</td></tr>
</table>

<table>
<tr><td>🎯 Example Usage</td></tr>
<tr><td>

```bash
# Note that all of the flags are optional
$ vintage init ./examples/01_basic \
    --name=untitled \
    --pack-version=1.0.0 \
    --minecraft=1.21.11 \
    --description "Hello World!"
```

</td></tr>
</table>
