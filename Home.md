# 📀 Vintage Wiki

<!-- vim-markdown-toc GFM -->

* [The CLI](#the-cli)
    * [Installation](#installation)
        * [Method 1: Pre-built binaries](#method-1-pre-built-binaries)
        * [Method 2: Install from source](#method-2-install-from-source)
    * [Usage](#usage)

<!-- vim-markdown-toc -->

# The CLI

## Installation

### Method 1: Pre-built binaries

1. Download the [latest release](https://github.com/bbfh-dev/vintage/releases/latest) for your OS and architecture.
2. (Optionally) Make it discoverable in your `$PATH`.

### Method 2: Install from source

1. Install [Go](https://go.dev/) if you haven't already.
2. Run `go install github.com/bbfh-dev/vintage@latest`

## Usage

Refer to `vintage --help` for usage information.

```
vintage

Minecraft data-driven vanilla data & resource pack development kit with minimum boilerplate and abstraction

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
