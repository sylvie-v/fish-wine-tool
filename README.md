# fish-wine-tool

Entirely useless Fish CLI tool that only works if you organize your `.exe` files the way I do and saves about 4 seconds. It explains how to use it when run, and isn't that confusing. If anyone asks for a bash version in the issues tab (or comments, if that's a thing), I'll make it. 

## Prerequisites
* [fish](https://fishshell.com/) (friendly interactive shell)
* [Wine](https://www.winehq.org/)

## Setup & Requirements
* You need all your `.exe` files in a single folder. By default, the script looks in `~/exes`, though you can change that variable inside the script pretty easily.
* File extensions must be lowercase `.exe`—not `.EXE`, `.exe.txt`, or anything else. Sorry.

## Installation
Clone the repository, make the script executable, and move it to `~/.local/bin/`:

```fish
git clone https://github.com/sylvie-v/fish-wine-tool && \
chmod +x ./fish-wine-tool/wine-run && \
mv ./fish-wine-tool/wine-run ~/.local/bin/
```

Make sure `~/.local/bin/` is in your `$PATH`:

```fish
fish_add_path ~/.local/bin/
```

## Usage
Type `wine-run` into your terminal and it'll run. 

It probably has some bugs, so please report them in the Issues tab if you find any. Thanks for using this, and enjoy your negligible time save every time you run an `.exe` with Wine!

