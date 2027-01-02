# How nib behaves, and why

Small decisions that are easy to trip over when you change the code.

- The files panel lists the files opened since nib started, grouped by folder. A file stays there
  after its tab is closed, so a click opens it again.
- Unless the settings say otherwise, the panel starts hidden in a window narrower than 72 columns. It is
  never drawn when it would leave less than 20 columns for the text.
- The logo is in the bottom left corner, under the files. It makes way when the list needs the room,
  and goes away with the panel.
- The last open file cannot be closed; quit instead. Closing the current tab shows the first one.
- The question about unsaved changes uses the same row as find: Y saves, N discards, Esc cancels.
  Quitting asks for each changed file in turn. Until the last answer, Esc keeps everything open,
  though files you already saved stay saved.
- Cut and copy without a selection take the whole line.
- Find ignores the case of the letters A to Z. It starts at the first match. Find with text selected
  looks for that text, and closing find after stepping selects the match you were on.
- A right-click outside the selection moves the cursor there first.
- Tab inserts spaces, or a tab in a file that indents with tabs. The `indent` setting only counts in a file
  without any indent. With text selected, even part of a line, Tab indents the whole lines instead. Shift+Tab
  without a selection unindents the current line.
- A new line gets the indent of the line above, never more. Enter on a line with only an indent leaves
  that line empty.
- A word is letters, digits and `_`. A run of other marks, such as `--`, counts as its own word.
- Replace finds the same way as find does. Except for groups in a regular expression, it inserts the new
  text exactly as typed.
- `replace` in the find row is left out in windows under 72 columns.
- Save as is Alt+S, because many terminals cannot tell Ctrl+Shift+S from Ctrl+S.
- Save as goes on with the new file; the old one stays as it was on disk. It asks before it replaces a
  file, and refuses one that is open in another tab.
- The question about restoring unsaved text is the only one that makes way: any key or click that is not an
  answer puts it off until the next start, and the copy stays. While you pick a file, nib only mentions the
  text in the bottom bar and asks after Esc.
- Comment marks follow the kind of file, and are `#` when nib does not know it. JSON has no comments.
  Ctrl+/ uncomments only when all selected lines are comments.
- Ctrl+Backspace and Ctrl+Delete stop at the end of the line; there they only join it with the next.
- Places in the last 500 files are kept in `positions`, next to the copies of unsaved text. It holds a
  code for each path instead of the path.
- sudo writes the text through a shell, straight into an existing file. A new file belongs to root.
- Long lines scroll sideways. When they wrap, they break between words, or at the edge in a word that is
  longer than the window. Alt+Z counts for all files and lasts until you quit, or until you change that setting.
- Copy with several selections joins them with line breaks. Pasting as many lines as there are cursors
  puts one at each.
- Finding in a folder skips hidden files, `node_modules`, links, files over 5 MB and files that are not
  text. It stops at 500 lines, 20,000 files or 200 MB, and says so. Open files are searched as they are in nib.
- The tree and the file list leave out hidden files unless the settings show them. Finding in a folder always
  skips them. A name that exists is never overwritten by renaming.
- On macOS and Windows the system moves files to its trash or recycle bin. When Windows cannot do that, it
  asks itself before it deletes for good. There is no sudo on Windows: nib only says it may not write the file.
- Inside nib paths have `/` between their parts on every system. On Windows you can type `\` as well, and
  hidden files are also those Windows marks so.
- On Linux, on another disk than the trash, nib asks whether to delete for good. It does that only with files and
  empty folders. A deleted file that has unsaved changes stays open.
- Completion offers words from the open files: first the nearest in this file, then those in others.
- Code has no colors unless you turn them on, so that text stays the brightest thing on the screen.
- Saving by itself never asks anything, so it leaves out every file that would need a question: one without a
  name, one that is gone, and one that another program changed. It does not clean up either, since blanks at
  the end of a line may be halfway a sentence.
- The lines kept around the cursor count for the keyboard. A click never scrolls the text.
- The bar and underline cursors are the terminal's own. It has only one, so with several cursors the others are
  underlined.
- The paths of the open files are only written down when nib starts with them. That happens at each change,
  since a closed terminal window gives no time for it. Closing the last file with a name keeps the list.
- `clean_on_save` leaves blanks at line ends in Markdown, where they mean a line break.
- Piped text has no name. Saving asks for one.
- Only the settings page writes the settings file. Switching the theme in the bottom bar, like Alt+Z,
  lasts until you quit.
- The settings page writes one setting at a time and then goes by what the file says, so edits made there
  by hand count from then on too. It leaves a file with a mistake alone.
- On the settings page only commands that leave the text alone work, since the text is out of sight.
- A new shortcut may not take the keys of another command, or keys that nib needs itself: Delete,
  Alt with a number, and Alt+A, C, W and R in find.
- The well-known themes have their own colors, except where text would be hard to read on its background: there
  nib uses a lighter shade, mostly for comments and dimmed text. A test holds every theme to a contrast of 4.5.
- The theme `system` follows the background color the terminal reports, and is ink without a report.
- New files get normal permissions. An existing file is written in place when it has several hard
  links or its folder is read-only.
- nib only opens regular files with text. What is not Unicode counts as Windows-1252, unless it has control
  characters or bytes that Windows-1252 does not have; then it is no text. Inside nib all text is UTF-8.
- Saving never drops or replaces a character. When one does not fit the encoding nib asks, and saving by itself
  leaves the file alone.
- sudo gets a file with the bytes to write, next to the copies of unsaved text. It is gone once sudo is done.
- Folds are never written down and do not change the text. An edit inside a fold that changes the number of lines
  opens it, and so does anything that brings the cursor there.
- A bookmark moves along with its line and goes away with it. Cutting a line and pasting it loses the bookmark.
- A block of columns counts the columns on the screen, so tabs and wide characters line up. Lines that end before
  it stay out of it.
- Tab only expands a snippet when its name stands on its own right before the cursor. Leaving the places of a
  snippet, or Esc, ends it, and Tab is a normal Tab again.
- Recorded keys last until nib quits. Playing stops when nib asks something.
- Spelling is checked 0.4 seconds after the last change, only for the lines in sight, and never for the word at the
  cursor. hunspell gets each word once.
- The list of recent files holds paths as they are, unlike `positions`, since nib has to show them. It can be turned
  off.
- The preview takes the place of the other side of a split, as three columns of text are too narrow.
