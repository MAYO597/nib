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
| `app.blood` | everything that happens on a key or a click |
| `view.blood` | drawing the screen |
| `buffer.blood`, `cursors.blood` | the text of a file, undo, selections and several cursors |
| `prompt.blood`, `folder.blood`, `tree.blood`, `words.blood` | opening and naming files, finding in a folder, the folder tree, completion |
| `search.blood`, `marks.blood`, `paint.blood` | finding, git marks, colouring |
| `files.blood`, `memory.blood`, `sudo.blood` | reading and saving, copies of unsaved text, files only root may write |
| `config.blood`, `clipboard.blood` | settings and the clipboard |
| `path.blood`, `trash.blood`, `windows.blood` | what differs between Linux, macOS and Windows |

The tests are next to the code, in `*_tests.blood`. Most of them press keys and click on a screen in memory, so
you can copy one and change it.

## Before you open a pull request

- Add a test for what you changed.
- Read [docs/design.md](docs/design.md), and update it or the [guide](docs/guide.md) if nib now behaves differently.
- Try it in a real terminal too.

By contributing you agree that your work is published under the [GPL, version 3](LICENSE).
