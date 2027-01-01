<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logos/nib-on-ink.svg">
  <img src="logos/nib-on-paper.svg" alt="nib: a pen made of lines of text above the name" height="180">
</picture>

**A small text editor for the terminal that you can use with the mouse.**

[![CI](https://github.com/MAYO597/nib/actions/workflows/ci.yml/badge.svg)](https://github.com/MAYO597/nib/actions/workflows/ci.yml)
[![License: GPL v3](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE)
[![Written in Blood](https://img.shields.io/badge/written%20in-Blood-b23a2a.svg)](https://github.com/anomalyco/blood)

[Features](#features) · [Install](#install) · [Usage](#usage) · [Guide](docs/guide.md) · [Contributing](CONTRIBUTING.md)

</div>

![nib with three files open, changed lines marked beside the line numbers](docs/images/editor.png)

nib is for quick edits to configs, scripts and notes. Click, drag and scroll as in a desktop editor, or use
the shortcuts you already know: Ctrl+S saves, Ctrl+Z undoes, Ctrl+F finds.

## Features

- **Mouse everywhere.** Click to place the cursor, drag to select or to move text, right-click for a menu.
- **Tabs, a folder tree and a split view.** Open several files and see two of them side by side.
- **Find and replace.** Match case, whole words or a regular expression, in one file or a whole folder.
- **Several cursors.** Ctrl+E selects the next same word, and you type in all places at once.
- **Git marks.** Added, changed and removed lines are marked beside the line numbers.
- **Careful with your work.** Unsaved text survives a crash, and nib notices when another program changes a file.
- **Quiet looks.** Code is coloured with bold and dimmed text only, on a dark or a light theme.

| Two files side by side | Find in a folder |
|---|---|
| ![Split view](docs/images/split.png) | ![The results of a search in a folder](docs/images/search.png) |

## Install

nib runs on Linux. This branch adds macOS 15 or newer on Apple silicon, and Windows 10 and 11. **Nobody has used
it there yet.** Build it on the system it is for; on Windows that also needs the MSVC C++ Build Tools and the
Windows SDK.

There are no ready-made downloads yet, so you build it yourself. You need
[Blood](https://github.com/anomalyco/blood#install) 0.0.30 and Clang 16 or newer.

```sh
git clone https://github.com/MAYO597/nib.git
cd nib
blood build nib.main -o ./nib
install -Dm755 nib ~/.local/bin/nib
```

## Usage

```sh
nib                     # pick a file from this folder
nib FOLDER              # pick one from that folder
nib notes.md:15         # open a file at line 15
git diff | nib -        # open what another program prints
```

The shortcuts to start with:

| Key | Does | Key | Does |
|---|---|---|---|
| Ctrl+S | save | Ctrl+O | open a file |
| Ctrl+F | find | Ctrl+R | replace |
| Alt+F | find in the folder | Alt+B | folder tree |
| Ctrl+E | select the next same word | Ctrl+\ | split the view |
| Ctrl+Z | undo | Ctrl+Q | quit |

The [guide](docs/guide.md) has all shortcuts, the settings and the known limits.

## Settings

nib reads `~/.config/nib/config.toml`. Everything in it is optional:

```toml
theme = "ink"        # ink, paper or system
wrap = false
auto_close = false   # type the closing bracket or quote too

[keys]
save = "ctrl+s"
```

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to build and
test nib, and [docs/design.md](docs/design.md) why it behaves as it does.

## License

nib is free software under the [GNU General Public License, version 3](LICENSE).
