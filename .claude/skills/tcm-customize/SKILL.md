---
name: tcm-customize
description: 'Total Commander customization: button bar buttons in the button clipboard format (TOTALCMD#BAR#DATA) and internal commands (cm_..., cd, SelectFiles, OpenBar, ...) with their numbers and parameters, and the totalcmd.exe command line parameters (/O, /T, /L=, /R=, /S=L, ...), saving and opening folder tabs, loading a file list into the left, right, source or target panel with LOADLIST / LOADLIST0 / LOADLIST:, the AskParam.exe parameter dialog, and text search with ugrep started from Total Commander. Use when creating, editing, checking or explaining a Total Commander button, when choosing an internal command or its parameters, or when starting Total Commander or Lister from a command line or script.'
---

# Total Commander Customization

Sources:

Total Commander wiki (retrieved 2026-12-16):

- [Button clipboard format](https://www.ghisler.ch/wiki/index.php?title=Button_clipboard_format)
- [Button bar](https://www.ghisler.ch/wiki/index.php?title=Button_bar) (section *Parameter*, special parameters such as [%P](https://www.ghisler.ch/wiki/index.php?title=Button_bar#%P))
- [List of internal commands](https://www.ghisler.ch/wiki/index.php?title=List_of_internal_commands) (Total Commander 11.57)
- [Command line parameters](https://www.ghisler.ch/wiki/index.php?title=Command_line_parameters)

Total Commander wiki, change lists (retrieved 2026-12-17), for *Loading a File List (LOADLIST)*:

- [9.51 - 10.00](https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_9.51_-_10.00)), [10.00 - 10.50](https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_10.00_-_10.50)), [10.50 - 10.51](https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_10.50_-_10.51)), [10.51 - 10.52](https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_10.51_-_10.52)), [11.03 - 11.50](https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_11.03_-_11.50)), [11.51 - 11.55](https://www.ghisler.ch/wiki/index.php?title=List_of_changes_(version_11.51_-_11.55))

ugrep (GitHub, retrieved 2026-12-17):

- [ugrep README and man page](https://github.com/Genivia/ugrep) (ugrep 7.8.5), summarized in `references/ugrep.md`

Total Commander forum (text supplied by the user; the pages were not opened):

- [Save more than 1 Tab configuration](https://www.ghisler.ch/board/viewtopic.php?t=48704) (example buttons for saving and opening folder tabs)
- [AskParam: Asks for command-line parameters via GUI dialog](https://www.ghisler.ch/board/viewtopic.php?t=33956&start=135) (README/tutorial written by the user Ake, kept verbatim in `references/askparam-readme.md`)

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

## Button Command Field

The Command field (line 2 of the button clipboard format) can contain:

| Kind | Content of the Command field |
|------|------------------------------|
| Program | The program to be run, including its path; fixed parameters can also be given here. The extensions `.com` and `.bat` must be given, because by default Windows only finds `.exe` |
| Internal command | One of Total Commander's internal commands (see *Internal Commands*), e.g. `cm_OpenDesktop`, `cm_OpenDrives`, `cm_OpenControls`, `cm_OpenFonts`, `cm_OpenNetwork`, `cm_OpenPrinters`, `cm_OpenRecycled` to open a virtual folder (32-bit version) |
| Change directory | `cd directory`; a file mask selects which files are shown, e.g. `cd directory\*.txt` |
| FTP connection | `cd ftp://ftp.server.com`, or `ftpopen session_name`, where `session_name` is the name configured in the FTP connect dialog box |
| Zip from list | `zipfromlist`: creates a zip file from a list of files. The Command field contains the zip file name, the Parameters field the name of the list file; the list file contains the files to be packed, one file per line |
| Subbar | A button bar file (`.bar`), added with the *Add subbar >>* button, to switch to another button bar. Circular references are allowed (bar 1 calls bar 2 calls bar 3); do not edit a bar for which a window is already open |
| Append tabs | `appendtabs tabfile.tab`: appends the folder tabs stored in `tabfile.tab` to the current tab header |
| Open tabs | `opentabs tabfile.tab`: replaces the current tabs with the tabs stored in `tabfile.tab` |

Rules:

- For a `.bat` or `.cmd` script, write the extension in the Command field (e.g. `%COMMANDER_PATH%\Tools\search.cmd`), never only the base name.

## Button Start Path Field

The Start path field (line 6 of the button clipboard format) is the path set before the program is started.

- If no path is given, the path of the source window is set.
- If the Command field is `cd drive:\directory`, the path given in the Start path field is set in the other window. This sets both paths (source and target) at the same time.

## Button Parameters

The Parameters field (line 3 of the button clipboard format) holds the command line parameters of the button. Fixed parameters must be specified directly after the file name, because otherwise, in a Drag&Drop, only the file name would be given to the program.

Special parameters:

| Parameter | Inserts into the command line |
|-----------|-------------------------------|
| `?` | As the first parameter: shows a dialog box with the following parameters before the program is started; the parameters can be changed there, or the execution can be prevented |
| `%P` | The source path, including a backslash (`\`) at the end |
| `%N` | The filename under the cursor |
| `%T` | The current target path (especially useful for packers) |
| `%M` | The current filename in the target directory |
| `%O` | The current filename without extension |
| `%S` | All selected filenames |
| `%E` | The current extension, without the leading period |
| `%%` | The percent sign |

Long and short names:

- `%N` and `%M` insert the long name; `%n` and `%m` insert the DOS alias name (8.3).
- `%P` and `%T` insert the long path name; `%p` and `%t` insert the short path name.
- The same applies to `%O` / `%o` and `%E` / `%e`.

List files: `%L`, `%l`, `%F`, `%f`, `%D`, `%d` create a list file in the TEMP directory with the names of the selected files and directories, and append the name of the list file to the command line. The list file is deleted automatically when the called program quits.

| Parameter | Content of the list file |
|-----------|--------------------------|
| `%L` | Long file names including the complete path, e.g. `c:\Program Files\Long name.exe` |
| `%l` | (lowercase L) Short file names including the complete path, e.g. `C:\PROGRA~1\LONGNA~1.EXE` |
| `%F` | Long file names without path, e.g. `Long name.exe` |
| `%f` | Short file names without path, e.g. `LONGNA~1.EXE` |
| `%D` | Short file names including the complete path, using the DOS character set for accents |
| `%d` | Short file names without path, using the DOS character set for accents |

Rules:

- Parameters are case-sensitive: the uppercase form gives the long name or path, the lowercase form the short (8.3) one; `%l` is a list file, not the short form of a single name.
- `%P` already ends with a backslash, so `%P%N` is the full path of the file under the cursor; do not insert an extra `\` between them.
- A literal `%` in the Parameters field is written as `%%`.

## Command Line Parameters

Total Commander can be called with one or two directories as command line parameters, which are set in one or both file windows. A different ini file than the default `wincmd.ini` can be specified.

Syntax:

```text
totalcmd.exe [/o] [/n] [Drive1:\Directory1 [Drive2:\Directory2]] [/i=name.ini] [/f=ftpname.ini]
totalcmd.exe [/o] [/n] [/L=Drive1:\Directory1] [/R=Drive2:\Directory2] [/i=name.ini] [/f=ftpname.ini]
```

### Paths

| Parameter | Effect |
|-----------|--------|
| `Drive:\Directory` | The first directory is loaded into the left window, the second into the right window. Always give the full path name, including the drive. To open a stored FTP connection, use `FTPOPEN:stored_ftp_name` as path |
| `LOADLIST:path\listfile.txt` | Loads a list of files/folders from the given text file into the file panel, same as the `LOADLIST0` button bar command |
| `/L=` | Sets the path in the left window |
| `/R=` | Sets the path in the right window |

Accepted path forms (besides `Drive:\Directory`):

- shares: `\\server\share\subdir` or `smb://server/share/subdir`;
- virtual folders: `shell:Folder` or `::{GUID of folder}`;
- a `.tab` file instead of a directory: loads the saved tabs, replacing the current tabs.

Loading a list file into a specific panel (left, right, source, target, new tab): see *Loading a File List (LOADLIST)*.

### Instance and Window

| Parameter | Effect |
|-----------|--------|
| `/O` | If Total Commander is already running, activates it and passes the path(s) to that instance (overrides the configuration setting for multiple windows). Optional value: `/O0` never opens a new instance (if none is running, does nothing); `/O<number>` same as `OnlyOnce=<number>` in `wincmd.ini` (positive or negative); `/O-` same as `-1`. Ignored when `/S=` is used |
| `/N` | Opens a new Total Commander window in any case (overrides the configuration setting to allow only one copy) |
| `/S` | Interprets the passed directories as source/target instead of left/right (for use with `/O`); e.g. a directory passed with `/R=` is the target directory |
| `/T` | Opens the passed directory(ies) in new tab(s); also works when Total Commander is not open yet |
| `/B` | Like `/T`, but the tab is opened in the background (not activated) in an already running program |
| `/A` | When an archive file is passed as path, does not open it: opens the directory containing the archive and places the cursor on the archive |
| `/P` (without `=`) | Opens the parent directory of the passed path and places the cursor on the last directory of the path, e.g. `/P c:\Windows\System32` goes to `c:\Windows` with the cursor on `System32` |
| `/P=` | Sets the active panel at program start: `/P=L` left, `/P=R` right (overrides `ActiveRight=` in `wincmd.ini`) |
| `/M=` | Dark mode: `0` light, `1` auto (like Windows 10 apps), `2` dark |
| `/i=name.ini` | Uses `name.ini` instead of `wincmd.ini` for the settings |
| `/F=ftpname.ini` | Uses `ftpname.ini` instead of `wcx_ftp.ini` for the settings of the built-in FTP client |
| `/d=<x>` | Delays the start of Total Commander by `<x>` seconds (for the startup folder) |

### Functions Started Without the Main Window

| Parameter | Effect |
|-----------|--------|
| `/S=C` | Starts "Compare by content", e.g. `totalcmd.exe /S=C c:\file1 d:\file2` |
| `/S=F` | Opens the "Find Files" dialog, e.g. `totalcmd.exe /S=F "c:\start path"` |
| `/S=L` | Starts Lister and passes the file name to it for viewing (full name including path required). May include a bookmark in html files, e.g. `c:\test\test.html#bookmark` |
| `/S=S` | Starts "Synchronize dirs" with two paths as parameters, or with a settings name: `/S=S:SettingsName` |
| `/O=list_name` | Only combined with `/S=S:`: passes a list file for the function "Only selected (in main window)", e.g. `/O=%F` |
| `/S=P:PORT` | Starts a parallel or USB port server for direct cable connection (`LPT1` or `USB` as port names) |

Options of `/S=F`, separated by a colon (e.g. `/S=F:S1Lname`):

| Option | Effect |
|--------|--------|
| `S<n>` | Sort results by `1` name, `2` extension, `3` size, `4` date/time; negative value for descending order. `S*` takes the sort order from the active Total Commander |
| `L<x>` | As LAST option: loads the search with name `<x>`, e.g. `"/S=F:Lmax 1 day old"` |
| `L=<x>` | As LAST option: same as `L<x>`, but starts the search immediately |
| `L==<x>` | As LAST option: same as `L=<x>`, but feeds the results to the listbox when the search completes |

Options of `/S=L`, separated by a colon (e.g. `/S=L:AT1C1250`):

| Option | Effect |
|--------|--------|
| `A` | ANSI/Windows text |
| `S` | ASCII/DOS text |
| `V` | Variable width text |
| `F` | Full screen (same as Alt+Enter) |
| `T1` to `T8` | View mode: `1` Text, `2` Binary, `3` Hex, `4` Multimedia, `5` HTML, `6` Unicode, `7` UTF-8, `8` Explorer Preview |
| `C<nr>` | Codepage, e.g. `C1251` for Cyrillic |
| `N` | Auto-detect, but no multimedia or plugins allowed |
| `P<x>` | As LAST option: chooses the plugin, e.g. `/S=L:Piclview` for the iclview plugin (as shown in the Lister title) |

Options of `/S=S`:

- `/S=S:=SettingsName`: a settings name that begins with `=` starts the comparison immediately.
- `/S=S:=`: the equal sign alone starts the comparison with the passed directories and the last used options.

### Parallel Port Driver

| Parameter | Effect |
|-----------|--------|
| `/INSTALLDRIVER` | Installs the parallel port driver, needed only to use the parallel port connection as a normal user. Must be run as administrator |
| `/INSTALLDRIVERQ` | Like `/INSTALLDRIVER`, silent installation |
| `/REMOVEDRIVER` | Removes the driver installed with `/INSTALLDRIVER` |
| `/REMOVEDRIVERQ` | Like `/REMOVEDRIVER`, silent removal |

### Examples

| Command line | Effect |
|--------------|--------|
| `totalcmd.exe c:\windows` | Left window: `c:\windows` |
| `totalcmd.exe d:\data c:\programs` | Left: `d:\data`, right: `c:\programs` |
| `totalcmd.exe /R=d:\data` | Right window: `d:\data` |
| `totalcmd.exe "d:\Letters to Mr. Smith"` | Left window, long name in double quotes |
| `totalcmd.exe /R="d:\Letters from Miller"` | Right window, long name in double quotes |
| `totalcmd.exe c:\data\backup.zip` | Opens `backup.zip` in the left window |
| `totalcmd.exe /I=Miller.ini /F=MFtp.ini` | Uses `Miller.ini` instead of `wincmd.ini` for all settings and `MFtp.ini` for FTP |
| `totalcmd.exe /O /L=c:\ /R="d:\doc"` | Activates the running Total Commander, left path `c:\`, right path `d:\doc` |
| `totalcmd.exe /O /S /R=c:\somepath` | Opens `c:\somepath` in the current target panel of the running program (`/S`: `/L=` is source, `/R=` is target) |
| `totalcmd.exe /O /T /L=c:\somepath` | Opens a new tab with `c:\somepath` on the left side of the running Total Commander |
| `totalcmd.exe /O /S /A c:\path\archive.zip` | Opens `c:\path` in the active panel of the running Total Commander and places the cursor on `archive.zip` without entering the archive |

Rules:

- The switches are not case sensitive.
- Directory names containing spaces must be put in double quotes.
- From a script launched by Total Commander, call the running executable through `%COMMANDER_EXE%`, e.g. `start "" "%COMMANDER_EXE%" /S=L "%OUT%"` (see the batch-custom skill, *Scripts Launched from Total Commander*).
- `/O` is ignored when `/S=` is used.
- Options marked "As LAST option" must be the last option after the colon.

## Loading a File List (LOADLIST)

`LOADLIST` loads a list of files and folders from a text file into a file panel, shown like a search result. It is used to show files from different folders together (e.g. the output of a script) and work on them with the usual file operations.

Sources: *List of internal commands* (row `-25 LoadList[0]`), *Command line parameters* (`LOADLIST:`), and the change lists of versions 9.51 - 10.00, 10.00 - 10.50, 10.50 - 10.51, 10.51 - 10.52, 11.03 - 11.50, 11.51 - 11.55 (retrieved 2026-12-17).

### Forms

| Form | Where | Effect |
|------|-------|--------|
| `LOADLIST <listfile>` | Button / start menu / `usercmd.ini` | Loads the list into the **active panel**; shows an error if the list file is not found or empty, or if a listed file does not exist |
| `LOADLIST0 <listfile>` | Button / start menu / `usercmd.ini` | Same as `LOADLIST`, but shows no error if listed files are not found (Total Commander 10.52 and later) |
| `LOADLIST:<listfile>` | Command line, in place of a directory | Loads the list into the panel chosen by the command line (`/L=`, `/R=`, `/S`, `/T`), like `LOADLIST0` (no errors) (Total Commander 10.52 and later) |

- `LoadList[0]` has no `L` / `R` modifier: as a button command it always acts on the active panel. To choose the panel, start `%COMMANDER_EXE%` with the `LOADLIST:` command line form.
- The list file name may be put in double quotes.

### List File Format

- One file or folder name per line.
- A name without a path is taken from the current directory.
- Names may be put in double quotes, e.g. when they contain spaces (10.52 and later).
- Paths with the prefix `\\?\` are accepted (10.51 and later).
- File details (size, date, attributes) are read automatically.
- Wildcards and regular expressions are not supported.

### Choosing the Panel

The values below combine `LOADLIST:` with the panel switches of *Command Line Parameters*. NOT VERIFIED: the wiki gives no example that combines `LOADLIST:` with `/L=`, `/R=`, `/S` or `/T`; these lines only follow from `LOADLIST:` being accepted "instead of a directory name" and from `/L=` / `/R=` taking a directory. Test them before use.

| Target panel | Command line (after `totalcmd.exe` / `%COMMANDER_EXE%`) |
|--------------|-----------------------------------------------------------|
| Left | `/O /L=LOADLIST:c:\lists\list1.txt` |
| Right | `/O /R=LOADLIST:c:\lists\list1.txt` |
| Source (active) | `/O /S /L=LOADLIST:c:\lists\list1.txt` |
| Target (inactive) | `/O /S /R=LOADLIST:c:\lists\list1.txt` |
| New tab, left | `/O /T /L=LOADLIST:c:\lists\list1.txt` |
| New tab, right | `/O /T /R=LOADLIST:c:\lists\list1.txt` |
| Path with a space | `/O /R="LOADLIST:c:\my lists\list2.txt"` (whole value quoted, by analogy with `/R="d:\Letters from Miller"`) |

### Example Buttons (Button Clipboard Format)

Active panel, internal command. Line 8 is `-1`: `LoadList` has only a negative number, which cannot be used instead of the name (see *Internal Commands*, rule *Numbers instead of names*). NOT VERIFIED: the value Total Commander itself writes in line 8 when such a button is copied.

```text
TOTALCMD#BAR#DATA
LOADLIST
"%COMMANDER_PATH%\Lists\list1.txt"
%COMMANDER_EXE%,0
Load list1.txt into the active panel


-1
```

Left panel, through the command line of the running Total Commander:

```text
TOTALCMD#BAR#DATA
%COMMANDER_EXE%
/O /L="LOADLIST:%COMMANDER_PATH%\Lists\list1.txt"
%COMMANDER_EXE%,0
Load list1.txt into the left panel


-1
```

Right panel:

```text
TOTALCMD#BAR#DATA
%COMMANDER_EXE%
/O /R="LOADLIST:%COMMANDER_PATH%\Lists\list1.txt"
%COMMANDER_EXE%,0
Load list1.txt into the right panel


-1
```

Target (inactive) panel, in a new tab:

```text
TOTALCMD#BAR#DATA
%COMMANDER_EXE%
/O /S /T /R="LOADLIST:%COMMANDER_PATH%\Lists\list1.txt"
%COMMANDER_EXE%,0
Load list1.txt into a new tab of the target panel


-1
```

The same as `usercmd.ini` entries (each can be assigned to a button, a menu or a hotkey by its `em_` name):

```ini
[em_LoadListLeft]
cmd=%COMMANDER_EXE%
param=/O /L="LOADLIST:%COMMANDER_PATH%\Lists\list1.txt"
menu=Load list1.txt into the left panel

[em_LoadListRight]
cmd=%COMMANDER_EXE%
param=/O /R="LOADLIST:%COMMANDER_PATH%\Lists\list1.txt"
menu=Load list1.txt into the right panel

[em_LoadListActive]
cmd=LOADLIST
param="%COMMANDER_PATH%\Lists\list1.txt"
menu=Load list1.txt into the active panel
```

### Example Script (PowerShell 5.1)

Writes the full paths of the `.ps1` files changed today into a list file and loads it into the right panel of the running Total Commander. `Start-Process` gets the arguments as one explicit string, so the double quotes reach Total Commander unchanged.

```powershell
$tcExe = 'C:\totalcmd\TOTALCMD64.EXE'
$listFile = Join-Path -Path $env:TEMP -ChildPath 'tc_loadlist.txt'

Get-ChildItem -Path 'D:\Projects' -Recurse -Filter '*.ps1' -File |
    Where-Object { $_.LastWriteTime -ge (Get-Date).Date } |
    Select-Object -ExpandProperty FullName |
    Set-Content -LiteralPath $listFile -Encoding UTF8

# Left panel: replace /R= with /L=
$argLine = '/O /R="LOADLIST:{0}"' -f $listFile
Start-Process -FilePath $tcExe -ArgumentList $argLine
```

### Version History

| Version | Change |
|---------|--------|
| 10.00 (01.11.20) | New internal command `LOADLIST listfilename` |
| 10.00 (15.03.21, 18.03.21) | Double quotes around the list file name; error if the list file is not found or empty |
| 10.50 (13.10.21) | Directories found also when their name does not end with a backslash |
| 10.51 (24.08.22 - 31.08.22) | Regular expressions not read; `\\?\` prefix handled; `LOADLIST` works again inside a list loaded with `LOADLIST` |
| 10.52 (05.09.22) | Double quotes around names in the list |
| 10.52 (30.09.22) | New `LOADLIST0`; new command line value `LOADLIST:path\listfile.txt` |
| 10.52 (12.10.22) | Sort order kept when switching to a view mode with sort order "unchanged" |
| 11.50 (18.12.24) | UTF-8 list files with a multi-byte current code page (e.g. Chinese) |
| 11.55 (23.05.25) | Files with the NTFS "compressed" attribute are loaded |

### Rules

- Without `/O`, the command line may start a new Total Commander window (depending on the configuration); always pass `/O` to use the running instance.
- The `LOADLIST:` form and `LOADLIST0` need Total Commander 10.52 or later.
- Write the list file before starting Total Commander, and do not delete it in the same script right after `Start-Process`: `Start-Process` does not wait for Total Commander to read it (precaution, not documented).
- For non-ASCII names, write the list file as UTF-8 (`Set-Content -Encoding UTF8` writes a BOM in PowerShell 5.1); with a multi-byte code page, use Total Commander 11.50 or later.
- Do not put wildcards or regular expressions in the list file.

## Saving and Opening Folder Tabs

Different sets of folder tabs (e.g. one per job) are kept in separate `.tab` files and loaded with a button. The same functions are available interactively: right-click on a tab (e.g. *Save tabs on both sides to file*).

Commands (from *Internal Commands*, category *Has parameters*; parameter `[<filename>]`):

| Command | Effect |
|---------|--------|
| `SaveTabs` | Active panel: saves the folder tabs to a .tab file |
| `SaveTabsL` / `SaveTabsR` | Left / right panel: saves the folder tabs to a .tab file |
| `SaveTabs2` | Saves the folder tabs of both panels, tabs of the active panel first |
| `SaveTabs2L` / `SaveTabs2R` | Saves the folder tabs of both panels, tabs of the left / right panel first |
| `OpenTabs[L,R]` | Replaces the folder tabs with those from a .tab file (no modifier: active panel; `L` left; `R` right) |
| `AppendTabs[L,R]` | Adds the folder tabs from a .tab file to the current tabs (same modifiers) |

Example buttons (contents of the Command field), with all .tab files in one folder:

| Command field | Effect |
|---------------|--------|
| `cd %COMMANDER_PATH%\TABs\` | Opens the folder `TABs` in the active panel |
| `SAVETABS2L %COMMANDER_PATH%\TABs\STANDARD.tab` | Saves the tabs of the left and right panel (left first) to `STANDARD.tab` |
| `OPENTABS %COMMANDER_PATH%\TABs\STANDARD.tab` | Opens the stored tabs; replaces the existing tabs immediately |
| `OPENTABS %COMMANDER_PATH%\TABs\Test.tab` | Opens another set of stored tabs; replaces the existing tabs immediately |

Rules:

- `OpenTabs` replaces the current tabs immediately; use `AppendTabs` to keep the current tabs and add the stored ones.
- Keep one `.tab` file per tab configuration, in one folder (e.g. `%COMMANDER_PATH%\TABs\`), so a button per configuration can open it.

## AskParam.exe (Parameter Wrapper)

AskParam is a small standalone application (8 kB) written by the Total Commander user MVV. It shows a scriptable GUI dialog that asks for command line parameters and then runs a command with the answers, in any order. The dialog title, the prompt text and a set of suggested strings for a drop-down list can be set. Environment variables are expanded everywhere: in the path of the started application, in the suggested strings, in the full parameter string passed to that application, and in the dialog caption and hint text.

- Download: [AskParam on TotalCmd.net](https://totalcmd.net/plugring/askparam.html).
- Full README/tutorial by Ake, verbatim: [`references/askparam-readme.md`](references/askparam-readme.md).
- The examples use `AskParam64.exe` (64-bit) or `AskParam.exe`; the options are the same.

### Syntax

```text
AskParam[.exe] [<params>] [<command to execute>] [<prompt variables>]
```

- The answers are passed on through the variables `%1`, `%2`, etc. (one per `/p` prompt, in order), or through named variables `%%var%%` (prompts with `/p(e)`).
- No space between a flag and its parameter (`/c"Title"`, `/tChoice1`).
- Quotes are required only when the parameter contains a space.
- Buttons, combo box entries, prompt hints and prompt variables are local to each `/p` prompt, so they must be set before the `/p` they belong to.

### Options

Essentials:

| Option | Effect |
|--------|--------|
| `/c"Caption"` | Window title (default `AskParam`) |
| `/c(1)"Left"` | Text of the left button (default `OK`) |
| `/c(2)"Right"` | Text of the right button (default `Cancel`) |

Combo box elements (set before the `/p` they belong to):

| Option | Effect |
|--------|--------|
| `/t"Line"` | Adds a line to the drop-down list |
| `/u"Selected Line"` | Adds a line and pre-selects it |

Prompts:

| Option | Effect |
|--------|--------|
| `/p"Param1:"` | Prompt; the answer is `%1` (the next `/p` gives `%2`, etc.) |
| `/p(e)"var: Prompt"` | Prompt; the answer is stored in the named variable `var`, used as `%%var%%` |
| `/p(h)"Prompt: hint"` | Prompt with a hint for the user |
| `/p(e)"var: Prompt: hint"` | Named variable and hint, e.g. `/p(e)"age: Age?: enter age in years"` |

Advanced:

| Option | Effect |
|--------|--------|
| `/w` | Waits for the program to terminate; often the solution when the behaviour is unusual |
| `/rl`, `/rd` | Combo box style: `/rl` locked, `/rd` editable; must precede the list entries `/t` or `/u` |
| `/s[0-8]` | Show mode of the started program (table below) |
| `/a[-]` | Turns topmost mode on / off |
| `/e[-]` | Turns expanding of variables in the input field on / off |
| `/h[-]` | Turns password entering mode on / off |
| `/r[-]` | Turns resetting of the combo box after each `/p` on / off |
| `/r!` | Resets the combo box |
| `/q"~"` | Character to be replaced with a double quote |
| `/v[500][:200]` | Dialog width and/or height |

Show mode values of `/s`:

| Value | Name | Effect |
|-------|------|--------|
| `0` | `SW_HIDE` | Hides the window and activates another window |
| `1` | `SW_SHOWNORMAL` (`SW_NORMAL`) | Activates and displays the window in its normal size and position |
| `2` | `SW_SHOWMINIMIZED` | Activates the window and displays it minimized |
| `3` | `SW_SHOWMAXIMIZED` (`SW_MAXIMIZE`) | Activates the window and displays it maximized |
| `4` | `SW_SHOWNOACTIVATE` | Displays the window in its most recent size and position, without activating it |
| `5` | `SW_SHOW` | Activates the window and displays it in its current size and position (marked with `*` in the README, without explanation) |
| `6` | `SW_MINIMIZE` | Minimizes the window and activates the next top-level window |
| `7` | `SW_SHOWMINNOACTIVE` | Displays the window minimized, without activating it |
| `8` | `SW_SHOWNA` | Displays the window in its current size and position, without activating it |

### Examples

Test batch file `echo.bat`, which shows the parameters it receives:

```bat
echo %*
pause
```

| Purpose | Command line |
|---------|--------------|
| One prompt, answer in `%1` | `AskParam64.exe /c"Title" /p"Prompt" echo.bat %1` |
| Two prompts, answers in `%1`, `%2` | `AskParam64.exe /c"Title" /p"Prompt 1" /p"Prompt 2" echo.bat %1 %2` |
| Named variables, passed in reverse order | `AskParam64.exe /c"Title" /p(e)"var1: Prompt 1" /p(e)"var2: Prompt 2" echo.bat %%var2%% %%var1%%` |
| Prompt with a hint | `AskParam64.exe /c"Title" /p(h)"Question: user instruction"` |
| Named variable with a hint | `AskParam64.exe /c"Title" /p(e)"age: Age?: enter age in years" echo.bat %%age%%` |
| Pre-filled list, `Choice2` pre-selected | `AskParam64.exe /c"Title" /tChoice1 /uChoice2 /tChoice3 /p"Prompt" echo.bat %1` |
| Custom button texts | `AskParam64.exe /c"Title" /c(1)"Left" /c(2)"Right" /p"Question" echo.bat %1` |

Launching Total Commander with the left and right panel paths chosen in the dialog (one command line; `/N`, `/L=` and `/R=` are Total Commander command line parameters, see *Command Line Parameters*):

```text
AskParam /c"Launch TC" /tC:\, /uD:\ /tE:\ /p"Left panel:" /tX:\ /tZ:\ /p"Right panel:" "%COMMANDER_PATH%\TOTALCMD.exe" /N /L="%1" /R="%2"
```

- As written in the README, the first list entry is `C:\,` (with a comma); write `/tC:\` for a plain `C:\`.

Button to shut down the PC after a specified number of seconds:

| Field | Content |
|-------|---------|
| Command | `AskParam.exe` |
| Parameters | `/c"Shutdown computer after timeout" /t"After 10 minutes: 600" /u"After an hour: 3600" /t"After two hours: 7200" /c(1)"To Be" /c(2)"Not To Be" /p(h)"Shutdown timeout in seconds:" shutdown -s -t %%1` |

### Rules

- Set the caption, the button texts, the list entries (`/t`, `/u`) and the combo box style (`/rl`, `/rd`) before the `/p` they belong to; the combo box style also before its `/t` / `/u` entries.
- The command to run follows the AskParam options.
- In the Parameters field of a button, write the placeholders as `%%1`, `%%2`: Total Commander replaces `%%` with `%` (see *Button Parameters*), so AskParam receives `%1`, `%2`.
- Named variables are written `%%var%%`; `%%` stands for `%`.
- If the started program behaves unexpectedly, add `/w`.

## ugrep (Text Search Started from Total Commander)

The ugrep reference and its integration in Total Commander are in [`references/ugrep.md`](references/ugrep.md): installation on Windows, location of `ugrep.exe` for scripts launched from Total Commander, options, exit status, use in a batch file launched from Total Commander (search, exit-code flags, result opened in Lister with `/S=L`) and rules. Read it before writing or changing a ugrep command line or a script or button that runs ugrep.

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
