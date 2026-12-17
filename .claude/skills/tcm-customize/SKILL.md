---
name: tcm-customize
description: 'Total Commander customization: button bar buttons in the button clipboard format (TOTALCMD#BAR#DATA) and internal commands (cm_..., cd, SelectFiles, OpenBar, ...) with their numbers and parameters, and the totalcmd.exe command line parameters (/O, /T, /L=, /R=, /S=L, ...), saving and opening folder tabs, the AskParam.exe parameter dialog, and text search with ugrep started from Total Commander. Use when creating, editing, checking or explaining a Total Commander button, when choosing an internal command or its parameters, or when starting Total Commander or Lister from a command line or script.'
---

# Total Commander Customization

Sources:

Total Commander wiki (retrieved 2026-12-16):

- [Button clipboard format](https://www.ghisler.ch/wiki/index.php?title=Button_clipboard_format)
- [Button bar](https://www.ghisler.ch/wiki/index.php?title=Button_bar) (section *Parameter*, special parameters such as [%P](https://www.ghisler.ch/wiki/index.php?title=Button_bar#%P))
- [List of internal commands](https://www.ghisler.ch/wiki/index.php?title=List_of_internal_commands) (Total Commander 11.57)
- [Command line parameters](https://www.ghisler.ch/wiki/index.php?title=Command_line_parameters)

ugrep (GitHub, retrieved 2026-12-17):

- [ugrep README and man page](https://github.com/Genivia/ugrep) (ugrep 7.8.5)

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

Loading a list file into a specific panel. NOT VERIFIED: the wiki gives no example that combines `LOADLIST:` with `/L=`, `/R=` or `/S`; these lines only follow from `LOADLIST:` being a path form and `/L=` / `/R=` taking a path. Test them before use.

```text
totalcmd.exe /O /L=LOADLIST:c:\lists\list1.txt
totalcmd.exe /O /R="LOADLIST:c:\my lists\list2.txt"
totalcmd.exe /O /S /R=LOADLIST:c:\lists\list3.txt
```

| Command line | Expected effect (not verified) |
|--------------|--------------------------------|
| `/O /L=LOADLIST:c:\lists\list1.txt` | Loads `list1.txt` into the left panel of the running Total Commander |
| `/O /R="LOADLIST:c:\my lists\list2.txt"` | Loads `list2.txt` into the right panel; the whole value is quoted because the path contains a space |
| `/O /S /R=LOADLIST:c:\lists\list3.txt` | Loads `list3.txt` into the target panel (`/S`: `/R=` is the target) |

- The internal command `LoadList[0]` (see *Internal Commands*) has no `L` / `R` modifier; it cannot choose the panel by itself.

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

[ugrep](https://github.com/Genivia/ugrep) is a grep-compatible file searcher. Sources: the ugrep README and man page (ugrep 7.8.5), retrieved 2026-12-17.

Installation on Windows (from the ugrep README):

- `winget install Genivia.ugrep`, `choco install ugrep` or `scoop install ugrep`;
- or the release zip from <https://github.com/Genivia/ugrep/releases>, which contains `ugrep.exe` (batch searching) and `ug.exe` (interactive use; loads the `.ugrep` configuration file).

Location used by scripts launched from Total Commander (convention of this skill's user): `%COMMANDER_PATH%\Tools`, then `%WinDir%\Tools`, then `C:\Tools`, then `PATH`.

### Options

| Option | Effect |
|--------|--------|
| `-r`, `--recursive` | Recursively reads all files under each directory |
| `-H`, `--with-filename` | Always prints the filename with the output lines (default when more than one file is searched) |
| `-n`, `--line-number` | Prefixes each output line with its line number in the file, starting at 1 |
| `-i`, `--ignore-case` | Case insensitive matching (by default ugrep is case sensitive) |
| `-F`, `--fixed-strings` | Patterns are fixed strings, not regular expressions |
| `-w`, `--word-regexp` | The pattern is matched as a word |
| `-e PATTERN` | Search pattern; needed for several patterns or for a pattern that starts with `-` |
| `--and [-e] PATTERN` | Additional pattern that must also match: `-e A -e B --and -e C -e D` matches lines with (`A` or `B`) and (`C` or `D`) |
| `--andnot [-e] PATTERN` | Combines `--and --not`: `-e A --andnot -e B` matches lines with `A` that have no `B` |
| `--not [-e] PATTERN` | Pattern that must not match; note that `-e A --not -e B` matches lines with `A` or lines without `B` |
| `-%`, `--bool` | Boolean query: space = AND, `\|` = OR, `-` = NOT, `(` `)` grouping; e.g. `-% "A B"` matches lines with `A` and `B` |
| `-%%` | `--bool --files`: the Boolean query applies to whole files instead of lines |
| `-l`, `--files-with-matches` | Writes only the names of the matching files |
| `-I`, `--ignore-binary` | Ignores matches in binary files (files with NUL bytes or invalid UTF encoding) |
| `-O EXTENSIONS` | Searches only files with the given comma-separated extensions, e.g. `-O txt,log` |
| `-g GLOBS` | Selects files and directories by glob |
| `-s`, `--no-messages` | Ignores nonexistent and unreadable files and suppresses their messages |
| `--sort[=KEY]` | Sorts the matching files (default key `name`); without it ugrep outputs in no particular order |

Exit status:

| Value | Meaning |
|-------|---------|
| `0` | One or more lines were selected |
| `1` | No lines were selected |
| `>1` | An error occurred |

With `-q` (`--quiet`), the exit status is `0` when a line is selected, even if an error occurred.

### Use in a Batch File Launched from Total Commander

Search two words (both must be on the same line) in a folder, append the results to an output file, keep the result in flags, and open the output file in Lister:

```bat
"%UGREP%" -r -H -n -i -F -e "%W1%" --and -e "%W2%" "%DIR%" >> "%OUT%" 2>&1
if errorlevel 2 (set "ERORI=1") else if not errorlevel 1 set "GASIT=1"

start "" "%COMMANDER_EXE%" /S=L "%OUT%"
```

- The flags follow the exit status: `2` and above is an error, `0` is found, `1` is not found (see the batch-custom skill, *Flag Variables Set from Exit Codes in a Loop*).
- `/S=L` opens the output file in Lister without the Total Commander main window (see *Command Line Parameters*).

Rules:

- Quote patterns and paths with `"`, never with `'`: most Windows command utilities keep single quotes as part of the argument (ugrep README).
- Specify file and directory globs with `-g`, not as `GLOB` arguments, especially in recursive searches (ugrep README).
- In a batch file, `%` is doubled: write `-%` as `-%%` and `-%%` as `-%%%%`. A single `%` before a quoted pattern breaks the parsing of the line.
- In the Parameters field of a button, `%` is also written as `%%` (see *Button Parameters*).
- Use `-e` before every pattern that comes from user input: a pattern that starts with `-` would otherwise be read as an option.
- `-F` makes the words literal; without it, characters such as `.`, `*` or `(` are regular expression operators.
- Test the exit status immediately after the ugrep line; any command in between changes it.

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
