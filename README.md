<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logos/nib-on-ink.svg">
  <img src="logos/nib-on-paper.svg" alt="nib: a pen made of lines of text above the name" height="180">
</picture>

A small text editor for the terminal that you can use with the mouse

[![CI](https://github.com/MAYO597/nib/actions/workflows/ci.yml/badge.svg)](https://github.com/MAYO597/nib/actions/workflows/ci.yml)

</div>

![nib with three files open, changed lines marked beside the line numbers](docs/images/editor.png)

nib is for quick edits to configs, scripts and notes. Click, drag and scroll as in a desktop editor, or use
the shortcuts you already know: Ctrl+S saves, Ctrl+Z undoes, Ctrl+F finds.

## What it does

- Click to place the cursor, drag to select or to move text, and right-click for a menu
- Keep several files open in tabs, with a folder tree, or two of them side by side
- Find and replace in a file, or find in a whole folder, also by whole word or regular expression
- Type in several places at once: Ctrl+E selects the next same word, and Alt+Shift+arrows a block of columns
- Find any command with F1, any file with Ctrl+P, and any function or heading with Ctrl+T
- Fold blocks, set bookmarks, write snippets, and record keys to play them again
- Check spelling with hunspell, and read Markdown in a preview beside the text
- See which lines are new, changed or gone since git last had them
- Change colors, layout, editing and every shortcut on a settings page in nib itself
- Get unsaved text back after a crash, and a question before nib overwrites what another program saved

Code has no colors unless you turn them on: keywords are bold and comments are dimmed. nib has four themes of
its own and ten well-known ones, such as Gruvbox, Dracula and Nord, and you can change every color in them.

| Two files side by side | Find in a folder |
|---|---|
| ![Split view](docs/images/split.png) | ![The results of a search in a folder](docs/images/search.png) |

## Install

### Linux

The [download](https://github.com/MAYO597/nib/releases/latest) is for x86-64 with glibc 2.36 or newer, such as
Debian 12, Ubuntu 24.04, Fedora 37 and later ones:

```sh
curl -LO https://github.com/MAYO597/nib/releases/download/v0.2.0/nib-0.2.0-linux-x86_64.tar.gz
tar -xzf nib-0.2.0-linux-x86_64.tar.gz
install -Dm755 nib-0.2.0-linux-x86_64/nib ~/.local/bin/nib
```

This puts it in `~/.local/bin`, which has to be in your `PATH`. nib also uses a few programs when they are there:
`wl-copy` or `xclip` for the clipboard, `git` for the marks beside the lines, and `hunspell` for spelling.

### Windows

The [download](https://github.com/MAYO597/nib/releases/latest) is for Windows 10 and 11 on x86-64. It was tried by
hand on Windows 11 in Windows Terminal; nobody has used it on Windows 10 yet. In PowerShell:

```powershell
curl.exe -LO https://github.com/MAYO597/nib/releases/download/v0.2.0/nib-0.2.0-windows-x86_64.zip
Expand-Archive nib-0.2.0-windows-x86_64.zip .
Copy-Item nib-0.2.0-windows-x86_64\nib.exe $env:LOCALAPPDATA\Microsoft\WindowsApps
```

Windows normally has that last folder in your `PATH`. `nib.exe` needs nothing else installed. It is not signed, so
Windows may warn you the first time.

### Build it yourself

You need [Blood](https://github.com/anomalyco/blood#install) 0.0.30 and Clang 16 or newer, and on Windows also the
MSVC C++ Build Tools and the Windows SDK. This is also the way to get nib on macOS 15 or newer on Apple silicon:
all tests pass there, but nobody has used it yet.

```sh
git clone https://github.com/MAYO597/nib.git
cd nib
blood build nib.main -o ./nib
install -Dm755 nib ~/.local/bin/nib
```

On Windows, build with `-o nib.exe` and copy that file to a folder in your `PATH`.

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
| Ctrl+P | open a file by a part of its name | F1 | all commands |
| Ctrl+Z | undo | Ctrl+Q | quit |

The [guide](docs/guide.md) has all shortcuts, the settings and the known limits.

## Settings

nib reads `~/.config/nib/config.toml`. Everything in it is optional:

```toml
theme = "ink"        # or another theme, such as "gruvbox"
code_colors = false
auto_save = "off"    # off, pause or leave

[files.md]
wrap = true

[keys]
save = "ctrl+s"
```

The [guide](docs/guide.md#settings) lists them all.

## Contributing

Bug reports, ideas and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to build and
test nib, and [docs/design.md](docs/design.md) why it behaves as it does.

## License

nib is free software under the [GNU General Public License, version 3](LICENSE).
