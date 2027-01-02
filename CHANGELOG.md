# Changelog

## 0.3.0 (2027-01-02)

- Ten well-known themes: Gruvbox, Dracula, Catppuccin, Solarized, Tokyo Night, Nord, Kanagawa, Everforest, One Dark
  and Monokai

## 0.2.0 (2027-01-02)

The first version for Windows, for Windows 10 and 11 on x86-64. It was tried by hand on Windows 11 in Windows
Terminal, and nobody has used it on Windows 10 yet.

- One `nib.exe` that needs nothing else installed
- The Windows clipboard and the recycle bin
- Files keep their Windows line endings
- Settings in `%APPDATA%\nib`, and copies of unsaved text in `%LOCALAPPDATA%\nib`

nib can also be built on macOS 15 or newer on Apple silicon. All tests pass there, but nobody has used it yet, so
there is no download for it.

## 0.1.0 (2027-01-01)

The first public version, for Linux on x86-64 with glibc 2.36 or newer:

- Editing with the mouse and the usual shortcuts, tabs, undo and the system clipboard
- A file picker, a folder tree with rename and trash, and a split view
- Find and replace with match case, whole word and regular expressions, and find in a folder
- Several cursors, word completion, matching brackets and wrapping between words
- Git marks beside the line numbers
- Copies of unsaved text, a warning when a file changed on disk, and saving with sudo
- Four themes with colors you can change, and code in color if you want it
- A page for the settings and shortcuts, with settings for one kind of file
- Lists to search through: all commands, the files of the folder, recent files, and functions or headings
- Folding, bookmarks, blocks of columns, snippets, recorded keys, and sorting, joining and changing the case of lines
- Spell check with hunspell, and a Markdown preview
- Files in UTF-16 and Windows-1252
- Saving by itself, a ruler, visible spaces and tabs, other cursors, and a choice of what nib starts with
