# Contributing to nib

Thanks for helping. For anything larger than a small fix, open an issue first, so that no work is wasted.

## Build and test

You need [Blood](https://github.com/anomalyco/blood#install) 0.0.30, which `package.blood` pins, and Clang 16 or
newer.

```sh
blood test src                  # all tests
blood check                     # types and access
blood lint                      # should show no warnings; advice is fine
blood build nib.main -o ./nib
```

Every pull request runs the same commands.

## Where things are

| File in `src/` | What it does |
|---|---|
| `main.blood` | starting, the terminal and the main loop |
| `app.blood` | the state of nib, and where the parts of the screen are |
| `commands.blood`, `chord.blood`, `menu.blood` | every command with its name and key, the keys themselves, and the menus |
| `keys.blood`, `mouse.blood` | what keys, clicks and drags do |
| `view.blood`, `text_view.blood`, `layout.blood` | drawing the screen and the text, and where each character of a file is on it |
| `buffer.blood`, `cursors.blood`, `columns.blood` | the text of a file, undo, selections, several cursors and blocks of columns |
| `lines.blood`, `folds.blood`, `pins.blood` | commands for whole lines, folding, and bookmarks; what moves along with an edit |
| `snippets.blood`, `macros.blood` | snippets, and recorded keys |
| `tabs.blood`, `panel.blood`, `tree.blood` | the open files, the split view, the files panel and the folder tree |
| `save.blood`, `ask.blood` | saving, copies of unsaved text, and the questions nib asks |
| `find_bar.blood`, `search.blood` | the find and replace rows, and the search itself |
| `prompt.blood`, `folder.blood`, `field.blood` | asking for a file, a line or a name, finding in a folder, and the line you type in |
| `pick.blood`, `symbols.blood` | the lists to pick from, and finding functions and headings |
| `words.blood`, `marks.blood`, `paint.blood` | completion, git marks, bold and dimmed code |
| `spelling.blood`, `preview.blood` | spell check, and the Markdown preview |
| `files.blood`, `encoding.blood`, `memory.blood`, `sudo.blood` | reading and writing files, what nib keeps between runs, files only root may write |
| `config.blood`, `settings.blood`, `theme.blood` | the settings file, the settings page, and the themes and their colors |
| `clipboard.blood` | the clipboard |
| `path.blood`, `trash.blood`, `windows.blood` | what differs between Linux, macOS and Windows |

Each part of the screen is drawn in the file it belongs to, such as the find row in `find_bar.blood`.

To add a command, give it a name in `Command`, a row in `standard_commands` and an arm in `App.run`, all in
`commands.blood`. The compiler points at the other places that have to know about it.

The tests are next to the code, in `*_tests.blood`. Most of them press keys and click on a screen in memory, so
you can copy one and change it.

## Before you open a pull request

- Add a test for what you changed.
- Read [docs/design.md](docs/design.md), and update it or the [guide](docs/guide.md) if nib now behaves differently.
- Try it in a real terminal too.

## Making a release

1. Set the version in `package.blood`, and give the changes in `CHANGELOG.md` a heading such as `## 0.2.0 (DATE)`.
2. Change the version in the install commands of the [README](README.md).
3. Push a tag such as `v0.2.0`. CI then tests and builds nib and puts the downloads for Linux and Windows
   on the releases page.

By contributing you agree that your work is published under the [GPL, version 3](LICENSE).
