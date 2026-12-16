---
name: batch-custom
description: 'Custom rules for writing, editing, reviewing and debugging Windows batch files (.bat/.cmd) for cmd.exe on Windows 10, including scripts launched from Total Commander. Use whenever a .bat or .cmd file is created or changed: argument parsing with SHIFT /1, help and usage labels, variable initialization and tests, line feed variable, exit-code flags, empty lines and column alignment.'
---

# Batch Custom

Agreed rules for Windows batch files (.bat/.cmd) run by cmd.exe on Windows 10.

## General

- **No diacritics** in source code: comments, messages and strings use plain ASCII letters only.
- When `EnableDelayedExpansion` is used, document in the script header that the `!` character is removed from arguments, option values and data read by the script.

## Scripts Launched from Total Commander

`COMMANDER_PATH` and `COMMANDER_EXE` exist only in processes started from Total Commander. Check them **before** parsing arguments and before creating any output file, so a wrong launch stops the script immediately:

```bat
if "_%COMMANDER_PATH%"=="_" (
    echo [ERROR] This script must be started from Total Commander ^(COMMANDER_PATH is missing^).
    timeout /t 5 /nobreak & exit /b 1
)
if not exist "%COMMANDER_EXE%" (
    echo [ERROR] COMMANDER_EXE is missing or points to a missing file: "%COMMANDER_EXE%"
    timeout /t 5 /nobreak & exit /b 1
)
```

- If `COMMANDER_EXE` is undefined, `"%COMMANDER_EXE%"` becomes `""` and `if not exist ""` is true, so the second check also covers the undefined case.
- After these checks, both variables are used without further guards, e.g. `if exist "%COMMANDER_PATH%\Tools\ugrep.exe" ...`.
- Open a result file in Lister with `start ""`, so the console does not wait for Lister to close:

  ```bat
  start "" "%COMMANDER_EXE%" /S=L "%OUT%"
  ```

## Variables

### Initialization

```bat
REM Undefine a set of variables
for %%i in (alpha, beta, gamma) do set "%%~i="
```

- Initialize all variables used by the script in **one** such line, placed after the environment checks and **before the first use** of any of them. Values inherited from the caller's console are then never taken as script values.
- The line must run before the section that sets the first of its variables; placed later, it would erase a value already set.
- A new variable (e.g. for a new option) is added to this list.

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

- Requires `EnableDelayedExpansion`; always read `!LF!` and the accumulated variable with `!VAR!`. A batch running with delayed expansion off can still use `!LF!` in a child session started with `cmd /v:on` (see *Using LF in a Child cmd Session*).
- Never use `%LF%` or `%LIST%`: with percent expansion, the first LF ends the command line and the rest of the line is discarded.
- Lines written this way are separated by LF only, not CRLF.
- To test whether such a variable has a value, use `if defined` (see exception 3 in *Testing Whether a Variable Has a Value*).

#### Using LF in a Child cmd Session (`cmd /v:on`)

Source: [DosTips, post 36852](https://www.dostips.com/forum/viewtopic.php?p=36852#p36852).

The trick is to use the `CMD.EXE /V:ON` option to enable delayed expansion.

If delayed expansion is OFF within your batch file:

```bat
@echo off
setlocal disableDelayedExpansion
set ^"LF=^

^"
cmd /v:on /c "<nul set/p=abc!LF!abc"|xxd -p
```

If delayed expansion is ON within your batch file, then the exclamation points must be escaped to delay expansion until within the new CMD session:

```bat
@echo off
setlocal enableDelayedExpansion
set ^"LF=^

^"
cmd /v:on /c "<nul set/p=abc^!LF^!abc"|xxd -p
```

- `cmd /v:on /c "..."` runs the command in a new cmd.exe with delayed expansion enabled, so `!LF!` can be used even when the batch itself runs with delayed expansion off.
- `<nul set/p=...` writes the text without a trailing line break.
- `xxd -p` is not part of Windows (it ships with Vim and Git for Windows); here it only shows the written bytes in hexadecimal.

## Command-Line Arguments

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
- Arguments beyond `%9` are reachable only through `SHIFT`. For options that can appear in any order (e.g. `--output path`), see *Option Parsing with Unknown-Option Rejection*.

### Option Parsing with Unknown-Option Rejection

Options can appear in any order, mixed with positional values. Every parameter that is not a recognized option falls through to the positional assignment, including a mistyped option (e.g. `--ouput`), which would silently become a positional value. Reject any remaining parameter that starts with `-` before assigning it:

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
- **`%~2` is expanded when the line is parsed**, before the two `shift /1`, so the variable receives the option's value.
- **Place the `-` check after all recognized options and before the positional assignment.**
- **Name the offending parameter** in the error message before `goto :usage`; the generic usage text alone does not show what was wrong.
- **Copy the parameter into a variable first.** Substring extraction (`:~0,1`) works only on variables, not on `%1`. Add the variable (`_ARG`) to the initialization list.
- **Prefer `!_ARG:~0,1!` (delayed expansion).** The value is substituted after the line is parsed, so a parameter beginning with `"` does not break the comparison. Without delayed expansion, `"%_ARG:~0,1%"` also works here (the loop lines are not inside a block), but fails when the value begins with `"`.
- **Trade-off:** a positional value that begins with `-` (e.g. searching for `-x`) can no longer be passed. Document this limitation in the script header.
- Each pass handles exactly one positional parameter; the second one is assigned on a later pass, after `shift /1` and `goto :parse_args`, through the `else` branch.
- The loop must run in the main flow, not in a `call`ed subroutine, so that `goto :help` and `goto :usage` end the script.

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
- **Initialize the variables filled by the parsing loop before the loop**, so values inherited from the caller's console are not taken as arguments (see *Initialization*).

## Flag Variables Set from Exit Codes in a Loop

To know after a loop whether a command succeeded at least once (e.g. a search tool found matches in at least one folder), set a flag variable from the command's exit code. Do not infer it from the size or content of an output file: that file may also contain other lines (missing-folder notes, error messages).

Example with `ugrep` (exit codes like `grep`: `0` = matches found, `1` = no match, `2` = error):

```bat
REM 1. Initialize before the loop
for %%V in (FOUND, ERRORS) do set "%%~V="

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

## Output

### Writing an Empty Line

Use `echo.` to write an empty line, to the console or to a file:

```bat
echo.
>> "%OUT%" echo.
```

- `echo.` is preferred for readability: the intent is visible at a glance.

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
REM Indentation
REM Width 18; the literal after %VNAME% must contain at least 18 spaces
set "PAD=%VNAME%                  "
set "PAD=!PAD:~0,18!"
echo [OK-SETAT] !PAD! : "%VVAL%"
```

In a loop over variable names, use the `for` variable directly and read the values with delayed expansion (`%VNAME%` would be expanded once, when the block is parsed):

```bat
setlocal EnableDelayedExpansion
REM Indentation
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
)
```

- The command is enclosed in single quotes (`('...')`); the single quotes inside it are allowed, because `for /f` takes everything between the first and the last single quote. Equivalent form with backquotes: ``for /f "usebackq delims=" %%L in (`powershell ...`) do ...``.
- `"delims="` keeps each line whole, including spaces (the padding).
- Only one PowerShell process for all variables.
- With `EnableDelayedExpansion`, a `!` in the output is removed when `%%L` is used.
