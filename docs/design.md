# How nib behaves, and why

Small decisions that are easy to trip over when you change the code.

- The files panel lists the files opened since nib started, grouped by folder. A file stays there
  after its tab is closed, so a click opens it again.
- The panel starts hidden in a window narrower than 72 columns, and is never drawn when it would leave
  less than 20 columns for the text.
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
- Tab inserts spaces, or a tab in a file that indents with tabs. With text selected, even part of a
  line, it indents the whole lines instead. Shift+Tab without a selection unindents the current line.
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
  longer than the window. Alt+Z lasts until you quit.
- Copy with several selections joins them with line breaks. Pasting as many lines as there are cursors
  puts one at each.
- Finding in a folder skips hidden files, `node_modules`, links, files over 5 MB and files that are not
  text. It stops at 500 lines, 20,000 files or 200 MB, and says so. Open files are searched as they are in nib.
- The tree leaves out hidden files. A name that exists is never overwritten by renaming.
- On macOS and Windows the system moves files to its trash or recycle bin. When Windows cannot do that, it
  asks itself before it deletes for good. There is no sudo on Windows: nib only says it may not write the file.
- Inside nib paths have `/` between their parts on every system. On Windows you can type `\` as well, and
  hidden files are also those Windows marks so.
- On Linux, on another disk than the trash, nib asks whether to delete for good. It does that only with files and
  empty folders. A deleted file that has unsaved changes stays open.
- Completion offers words from the open files: first the nearest in this file, then those in others.
- `clean_on_save` leaves blanks at line ends in Markdown, where they mean a line break.
- Piped text has no name. Saving asks for one.
- Only the settings page writes the settings file. Switching the theme in the bottom bar, like Alt+Z,
  lasts until you quit.
- The settings page writes one setting at a time and then goes by what the file says, so edits made there
  by hand count from then on too. It leaves a file with a mistake alone.
- On the settings page only commands that leave the text alone work, since the text is out of sight.
- A new shortcut may not take the keys of another command, or keys that nib needs itself: Delete,
  Alt with a number, and Alt+A, C, W and R in find.
- The theme `system` follows the background colour the terminal reports, and is ink without a report.
- New files get normal permissions. An existing file is written in place when it has several hard
  links or its folder is read-only.
- nib only opens regular files with UTF-8 text.
