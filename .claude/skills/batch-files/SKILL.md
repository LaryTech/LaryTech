---
name: batch-files
description: 'Expert-level Windows batch file (.bat/.cmd) skill for writing, debugging, and maintaining CMD scripts. Use when asked to "create a batch file", "write a .bat script", "automate a Windows task", "CMD scripting", "batch automation", "scheduled task script", "Windows shell script", or when working with .bat/.cmd files in the workspace. Covers cmd.exe syntax, environment variables, control flow, string processing, error handling, and integration with system tools.'
---

# Batch Files

A comprehensive skill for creating, editing, debugging, and maintaining Windows batch files (.bat/.cmd) using cmd.exe. Applies to CLI tool development, system administration automation, scheduled tasks, file operations scripting, and PATH-based executable scripts.

## When to Use This Skill

- Creating or editing `.bat` or `.cmd` files
- Automating Windows tasks (file operations, deployments, backups)
- Building CLI tools intended for a `bin/` folder on PATH
- Writing scheduled task scripts (SCHTASKS, Task Scheduler)
- Debugging batch script issues (variable expansion, error levels, quoting)
- Integrating batch scripts with external tools (curl, git, Node.js, Python)
- Scaffolding new batch-based projects with structured templates

## Prerequisites

- Windows NT-based OS (Windows 7 or later)
- cmd.exe (built-in)
- Optional: a `bin/` directory on PATH for distributing scripts as commands
- Optional: PATHEXT configured to include `.BAT;.CMD` (default on Windows)

## Command Interpretation

cmd.exe processes each line through four stages in order:

1. **Variable substitution** — `%VAR%` tokens are replaced with environment variable values. `%0`–`%9` reference batch arguments. `%*` expands to all arguments.
2. **Quoting and escaping** — Caret `^` escapes special characters (`& | < > ^`). Quotation marks prevent interpretation of enclosed special characters. In batch files, `%%` yields a literal `%`.
3. **Syntax parsing** — Lines are split into pipelines (`|`), compound commands (`&`, `&&`, `||`), and parenthesized groups `( )`.
4. **Redirection** — `>` overwrites, `>>` appends, `<` reads input, `2>` redirects stderr, `2>&1` merges stderr into stdout, `>NUL` discards output.

## Variables

### Environment Variables

```bat
set _MY_VAR=Hello World
echo %_MY_VAR%
set _MY_VAR=
```

- `set` with no arguments lists all variables
- `set _PREFIX` lists variables starting with `_PREFIX`
- No spaces around `=` — `set name = val` sets variable `"name "` to `" val"`

### Special Variables

| Variable | Value |
|----------|-------|
| `%CD%` | Current directory |
| `%DATE%` | System date (locale-dependent) |
| `%TIME%` | System time HH:MM:SS.mm |
| `%RANDOM%` | Pseudorandom number 0–32767 |
| `%ERRORLEVEL%` | Exit code of last command |
| `%USERNAME%` | Current user name |
| `%USERPROFILE%` | Current user profile path |
| `%TEMP%` / `%TMP%` | Temporary file directory |
| `%PATHEXT%` | Executable extensions list |
| `%COMSPEC%` | Path to cmd.exe |

### Scoping with SETLOCAL / ENDLOCAL

```bat
setlocal
set _LOCAL_VAR=scoped value
endlocal
REM _LOCAL_VAR is no longer defined here
```

To return a value from a scoped block:

```bat
endlocal & set _RESULT=%_LOCAL_VAR%
```

### Delayed Expansion

Variables inside parenthesized blocks are expanded at parse time. Use delayed expansion for runtime evaluation:

```bat
setlocal EnableDelayedExpansion
set _COUNT=0
for /l %%i in (1,1,5) do (
    set /a _COUNT+=1
    echo !_COUNT!
)
endlocal
```

- `!VAR!` expands at execution time (delayed)
- `%VAR%` expands at parse time (immediate)

### Line Feed Variable

A variable holding a single line feed (LF) character lets you accumulate multi-line text in one variable and write it with a single `echo`.

Definition (once, near the top of the script):

```bat
setlocal EnableDelayedExpansion

(set LF=^
%=GOL=%
)
```

- The line after `(set LF=^` must contain only `%=GOL=%`, with no spaces.

How it works:

1. The caret `^` at the end of the first line, outside quotes, requests line continuation: its own line break is removed and the next line is read and appended to the command.
2. The appended line also goes through `%...%` expansion. `%=GOL=%` becomes empty, so the line contains nothing but its own line break. The first character of an appended line is escaped, so that line break is kept as text and becomes the value of `LF`.
3. The `)` on the third line closes the block and ends the `set` command.

What `%=GOL=%` is:

- It is the expansion of a variable named `=GOL=`. Such a variable cannot exist: an environment entry has the form `name=value` and the name ends at the first `=` after its first character, so `set` cannot create it. In a batch file an undefined variable expands to an empty string, so the result is empty regardless of the caller's environment.
- An ordinary name such as `%GOL%` would be unsafe: if a variable `GOL` happened to exist, its value would end up in `LF`.
- The name `GOL` is arbitrary; what matters is that it starts with `=` and contains another `=`.

Why not a truly empty line:

- An empty line works the same way (the classic form without parentheses is `set LF=^` followed by **two** empty lines), but it is fragile:
  - it looks like a superfluous line and is easily deleted by an editor or a person; without it, `LF` receives `)` instead of a line feed and the script breaks;
  - it can silently acquire spaces; the first escaped character is then a space, not the line feed.
- `%=GOL=%` makes the intent visible. The no-spaces rule still applies: a space **after** `%=GOL=%` would become the first character after expansion and would be escaped instead of the line feed.

Usage:

```bat
set "LIST="
for %%i in (alpha beta gamma) do (
    set "LIST=!LIST!item %%i!LF!"
)
if defined LIST (
    >> "%OUT%" echo !LIST!
)
```

Restrictions:

- Requires `EnableDelayedExpansion`; always read `!LF!` and the accumulated variable with `!VAR!`.
- Never use `%LF%` or `%LIST%`: with percent expansion, the first LF ends the command line and the rest of the line is discarded.
- Lines written this way are separated by LF only, not CRLF.
- To test whether such a variable has a value, use `if defined` (see exception 3 in *Testing Whether a Variable Has a Value*).

## Control Flow

### Conditional Execution

```bat
if exist "output.txt" echo File found
if "_%_MY_VAR%"=="_" echo Variable not set
if "%_STATUS%"=="ready" (echo Go) else (echo Wait)
if %ERRORLEVEL% neq 0 echo Command failed
```

Comparison operators: `equ`, `neq`, `lss`, `leq`, `gtr`, `geq`. Use `/i` for case-insensitive string comparison.

### Testing Whether a Variable Has a Value

Instead of `if defined VAR`, use a prefixed string comparison:

```bat
if not "_%VAR%"=="_" echo VAR has a value
if "_%VAR%"=="_" echo VAR is empty or undefined
```

Exceptions — use `if defined VAR` / `if not defined VAR` instead:

1. **Inside parenthesized blocks** (`for` loops, `if ( ) else ( )`), when the variable is set or changed within the same block. `%VAR%` is expanded once, when the whole block is parsed, so the comparison sees the value from before the block. `if defined` is evaluated at execution time.

   ```bat
   set "FOUND="
   for %%D in (a b c) do (
       set "FOUND=1"
       if not "_%FOUND%"=="_" echo never printed
       if defined FOUND echo printed on every iteration
   )
   ```

2. **When the value may contain double quotes** (`"`). The quotes break the comparison and can cause a syntax error, e.g. `if not "_a"b"=="_"`. `if defined` does not read the value, so it is not affected.

3. **When the value may contain line feed (LF) characters**, e.g. a list accumulated with `set "LIST=!LIST!item!LF!"`. With `%VAR%` expansion, the first LF ends the command line and the rest of the line is discarded, so the comparison is truncated (wrong result or syntax error). Use `if defined`, and read such a value only with delayed expansion (`!VAR!`).

   ```bat
   if defined LIST (
       >> "%OUT%" echo !LIST!
   )
   ```

### Compound Commands

```bat
command1 & command2        & REM Always run both
command1 && command2       & REM Run command2 only if command1 succeeds
command1 || command2       & REM Run command2 only if command1 fails
```

### FOR Loops

```bat
REM Iterate over a set of values
for %%i in (alpha beta gamma) do echo %%i

REM Undefine a set of variables
for %%i in (alpha, beta, gamma) do set "%%~i="

REM Numeric range: start, step, end
for /l %%i in (1,1,10) do echo %%i

REM Files in a directory
for %%f in (*.txt) do echo %%f

REM Recursive file search
for /r %%f in (*.log) do echo %%f

REM Directories only
for /d %%d in (*) do echo %%d

REM Parse command output
for /f "tokens=1,2 delims=:" %%a in ('ipconfig ^| findstr "IPv4"') do echo %%b

REM Parse file lines
for /f "usebackq tokens=*" %%a in ("data.txt") do echo %%a
```

### GOTO and Labels

```bat
goto :main_logic
:usage
echo Usage: %~nx0 [options]
exit /b 1

:main_logic
echo Running main logic...
goto :eof
```

`goto :eof` exits the current batch or subroutine. Labels start with `:`.

## Command-Line Arguments

| Syntax | Value |
|--------|-------|
| `%0` | Script name as invoked |
| `%1`–`%9` | Positional arguments |
| `%*` | All arguments (unaffected by SHIFT) |
| `%~1` | Argument 1 with enclosing quotes removed |
| `%~f1` | Full path of argument 1 |
| `%~d1` | Drive letter of argument 1 |
| `%~p1` | Path (without drive) of argument 1 |
| `%~n1` | File name (no extension) of argument 1 |
| `%~x1` | Extension of argument 1 |
| `%~dp0` | Drive and path of the batch file itself |
| `%~nx0` | File name with extension of the batch file |
| `%~z1` | File size of argument 1 |
| `%~$PATH:1` | Search PATH for argument 1 |

### Positional Arguments Read Sequentially with SHIFT /1

Read positional arguments one at a time with `SHIFT /1`, always from `%~1`. Adding a new argument later then means repeating the same three-line pattern, without renumbering anything.

```bat
REM SHIFT /1 shifts only %1, %2, ... and keeps %0 (the script name).
REM New argument: SHIFT /1, then set "NAME=%~1" and validate it.
set "WORD1=%~1"
REM WORD1/WORD2 may contain quotes: keep if not defined (exception 2)
if not defined WORD1 goto :usage

shift /1
set "WORD2=%~1"
if not defined WORD2 goto :usage

shift /1
set "LIST_FILE=%~1"
if "_%LIST_FILE%"=="_" goto :usage

REM Additional arguments (4, 5, ...) go here, following the same pattern:
REM shift /1
REM set "ARG4=%~1"
```

Rules:

- **Use `SHIFT /1`, not plain `SHIFT`.** Plain `SHIFT` also shifts `%0`: after the first `SHIFT`, `%0` holds the former first argument, so `%~nx0` (e.g. in a `:usage` message) no longer returns the script name. `SHIFT /1` starts shifting at `%1` and leaves `%0` intact. It requires command extensions (enabled by default; `setlocal EnableExtensions` makes it explicit).
- **Do not exit silently on a missing argument.** Instead of `if "%~1"=="" exit /b 1`, jump to a `:usage` label that prints the expected syntax and returns a non-zero exit code.
- **Optional arguments get a default value instead of `goto :usage`**, e.g. `if "_%ARG4%"=="_" set "ARG4=default"`.
- `set "VAR=%~1"` with an empty or missing argument leaves `VAR` undefined, so testing the variable is equivalent to testing `"%~1"==""`. Choose the test form per *Testing Whether a Variable Has a Value*.
- `SHIFT` does not affect `%*`, which still expands to all original arguments.
- Arguments beyond `%9` are reachable only through `SHIFT`. For options that can appear in any order (e.g. `--output path`), see *Argument Parsing Pattern* below.

### Argument Parsing Pattern

```bat
:parse_args
if "%~1"=="" goto :args_done
if /i "%~1"=="--help" goto :help
if /i "%~1"=="--output" (
    set "_OUTPUT_DIR=%~2"
    shift /1
)
shift /1
goto :parse_args
:args_done
```

### Rejecting Unknown Options

When options and positional values are mixed, every parameter that is not a recognized option falls through to the positional assignment, including a mistyped option (e.g. `--ouput`). The mistyped option would silently become a positional value. Reject any remaining parameter that starts with `-` before assigning it:

```bat
setlocal EnableExtensions EnableDelayedExpansion
for %%V in (_WORD1, _WORD2, _OUTPUT_DIR, _ARG) do set "%%~V="

:parse_args
if "%~1"=="" goto :args_done
if /i "%~1"=="--output" set "_OUTPUT_DIR=%~2" & shift /1 & shift /1 & goto :parse_args
if /i "%~1"=="--help"   goto :help
REM Unknown option (starts with -): error, not a positional value
set "_ARG=%~1"
if "!_ARG:~0,1!"=="-" (
    echo [ERROR] Unknown option: "!_ARG!"
    goto :usage
)
REM Not a recognized option: the first becomes _WORD1, the second _WORD2
if not defined _WORD1 (set "_WORD1=%~1") else if not defined _WORD2 set "_WORD2=%~1"
shift /1
goto :parse_args
:args_done
```

Rules:

- **Each recognized option consumes itself and its value, then jumps back with `goto :parse_args`.** Its value is never re-tested on the same pass, so a value that looks like an option (e.g. `--output --help`) is not reinterpreted, and option values are not subject to the `-` check.
- **Place the `-` check after all recognized options and before the positional assignment.**
- **Name the offending parameter** in the error message before `goto :usage`; the generic usage text alone does not show what was wrong.
- **Copy the parameter into a variable first.** Substring extraction (`:~0,1`) works only on variables, not on `%1`. Add the variable (`_ARG`) to the initialization list.
- **Prefer `!_ARG:~0,1!` (delayed expansion).** The value is substituted after the line is parsed, so a parameter beginning with `"` does not break the comparison. Without delayed expansion, `"%_ARG:~0,1%"` also works here (the loop lines are not inside a block), but fails when the value begins with `"`.
- **Trade-off:** a positional value that begins with `-` (e.g. searching for `-x`) can no longer be passed. Document this limitation in the script header.
- Each pass handles exactly one positional parameter; the second one is assigned on a later pass, after `shift /1` and `goto :parse_args`, through the `else` branch.

### Help and Usage Labels

Separate an explicit help request from an argument error with two labels at the end of the script:

```bat
:help
echo Usage: %~nx0 --input "file.txt" [--output "dir"] [--help]
timeout /t 10 /nobreak & exit /b 0

:usage
echo [ERROR] Missing or invalid arguments.
echo Usage: %~nx0 --input "file.txt" [--output "dir"] [--help]
timeout /t 5 /nobreak & exit /b 1
```

| Label | Reached when | Exit code |
|-------|--------------|-----------|
| `:help` | the user explicitly asked for help (`--help`) | `0` (success) |
| `:usage` | a required argument is missing or invalid | `1` (error) |

Rules:

- **Reach both labels with `goto` from the main flow**, not with `call`. Then `exit /b` ends the script; from inside a `call`ed subroutine it would only end the subroutine and the script would continue.
- **Keep `timeout` when the script may be started from a GUI** (e.g. a file manager button): the console window closes as soon as the script exits, so the message could not be read. `/nobreak` ignores key presses.
- **End help, debug and error routines with `timeout` and `exit /b` on one line**, joined by `&`: `timeout /t N /nobreak & exit /b CODE`. Do not write them on two lines and do not redirect `timeout` to `nul`.
- **`%~nx0` shows the script name only if arguments were shifted with `SHIFT /1`**; plain `SHIFT` also shifts `%0`.
- **The syntax line appears in both labels.** Keep the two copies identical when the syntax changes.
- **Initialize the variables filled by the parsing loop before the loop**, so values inherited from the caller's console are not taken as arguments:

  ```bat
  for %%V in (_INPUT, _OUTPUT_DIR) do set "%%~V="
  ```

## String Processing

### Substrings

```bat
set _STR=Hello World
echo %_STR:~0,5%       & REM "Hello"
echo %_STR:~6%         & REM "World"
echo %_STR:~-5%        & REM "World"
echo %_STR:~0,-6%      & REM "Hello"
```

### Search and Replace

```bat
set _STR=Hello World
echo %_STR:World=Earth%       & REM "Hello Earth"
echo %_STR:Hello=%            & REM " World" (remove "Hello")
```

### Substring Containment Test

```bat
if not "%_STR:World=%"=="%_STR%" echo Contains "World"
```

### Padding to a Fixed Column Width

To align output in columns (e.g. the `:` after variable names of different lengths), reserve a fixed-width column for the name. Expected output:

```text
[OK-SETAT] COMMANDER_EXE      : "C:\totalcmd\TOTALCMD64.EXE"
[OK-SETAT] COMMANDER_PATH     : "C:\totalcmd"
[OK-SETAT] COMMANDER_DRIVE    : "C:"
```

cmd.exe has no `printf`-style format: in a batch file `echo %-18s ...` does not work, because `%-18s ... %` is parsed as a variable reference, not as a format specifier.

#### Option 1: PowerShell format operator, one variable

`{0,-18}` reserves a left-aligned column of 18 characters for argument 0 (the PowerShell equivalent of `%-18s`):

```bat
powershell -NoProfile -Command "'[OK-SETAT] {0,-18} : \"{1}\"' -f $env:VNAME, $env:VVAL"
```

- PowerShell runs as a child process and inherits the batch environment, so it can read variables set by the batch (`$env:VNAME`). The values are passed through the environment, not inserted into the command text, so quotes or special characters in the values cannot break the command.
- PowerShell cannot set variables in the calling batch; it can only print. To use its output in the batch, capture it with `for /f` (Option 3).
- Each call starts a PowerShell process (about one second on Windows 10).
- A name longer than the width is not truncated; the column is widened for that line only.

#### Option 2: Pure cmd.exe with a padded variable

Append spaces to the name and cut the result to a fixed width:

```bat
REM Width 18; the literal after %VNAME% must contain at least 18 spaces
set "PAD=%VNAME%                  "
set "PAD=!PAD:~0,18!"
echo [OK-SETAT] !PAD! : "%VVAL%"
```

In a loop over variable names, use the `for` variable directly and read the values with delayed expansion (`%VNAME%` would be expanded once, when the block is parsed):

```bat
setlocal EnableDelayedExpansion
for %%V in (COMMANDER_EXE, COMMANDER_PATH, COMMANDER_DRIVE) do (
    set "PAD=%%V                  "
    set "PAD=!PAD:~0,18!"
    echo [OK-SETAT] !PAD! : "!%%V!"
)
```

- Requires `EnableDelayedExpansion` (`!PAD:~0,18!`).
- A name longer than the width is truncated; choose the width from the longest name.
- No external process: fast, also inside loops.

#### Option 3: One PowerShell call for several variables, captured with `for /f`

PowerShell formats all lines in one process; `for /f` brings each output line back into the batch as `%%L`, where it can be printed, written to a file or processed further:

```bat
for /f "delims=" %%L in ('powershell -NoProfile -Command "foreach ($n in 'COMMANDER_EXE','COMMANDER_PATH','COMMANDER_DRIVE') { '[OK-SETAT] {0,-18} : \"{1}\"' -f $n, [Environment]::GetEnvironmentVariable($n) }"') do (
    echo %%L
    >> "%OUT%" echo %%L
)
```

- The command is enclosed in single quotes (`('...')`); the single quotes inside it are allowed, because `for /f` takes everything between the first and the last single quote. Equivalent form with backquotes: ``for /f "usebackq delims=" %%L in (`powershell ...`) do ...``.
- `"delims="` keeps each line whole, including spaces (the padding).
- Only one PowerShell process for all variables.
- With `EnableDelayedExpansion`, a `!` in the output is removed when `%%L` is used.

## Functions

Functions use labels, CALL, and SETLOCAL/ENDLOCAL:

```bat
@echo off
call :greet "Jane Doe"
echo Result: %_GREETING%
exit /b 0

:greet
setlocal
set "_MSG=Hello, %~1"
endlocal & set "_GREETING=%_MSG%"
exit /b 0
```

- `call :label args` invokes a function
- `exit /b` returns from the function (not the script)
- Use the `endlocal & set` trick to pass values out of a scoped block

## Arithmetic

`set /a` performs 32-bit signed integer arithmetic:

```bat
set /a _RESULT=10 * 5 + 3
set /a _COUNTER+=1
set /a _REMAINDER=14 %% 3       & REM Use %% for modulo in batch files
set /a _BITS="255 & 0x0F"       & REM Bitwise AND
```

Supported operators: `+ - * / %% ( )` and bitwise `& | ^ ~ << >>`.

Hexadecimal (`0xFF`) and octal (`077`) literals are supported.

## Error Handling

### Error Level Conventions

- `0` = success
- Non-zero = failure (typically `1`)

```bat
mycommand.exe
if %ERRORLEVEL% neq 0 (
    echo ERROR: mycommand failed with code %ERRORLEVEL%
    exit /b %ERRORLEVEL%
)
```

### Fail-Fast Pattern

```bat
command1 || (echo command1 failed & exit /b 1)
command2 || (echo command2 failed & exit /b 1)
```

### Setting Exit Codes

```bat
exit /b 0        & REM Return success from a batch/function
exit /b 1        & REM Return failure
cmd /c "exit /b 42"   & REM Set ERRORLEVEL to 42 inline
```

### Flag Variables Set from Exit Codes in a Loop

To know after a loop whether a command succeeded at least once (e.g. a search tool found matches in at least one folder), set a flag variable from the command's exit code. Do not infer it from the size or content of an output file: that file may also contain other lines (missing-folder notes, error messages).

Example with `ugrep` (exit codes like `grep`: `0` = matches found, `1` = no match, `2` = error):

```bat
REM 1. Initialize before the loop
set "FOUND="
set "ERRORS="

REM 2. Set inside the loop, immediately after the command
for /f "usebackq eol=# delims=" %%D in ("%LIST_FILE%") do (
    ugrep -r -n -i -F -e "%WORD1%" --and -e "%WORD2%" "%%~D" >> "%OUT%" 2>&1
    if errorlevel 2 (set "ERRORS=1") else if not errorlevel 1 set "FOUND=1"
)

REM 3. Test after the loop
if "_%FOUND%"=="_" if "_%ERRORS%"=="_" (>> "%OUT%" echo No matches.)
if not "_%ERRORS%"=="_" (>> "%OUT%" echo WARNING: errors occurred; results may be incomplete.)
```

| Exit code | `if errorlevel 2` | `if not errorlevel 1` | Effect |
|-----------|-------------------|-----------------------|--------|
| `0` | false | true | `FOUND=1` |
| `1` | false | false | nothing |
| `2` | true | not evaluated | `ERRORS=1` |

Rules:

- **Initialize explicitly.** `setlocal` does not clear inherited variables; a `FOUND` left in the caller's console would report matches that do not exist.
- **Never reset the flag inside the loop.** Once set, it stays set, so after the loop it means "at least one iteration succeeded" (a logical OR over all iterations).
- **Use `if errorlevel N`, not `%ERRORLEVEL%`, inside the block.** `if errorlevel N` means "exit code >= N" and is evaluated at execution time; `%ERRORLEVEL%` is expanded once, when the block is parsed.
- **Test the highest code first.** Because `if errorlevel N` covers every value >= N, check `errorlevel 2` before `errorlevel 1`.
- **Place the test immediately after the command.** Any command in between can change the exit code.
- **Setting a variable inside the block needs no delayed expansion**; only reading it in the same block would. The flag is read after the loop, so the `"_%VAR%"=="_"` form is allowed (see *Testing Whether a Variable Has a Value*).

## Essential Commands Reference

### File Operations

| Command | Purpose |
|---------|---------|
| `DIR` | List directory contents |
| `COPY` | Copy files |
| `XCOPY` | Extended copy with subdirectories (legacy) |
| `ROBOCOPY` | Robust copy with retry, mirror, logging |
| `MOVE` | Move or rename files |
| `DEL` | Delete files |
| `REN` | Rename files |
| `MD` / `MKDIR` | Create directories |
| `RD` / `RMDIR` | Remove directories |
| `MKLINK` | Create symbolic or hard links |
| `ATTRIB` | View or set file attributes |
| `TYPE` | Print file contents |
| `MORE` | Paginated file display |
| `TREE` | Display directory structure |
| `REPLACE` | Replace files in destination with source |
| `COMPACT` | Show or set NTFS compression |
| `EXPAND` | Extract from .cab files |
| `MAKECAB` | Create .cab archives |
| `TAR` | Create or extract tar archives |

### Text Search and Processing

| Command | Purpose |
|---------|---------|
| `FIND` | Search for literal strings |
| `FINDSTR` | Search with limited regular expressions |
| `SORT` | Sort lines alphabetically |
| `CLIP` | Copy piped input to clipboard |
| `FC` | Compare two files |
| `COMP` | Binary file comparison |
| `CERTUTIL` | Encode/decode Base64, compute hashes |

### System Information

| Command | Purpose |
|---------|---------|
| `SYSTEMINFO` | Full system configuration |
| `HOSTNAME` | Display computer name |
| `VER` | Windows version |
| `WHOAMI` | Current user and group info |
| `TASKLIST` | List running processes |
| `TASKKILL` | Terminate processes |
| `WMIC` | WMI queries (drives, OS, memory) |
| `SC` | Service control (query, start, stop) |
| `DRIVERQUERY` | List installed drivers |
| `REG` | Registry operations (query, add, delete) |
| `SETX` | Set persistent environment variables |

### Network

| Command | Purpose |
|---------|---------|
| `PING` | Test network connectivity |
| `IPCONFIG` | IP configuration |
| `NSLOOKUP` | DNS lookup |
| `NETSTAT` | Network connections and ports |
| `TRACERT` | Trace route to host |
| `NET USE` | Map/disconnect network drives |
| `NET USER` | Manage user accounts |
| `NETSH` | Network configuration utility |
| `ARP` | ARP cache management |
| `ROUTE` | Routing table management |
| `CURL` | HTTP requests (Windows 10+) |
| `SSH` | Secure shell (Windows 10+) |

### Scheduling and Automation

| Command | Purpose |
|---------|---------|
| `SCHTASKS` | Create and manage scheduled tasks |
| `TIMEOUT` | Wait N seconds (Vista+) |
| `START` | Launch programs asynchronously |
| `RUNAS` | Run as different user |
| `SHUTDOWN` | Shutdown or restart |
| `FORFILES` | Find files by date and execute commands |

### Shell Utilities

| Command | Purpose |
|---------|---------|
| `WHERE` | Locate executables in PATH |
| `DOSKEY` | Create command macros |
| `CHOICE` | Prompt for single-key input |
| `MODE` | Configure console size and ports |
| `SUBST` | Map folder to drive letter |
| `CHCP` | Get or set console code page |
| `COLOR` | Set console colors |
| `TITLE` | Set console window title |
| `ASSOC` / `FTYPE` | File type associations |

## Shell Syntax and Expressions

### Parentheses for Grouping

Parentheses turn compound commands into a single unit for redirection or conditional execution:

```bat
(echo Line 1 & echo Line 2) > output.txt
if exist "data.csv" (
    echo Processing...
    call :process "data.csv"
) else (
    echo No data found.
)
```

### Escape Characters

The caret `^` escapes the next character:

```bat
echo Total ^& Summary          & REM Outputs: Total & Summary
echo 100%% complete            & REM Outputs: 100% complete (in batch)
echo Line one^
Line two                       & REM Caret escapes the newline
```

After a pipe, triple caret is needed: `echo x ^^^& y | findstr x`

### Wildcards

- `*` matches any sequence of characters
- `?` matches a single character (or zero at end of period-free segment)

```bat
dir *.txt           & REM All .txt files
ren *.jpeg *.jpg    & REM Bulk rename
```

### Redirection Summary

```bat
command > file.txt          & REM Overwrite stdout to file
command >> file.txt         & REM Append stdout to file
command 2> errors.log       & REM Redirect stderr
command > all.log 2>&1      & REM Merge stderr into stdout
command < input.txt         & REM Read stdin from file
command > NUL 2>&1          & REM Discard all output
```

### Writing an Empty Line

Use `echo.` to write an empty line, to the console or to a file:

```bat
echo.
>> "%OUT%" echo.
```

- `echo.` is preferred for readability: the intent is visible at a glance.

## Writing Production-Quality Batch Files

### Standard Script Structure

```bat
@echo off
setlocal EnableDelayedExpansion

REM ============================================================
REM  Script: example.bat
REM  Purpose: Describe what this script does
REM ============================================================

call :main %*
exit /b %ERRORLEVEL%

:main
    call :parse_args %*
    if "_%_TARGET%"=="_" (
        echo ERROR: --target is required. 1>&2
        call :usage
        exit /b 1
    )
    echo Processing: %_TARGET%
    exit /b 0

:parse_args
    if "%~1"=="" exit /b 0
    if /i "%~1"=="--target" set "_TARGET=%~2" & shift
    if /i "%~1"=="--help"   call :usage & exit /b 0
    shift
    goto :parse_args

:usage
    echo Usage: %~nx0 --target ^<path^> [--help]
    echo.
    echo Options:
    echo   --target   Path to process (required)
    echo   --help     Show this help message
    exit /b 0
```

### Best Practices

1. **Always start with `@echo off` and `setlocal`** — Prevents noisy output and variable leakage to the caller.
2. **Validate inputs before processing** — Check required arguments and file existence early. Use `if "_%VAR%"=="_"` (see *Testing Whether a Variable Has a Value* for the exceptions) and `if not exist`.
3. **Quote paths and variables** — Use `"%~1"` and `"%_MY_PATH%"` to handle spaces and special characters safely.
4. **Use `exit /b` instead of `exit`** — Avoids closing the parent console window.
5. **Return meaningful exit codes** — `exit /b 0` for success, non-zero for specific failures.
6. **Use `%~dp0` for script-relative paths** — Ensures the script works regardless of the caller's working directory.
7. **Prefer `ROBOCOPY` over `XCOPY`** — More reliable, supports retry, mirroring, and logging.
8. **Use `EnableDelayedExpansion` when modifying variables inside loops or parenthesized blocks.**
9. **Write errors to stderr** — `echo ERROR: message 1>&2` keeps stdout clean for piping.
10. **Use `REM` for comments** — `::` can cause issues inside `FOR` loop bodies.

### Security Considerations

- **Never store credentials in batch files** — Use environment variables, credential stores, or prompts.
- **Validate user input** — Unquoted variables containing `&`, `|`, or `>` can inject commands. Always quote: `"%_USER_INPUT%"`.
- **Use `SETLOCAL`** — Prevents variable values from leaking to parent processes.
- **Sanitize file paths** — Validate paths before passing to `DEL`, `RD`, or `ROBOCOPY` to prevent unintended deletion.
- **Avoid `SET /P` for sensitive input** — Input is visible and stored in console history. Use a dedicated credential tool when possible.

## Debugging and Troubleshooting

| Technique | How |
|-----------|-----|
| Trace execution | Remove `@echo off` or use `@echo on` temporarily |
| Step through | Add `PAUSE` between sections |
| Check error level | `echo Exit code: %ERRORLEVEL%` after each command |
| Inspect variables | `set _MY_` to list all variables starting with `_MY_` |
| Delayed expansion issues | Variable inside `( )` block not updating? Enable `!VAR!` syntax |
| FOR loop `%%` vs `%` | Use `%%i` in batch files, `%i` on the command line |
| Spaces in SET | `set name=value` not `set name = value` |
| Caret in pipes | After a pipe, use `^^^` to escape special chars |
| Parentheses in SET /A | Escape with `^(` and `^)` inside `if` blocks, or use quotes |
| Double percent for modulo | `set /a r=14 %% 3` in batch files |

## Cross-Platform and Extended Tools

When batch scripting reaches its limits, these tools extend cmd.exe capabilities:

| Tool | Purpose |
|------|---------|
| **Cygwin** | Full POSIX environment on Windows (grep, sed, awk, ssh) |
| **MSYS2** | Lightweight Unix tools and package manager (pacman) |
| **WSL** | Windows Subsystem for Linux — run native Linux binaries |
| **GnuWin32** | Individual GNU utilities as native Windows executables |
| **PowerShell** | Modern Windows scripting with .NET integration |

Use batch when you need: fast startup, simple file operations, PATH-based CLI tools, or Task Scheduler integration. Consider PowerShell or WSL for complex data processing, REST APIs, or object-oriented scripting.

## CMD Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Tab` | Auto-complete file/folder names |
| `Up` / `Down` | Navigate command history |
| `F7` | Show command history popup |
| `F3` | Repeat last command |
| `Esc` | Clear current line |
| `Ctrl+C` | Cancel running command |
| `Alt+F7` | Clear command history |

## Reference Files

The `references/` folder contains detailed documentation:

| File | Contents |
|------|----------|
| `tools-and-resources.md` | Windows tools, utilities, package managers, terminals |
| `batch-files-and-functions.md` | Example scripts, techniques, best practices links |
| `windows-commands.md` | Comprehensive A-Z Windows command reference |
| `cygwin.md` | Cygwin user guide and FAQ |
| `msys2.md` | MSYS2 installation, packages, and environments |
| `windows-subsystem-on-linux.md` | WSL setup, commands, and documentation |

## Asset Templates

The `assets/` folder contains starter batch file template data, but as text files:

| Template | Purpose |
|----------|---------|
| `executable.txt` | Standalone CLI tool with argument parsing |
| `library.txt` | Reusable function library with CALL-able labels |
| `task.txt` | Scheduled task / automation script |
