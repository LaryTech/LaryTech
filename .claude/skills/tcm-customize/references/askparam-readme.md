Source: README/tutorial written by the user Ake in the Total Commander forum thread [AskParam: Asks for command-line parameters via GUI dialog](https://www.ghisler.ch/board/viewtopic.php?t=33956&start=135). Text supplied by the user, reproduced verbatim below (the forum page itself was not opened).

---

# Ask Param Readme Instructions

AskParam is a tiny yet powerful _standalone_ application (8kB) written by Total Commander power user ***MVV***.

It provides a fully scriptable GUI dialog that allows users to enter command line parameters into command line instructions in any desired any order.

You can set dialogue title, prompt text and set of suggested strings for drop-down list. Environment variables are expanded anywhere: in started application path, in suggested strings, in full parameter string passed to that application, and in dialog caption and hint text.

You can download it from TotalCmd.net: [AskParam](https://totalcmd.net/plugring/askparam.html)


## General Syntax
`AskParam[.exe] [<params>] [<command to execute>] [<prompt variables>]`
- Parameters get passed on via shell variables %1, %2 etc.
- No space between /flag and its parameter
- No quotes required unless parameter has a space
- Buttons, combobox entries, prompt hints and prompt variables are local to each /p prompt, so they must be set before /p is called.

Essentials:
/c"Caption" - set window title. default AskParam
/c(1)"Left" - set left button text. default OK
/c(2)"Right" - set right button. default Cancel
_Note - button texts must be set before /p called_

Setting and Pre-Selecting Combo Box Elements
/t"Line"
/u"Selected Line"
_Note - combo elements must be set before /p called._

Prompting for parameters:
/p"Param1:" /p"Param2:" - you'll access through `%1 %2`
/p(e)"var: Prompt" - you'll access through %%var%%
/p(h)"Prompt: hint" - give user a hint
/p(e)"var: Prompt: enter your age" _set variable and give a hint to user_
_Note - Parameters are accessed through the usual shell variables %1, %2, etc. or through %%var%% etc. for named variables (recall `%%` means `%` in shell expansion)_

Advanced:
/w Wait for program termination - if you have unusual behaviour, often the solution is adding the /w flag
/rl (locked), /rd (editable) - switch combobox style - _note: this must precede the list entries /t or /u_
/s[0-8] Set show mode (0 - SW_HIDE, 1 - SW_NORMAL, 2 - SW_SHOWMINIMIZED, 3 - SW_SHOWMAXIMIZED etc.)
0 = SW_HIDE — Hides the window and activates another window.
1 = SW_SHOWNORMAL (aka SW_NORMAL) — Activates and displays the window in its normal size/position.
2 = SW_SHOWMINIMIZED — Activates the window and displays it as minimized.
3 = SW_SHOWMAXIMIZED (aka SW_MAXIMIZE) — Activates the window and displays it maximized.
4 = SW_SHOWNOACTIVATE — Displays the window in its most recent size/position but does not activate it.
*5 = SW_SHOW — Activates the window and displays it in its current size/position.
6 = SW_MINIMIZE — Minimizes the window and activates the next top-level window.
7 = SW_SHOWMINNOACTIVE — Displays the window as minimized but does not activate it.
8 = SW_SHOWNA — Displays the window in its current size/position but does not activate it.
/a[-] Turn on/off topmost mode
/e[-] Turn on/off expanding vars in input field
/h[-] Turn on/off password entering mode
/r[-] Turn on/off combobox resetting after each /p
/r! Reset combobox
/q"~" Char to be replaced with double quote
/v[500][:200] Set dialog width and/or height

## Tutorial Examples
Using AskParam is easiest understood through some examples.
Start by creating the following two-line batchfile:

`echo.bat:`
``` batch
echo %*
pause
```
### Basic Prompting

Launch window with an edit box and OK/cancel buttons. Whatever you type will be passed through to the command as variable %1.

`AskParam64.exe /c"Title" /p"Prompt" echo.bat %1`

Use multiple prompts to provide multiple parameters.

`AskParam64.exe /c"Title" /p"Prompt 1" /p"Prompt 2" echo.bat %1 %2`

### Named Variables

If need a lot of variables, you might want to assign them to variables and pass them to the command line like this. Remember that in windows `%%` provides a `%`

`AskParam64.exe /c"Title" /p(e)"var1: Prompt 1" /p(e)"var2: Prompt 2" echo.bat %%var2%% %%var1%%`

_notice the reversed order_

### Prompting with Hints

You can provde your the user a hint like this:
`AskParam64.exe /c"Title" /p(h)"Question: user instruction"`

Or combined with a variable:
`AskParam64.exe /c"Title" /p(e)"age: Age?: enter age in years" echo.bat %%age%%`

### Pre-fill List

When choices are many and fixed, you can provide pre-filled values with a default selection. Note choices must precede prompt.
`AskParam64.exe /c"Title" /tChoice1 /uChoice2 /tChoice3 /p"Prompt" echo.bat %1`

### Configure Buttons

You can customise the left and right button texts. Note button modifiers must precede prompt.
`AskParam64.exe /c"Title" /c(1)"Left" /c(2)"Right" /p"Question" echo.bat %1`

### Launching TC:

Example:
AskParam /c"Launch TC" /tC:\, /uD:\ /tE:\ /p"Left panel:" /tX:\
/tZ:\ /p"Right panel:" "%COMMANDER_PATH%\TOTALCMD.exe"
/N /L="%1" /R="%2"

### Shutting down a PC:

Example (button to shutdown PC after specified number of seconds):
Command: AskParam.exe
Parameters: /c"Shutdown computer after timeout" /t"After 10 minutes: 600" /u"After an hour: 3600" /t"After two hours: 7200" /c(1)"To Be" /c(2)"Not To Be" /p(h)"Shutdown timeout in seconds:" shutdown -s -t %%1
