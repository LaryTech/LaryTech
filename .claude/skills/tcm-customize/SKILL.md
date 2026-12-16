---
name: tcm-customize
description: 'Total Commander customization: button bar buttons in the button clipboard format (TOTALCMD#BAR#DATA) and internal commands (cm_..., cd, SelectFiles, OpenBar, ...) with their numbers and parameters. Use when creating, editing, checking or explaining a Total Commander button, or when choosing an internal command or its parameters.'
---

# Total Commander Customization

Sources (Total Commander wiki, retrieved 2026-12-16):

- [Button clipboard format](https://www.ghisler.ch/wiki/index.php?title=Button_clipboard_format)
- [List of internal commands](https://www.ghisler.ch/wiki/index.php?title=List_of_internal_commands) (Total Commander 11.57)

## Button Clipboard Format

When a button of a button bar is copied, the clipboard contains a specially formatted plain text that represents the button's properties. The same text can be pasted into a button bar, so buttons can be shared as plain text (e.g. on a forum).

- Each line ends with a carriage return/linefeed (CR-LF) combination.
- A null character signals the end of the data.
- Each line represents one property of the button:

| Line | Description |
|------|-------------|
| 1 | Identifier for button data: `TOTALCMD#BAR#DATA` |
| 2 | Contents of the Command field |
| 3 | Contents of the Parameters field |
| 4 | Icon file,icon index |
| 5 | Contents of the Tooltip field |
| 6 | Contents of the Start path field |
| 7 | Window state (empty: normal, `1`: minimized, `-1`: maximized) |
| 8 | Internal command number (`-1` if none) |

Example clipboard content:

```text
TOTALCMD#BAR#DATA
cmd.exe /k dir
/R
%COMMANDER_EXE%,2
Directory listing of d:\, including alternate data streams
d:\
-1
-1
```

Rules for writing a button:

- Always write all 8 lines, in this order. A field that is not used stays as an empty line; the line count and the order never change.
- Line 1 is exactly `TOTALCMD#BAR#DATA`.
- Line 4 is the icon file and the icon index, separated by a comma (e.g. `%COMMANDER_EXE%,2`).
- Line 7: leave it empty for a normal window, `1` for minimized, `-1` for maximized.
- Line 8: `-1` when the button does not run an internal command.
- When the button is saved to a file, use CR-LF line endings.

## Internal Commands

The full list of the 470 internal commands of Total Commander 11.57 (number, name, parameters, description), grouped by category, is in [`references/internal-commands.md`](references/internal-commands.md). Search it by command name, keyword or category instead of guessing a command.

Categories (number of commands): View (51), Select / unselect (46), File operation (37), Configuration (36), Miscellaneous (33), Folder tabs (33), Navigation (32), Has parameters (27), Right panel (24), Left panel (24), Active panel (22), Custom columns (20), Tools (15), Clipboard (15), FTP (9), Custom view (9), Command line (7), Network (6), Help (6), Window (4), Sort (4), Security (3), Print (3), Parallel port (3), Start menu (1).

Rules:

- **Numbers instead of names.** Positive numbers in front of commands can be used instead of the names of the commands, but not with parameters. Negative numbers are only used for translation and cannot be used this way.
- **Unnamed numbers.** Some ranges of command numbers have not all been given names. More names can be added to the `Totalcmd.inc` file to use a name instead of a number; this file is overwritten when an update of Total Commander is installed.
- **Parameters.** Only commands marked `P?` = Y in the reference accept parameters.
- **Prompt for a number.** Commands with numerical parameters also accept `?` or `?<number>` as parameter; Total Commander then prompts for a number.
- **Command modifiers.** In names such as `OpenTabs[L,R]` or `SelectFiles[L,R,T][D,B][S][U]`, the bracketed letters are optional modifiers appended to the name (e.g. `OpenTabsL`); their meaning is given in the description of each command.
- **Commands with parameters by design.** The category *Has parameters* (negative numbers, e.g. `cd`, `SelectFiles`, `OpenBar`, `cm_Wait`, `LoadList`, `SaveSelection`) groups commands that exist mainly to take parameters; they are used by name.

### Parameter Values

`<feature_switch1>`:

| Value | Effect |
|-------|--------|
| no value or `0` | Toggle the state of the feature |
| `1` | Turn the feature on |
| `-1` or `2` | Turn the feature off |

`<feature_switch2>`:

| Value | Effect |
|-------|--------|
| no value or `0` | Toggle the state of the feature |
| `1` | Turn the feature on |
| `-1` or `2` | Turn the feature off |
| `4` | Toggle the state of the feature (not permanent) |
| `5` | Turn the feature on (not permanent) |
| `6` | Turn the feature off (not permanent) |

`<sort_action>`:

| Value | Effect |
|-------|--------|
| no value or `0` | Change sorting key or sorting direction (same action as clicking a column header) |
| `1` | Change sorting key, sort in ascending order |
| `2` | Change sorting key, sort in descending order |
| `4` | Add extra sorting key (ascending order) |
| `5` | Add extra sorting key (descending order) |
| `8` | Save current sort order |
| `9` | Restore saved sort order |

`<drive_idx>`: index number of a drive in the drive button bar, or in the drive combo-box if the drive button bar is disabled.

| Value | Meaning |
|-------|---------|
| `1` to `99` | Number of the first, second, etc. drive (counted from the beginning) |
| `101` and up | Number of the first, second, etc. entry (drives and entries like Network or Documents) |
| `-1` to `-99` | Number of the first, second, etc. drive (counted from the back) |
| `-101` and down | Number of the first, second, etc. entry (counted from the back) |
