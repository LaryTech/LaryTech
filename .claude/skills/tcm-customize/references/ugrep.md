# ugrep (Text Search Started from Total Commander)

[ugrep](https://github.com/Genivia/ugrep) is a grep-compatible file searcher. Sources: the ugrep README and man page (ugrep 7.8.5), retrieved 2026-12-17.

Installation on Windows (from the ugrep README):

- `winget install Genivia.ugrep`, `choco install ugrep` or `scoop install ugrep`;
- or the release zip from <https://github.com/Genivia/ugrep/releases>, which contains `ugrep.exe` (batch searching) and `ug.exe` (interactive use; loads the `.ugrep` configuration file).

Location used by scripts launched from Total Commander (convention of this skill's user): `%COMMANDER_PATH%\Tools`, then `%WinDir%\Tools`, then `C:\Tools`, then `PATH`.

## Options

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

## Use in a Batch File Launched from Total Commander

Search two words (both must be on the same line) in a folder, append the results to an output file, keep the result in flags, and open the output file in Lister:

```bat
"%UGREP%" -r -H -n -i -F -e "%W1%" --and -e "%W2%" "%DIR%" >> "%OUT%" 2>&1
if errorlevel 2 (set "ERORI=1") else if not errorlevel 1 set "GASIT=1"

start "" "%COMMANDER_EXE%" /S=L "%OUT%"
```

- The flags follow the exit status: `2` and above is an error, `0` is found, `1` is not found (see the batch-custom skill, *Flag Variables Set from Exit Codes in a Loop*).
- `/S=L` opens the output file in Lister without the Total Commander main window (see *Command Line Parameters* in `SKILL.md`).

Rules:

- Quote patterns and paths with `"`, never with `'`: most Windows command utilities keep single quotes as part of the argument (ugrep README).
- Specify file and directory globs with `-g`, not as `GLOB` arguments, especially in recursive searches (ugrep README).
- In a batch file, `%` is doubled: write `-%` as `-%%` and `-%%` as `-%%%%`. A single `%` before a quoted pattern breaks the parsing of the line.
- In the Parameters field of a button, `%` is also written as `%%` (see *Button Parameters* in `SKILL.md`).
- Use `-e` before every pattern that comes from user input: a pattern that starts with `-` would otherwise be read as an option.
- `-F` makes the words literal; without it, characters such as `.`, `*` or `(` are regular expression operators.
- Test the exit status immediately after the ugrep line; any command in between changes it.
