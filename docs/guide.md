# Using nib

## Starting

    nib                     pick a file from this folder
    nib FOLDER              pick one from that folder
    nib FILE[:LINE]...      open files
    git diff | nib -        open what another program prints

Plain `nib` lists the files in the folder. Type the start of a name, or pick with the arrows or a click;
folders open in the list. Esc closes the list and leaves the folder's tree in the files panel.

![The list of files that plain nib starts with](images/start.png)

Each file opens in a tab. A file that does not exist yet is made when you save it. `nib notes.md:15`
starts at line 15, and `nib notes.md:15:3` at its third character. Without a line, a file opens where
the cursor was when you last closed it.

## Mouse

Click to place the cursor, drag to select, and turn the wheel to scroll. Double-click selects a word
and triple-click a line; keep dragging to add more of them. Right-click for the menu.
Click the tabs, the `×` on a tab, the files, the bottom bar, and the segments on the right to jump
through the file. The `+` after the tabs has a menu to open a file, make a new one or save under another
name, to search the folder, show its tree, split the view or wrap lines. Click the position in the bottom
right, such as `15:18`, to go to a line. Drag selected text to move it, and drag a tab to another place.
Most terminals still select text their own way while you hold Shift.

## Shortcuts

| Key | Does | Key | Does |
|---|---|---|---|
| Ctrl+S | save | Ctrl+X | cut |
| Ctrl+F | find | Ctrl+C | copy |
| Ctrl+Z | undo | Ctrl+V | paste |
| Ctrl+Y | redo | Ctrl+D | duplicate line |
| Ctrl+B | show or hide files | Ctrl+K | delete line |
| Ctrl+A | select all | Ctrl+R | replace |
| Ctrl+Left, Ctrl+Right | move by word | Ctrl+Q | quit |
| Tab | indent the selected lines | Shift+Tab | unindent them |
| Ctrl+O | open a file | Ctrl+N | new file |
| Alt+S | save as | Ctrl+G | go to line |
| Ctrl+/ | comment or uncomment lines | Alt+Up, Alt+Down | move lines |
| Ctrl+Home, Ctrl+End | start or end of the file | Ctrl+Backspace, Ctrl+Delete | erase a word |
| Alt+1 to Alt+9 | go to that tab | Alt+Left, Alt+Right | tab before or after |
| Ctrl+E | select the next same word too | Ctrl+] | jump to the matching bracket |
| Alt+F | find in all files of the folder | Alt+B | show or hide the folder tree |
| Ctrl+\ | split or unsplit the view | F6 | go to the other side |
| Ctrl+Space | complete the word | F2 | rename the file |
| Alt+Z | wrap long lines or not | | |

Arrows, Home, End, Page Up and Page Down move the cursor; Shift selects. Esc closes the menu or find.
Ctrl+Shift+Left and Ctrl+Shift+Right select by word.
In find, Enter or Down goes to the next match, Shift+Enter or Up to the one before.

Ctrl+R, or `replace` next to the match count, opens a second row for the new text. Tab switches
between the two rows. In the second one Enter replaces the current match and goes to the next, and
Alt+A replaces all of them, which one undo takes back.

While finding, Alt+C matches case, Alt+W finds whole words only, and Alt+R takes the text as a regular
expression. The buttons `Aa`, `word` and `.*` do the same. With a regular expression, `$1` in the new
text is what the first group matched.

Ctrl+E selects the word at the cursor, and each time after that the next place with the same text. What
you type then goes in at all of them. Esc goes back to one cursor.

Alt+F, then Enter, lists the lines with a match in the folder and the folders in it. Up, Down and Enter,
or a click, go to one. Alt+F again brings the list back.

Ctrl+O, Ctrl+N and Alt+S ask for a path and list what is in its folder. Keep typing to narrow the list.
Tab completes the name, Up and Down pick from the list, Enter opens, and a click does both. `~` is your
home folder. Type a dot to see hidden files.

### The folder tree

Alt+B, or a click on a folder name in the files panel, shows the tree of that folder. Click a folder to
open or close it, `..` to go up, and the name at the top to go back to the files you opened. Right-click
a file or folder to rename it, move it to the trash, or make a new file there. The trash is the one your
desktop uses, so you can put things back from there.

### Two files side by side

Ctrl+\ shows the next tab on the right. A click or F6 goes to the other side, and a tab opens on the
side you are on. Ctrl+\ again keeps only the side you are on.

### Marks beside the line numbers

In a git repository a line has a mark when it is new, an amber one when it changed, and a small red one
when lines below it are gone. nib compares with what is staged, or else with the last commit.

### Ctrl+Shift+Left and Right in kitty

kitty uses these keys to switch its own tabs, so they do not reach nib. Add this to
`~/.config/kitty/kitty.conf` and reload it with Ctrl+Shift+F5. Outside editors the keys still switch tabs.

    map --when-focus-on var:in_editor kitty_mod+left
    map --when-focus-on var:in_editor kitty_mod+right

### On macOS

The shortcuts use Ctrl, as on Linux. Those with Alt need a terminal that sends Option as Alt, such as
`macos_option_as_alt yes` in kitty, or "Use Option as Meta key" in Terminal. macOS itself uses Ctrl with the
arrows to switch spaces; that can be turned off in its keyboard settings.

## Keeping your work

- **Another program changes an open file:** nib shows the new text when you come back to its window,
  if the terminal reports that. With unsaved changes it says `● changed, also on disk` instead, and
  saving asks whether to overwrite the file or reload it. Undo takes back a reload.
- **The terminal closes or nib is killed:** nib keeps a copy of unsaved text, written about 0.3
  seconds after an edit (and a second later for each megabyte). Open the file again and nib asks
  whether to restore it. Go on working and it asks again the next time. Copies are in
  `~/.local/state/nib`, or `$XDG_STATE_HOME/nib`, where only you can read them, or in
  `%LOCALAPPDATA%\nib` on Windows. Saving, discarding or undoing the changes removes the copy.

### Files only root may write

When a file needs root, saving asks whether to use `sudo`. nib then leaves the screen for a moment and
sudo asks for your password itself; nib never sees it. The file keeps its owner and permissions. If it
does not work, nib comes back with your text and says so.

## Settings

Alt+`,` opens the settings, and so does the menu behind the `+`. Click a value, or go there with the arrows
and change it with Left, Right or Enter. Tab goes to the next group. Each change counts right away, except
for the mouse, what nib starts with and whether the files panel is open at the start. Esc closes the page.

![The settings page](images/settings.png)

To change a shortcut, click it or press Enter on it, and then press the new keys. nib refuses keys that
already do something else.

The page writes to `~/.config/nib/config.toml`, or `%APPDATA%\nib\config.toml` on Windows, and leaves the
comments and other lines there as they are. You can also edit that file yourself; nib reads it when it
starts. Everything in it is optional. These are the defaults:

```toml
# Look
theme = "ink"            # ink, paper, slate, contrast, or system for what fits the terminal
code_colors = false      # false: bold keywords and dimmed comments only
cursor = "block"         # block, bar or underline
cursor_blink = false
current_line = false     # a background behind the line with the cursor
line_numbers = true
show_blanks = false      # dots for spaces and arrows for tabs
ruler = 0                # a line at this column, up to 500; 0 for none

# Editing
tab = 4                  # 1 to 16
indent = "spaces"        # or tabs, in files that have no indents yet
wrap = false
auto_close = false       # type the closing bracket or quote too
clean_on_save = false    # strip blanks at line ends, and end the last line

# Files
auto_save = "off"        # off, pause or leave
start = "files"          # files, empty or last
hidden_files = false     # in the list of files and the folder tree

# Mouse and window
mouse = true
wheel_lines = 3          # 1 to 20
cursor_margin = 0        # lines to keep in sight above and below the cursor, up to 20
panel = "auto"           # the files panel at the start: auto, open or closed
panel_side = "left"      # or right
panel_width = 21         # 17 to 60
```

If a setting is wrong, nib names it in the bottom bar, and the settings page changes nothing until you fix it.

### Saving by itself

With `auto_save = "pause"` nib saves one second after the last change. With `"leave"` it saves a file when you
go to another tab or window, close it or quit. It only saves files that are already on disk, and never over a
change by another program: then the file stays marked as changed until you decide. `clean_on_save` only counts
when you save yourself.

### What nib starts with

This is about `nib` without a file or folder behind it: `files` shows the list of files, `empty` an empty text,
and `last` opens the files from last time. For `last`, nib keeps their paths next to the
copies of unsaved text.

### One kind of file

With a file open, the first row of the settings page switches between all files and files like this one. In the
settings file, that is a section with the ending of the name, or with the whole name if it has no dot:

```toml
[files.md]
wrap = true

[files.yaml]
tab = 2

[files.makefile]
indent = "tabs"
```

This works for `line_numbers`, `show_blanks`, `ruler` and everything under Editing.

### Your own colors

Each theme keeps its own changes. On the settings page, click a color and type a new one, or click `reset` to
go back to that of the theme.

```toml
[colors.ink]
back = "#101010"
keyword = "#e0a040"
```

| Name | What has the color |
|---|---|
| `back`, `ink`, `dim` | the background, text, and dimmed text such as comments |
| `line` | lines between the parts of the screen, and the ruler |
| `hover` | what is under the pointer, and the current line |
| `hit` | matches |
| `empty` | the rest of the scroll bar |
| `red` | delete in menus, and the mark for removed lines |
| `amber` | changed files and lines |
| `on_dim` | dimmed text on a solid row |
| `keyword`, `string`, `number`, `type`, `function` | code, with `code_colors` on |

### The bottom bar and the shortcuts

```toml
[buttons]
settings = true
undo = false

[keys]
save = "ctrl+s"
find = "ctrl+f"
```

The buttons are `save`, `open`, `find`, `undo`, `redo`, `files`, `split`, `settings` and `theme`.

The other names under `[keys]` are `replace`, `undo`, `redo`, `files`, `cut`, `copy`, `paste`, `duplicate`,
`delete`, `select_all`, `quit`, `open`, `new`, `save_as`, `go_to`,
`comment`, `select_next`, `bracket`, `complete`, `split`, `other_side`, `find_in_folder`, `toggle_wrap`, `tree`,
`rename`, `settings` and `trash`, which has no key of its own.

## Clipboard

macOS and Windows have one clipboard, which nib uses. On Wayland nib uses `wl-copy` and `wl-paste`, on X11 `xclip`. Without them it asks the terminal to
copy (OSC 52, which not every terminal allows), and Ctrl+V pastes what was last copied in nib. The
terminal's own paste works everywhere.

## Limits

- Without focus reports from the terminal, nib only notices changes by other programs when you save.
  In tmux those reports need `set -g focus-events on`.
- In terminals without the kitty keyboard protocol, Ctrl+Backspace arrives as plain Backspace or not at all.
- Saving with sudo writes over the file in place, so a power cut at that moment can damage it. nib's own
  copy of the text is still there then.
- What you typed in the last moment before nib is killed can be lost.
- A copy of unsaved text stays in its folder until you open that file again.
