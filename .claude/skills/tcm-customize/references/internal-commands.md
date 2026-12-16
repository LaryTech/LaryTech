# Total Commander internal commands (version 11.57)

Source: [Total Commander wiki, List of internal commands](https://www.ghisler.ch/wiki/index.php?title=List_of_internal_commands), retrieved 2026-12-16. 470 commands, grouped by the category given on the wiki.

`P?` = Y: the command accepts parameters. In the Parameters column, alternative forms are separated by ` ; `. Placeholders such as `<feature_switch1>` are explained in the skill (*Parameter values*).

## Active panel

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 300 | `cm_SrcComments` | Y | `[<feature_switch1>]` | Active panel: Enable/disable showing comments instead of file details (Ctrl+Shift+F2) |
| 301 | `cm_SrcShort` |  |  | Active panel: Show only filenames (Ctrl+F1) |
| 302 | `cm_SrcLong` |  |  | Active panel: Show all file details (Ctrl+F2) |
| 303 | `cm_SrcTree` |  |  | Active panel: Show folder tree (Ctrl+F8) |
| 304 | `cm_SrcQuickview` | Y | `[<feature_switch1>]` | Active panel: Enable/disable Quick view |
| 306 | `cm_SrcQuickInternalOnly` | Y | `[<feature_switch1>]` | Active panel: Enable/disable Quick view without plugins/multimedia |
| 307 | `cm_SrcHideQuickview` |  |  | Active panel: Disable Quick view |
| 311 | `cm_SrcExecs` |  |  | Active panel: Show only programs (Ctrl+F11) |
| 312 | `cm_SrcAllFiles` |  |  | Active panel: Show all files (Ctrl+F10) |
| 313 | `cm_SrcUserSpec` | Y | `[8,9]` | Active panel: Enable last chosen custom filter, or temporarily save current filter (parameter 8), or load temporarily saved filter (parameter 9) |
| 314 | `cm_SrcUserDef` |  |  | Active panel: Set custom filter (show only certain files/folders) (Ctrl+F12) |
| 321 | `cm_SrcByName` | Y | `[<sort_action>]` | Active panel: Sort by name |
| 322 | `cm_SrcByExt` | Y | `[<sort_action>]` | Active panel: Sort by extension |
| 323 | `cm_SrcBySize` | Y | `[<sort_action>]` | Active panel: Sort by size |
| 324 | `cm_SrcByDateTime` | Y | `[<sort_action>]` | Active panel: Sort by date-time |
| 325 | `cm_SrcUnsorted` |  |  | Active panel: Change sorting to unsorted |
| 330 | `cm_SrcNegOrder` | Y | `[<feature_switch1>,8,9]` | Active panel: Reverse sort order; use "8" to save sort order, use "9" to restore sort order |
| 331 | `cm_SrcOpenDrives` | Y | `[<drive_letter>,\,.,[,=,<char_code>]` | Active panel: Open drive list or go to drive; parameters: <drive_letter> (drive), \ (root of drive), . (parent folder), [ or = (Network), <char_code> (character code of mentioned parameters) |
| 269 | `cm_SrcThumbs` | Y | `[<feature_switch1>]` | Active panel: Thumbnail view (Ctrl+Shift+F1) |
| 270 | `cm_SrcCustomViewMenu` |  |  | Active panel: Show custom columns menu |
| 332 | `cm_SrcPathFocus` |  |  | Focus the path of the active panel |
| 333 | `cm_SrcViewModeList` | Y | `[0-249,<view_name>]` | Active panel: Show custom views menu or switch to specified custom view |

## Left panel

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 100 | `cm_LeftComments` | Y | `[<feature_switch1>]` | Left panel: Enable/disable showing comments instead of file details |
| 101 | `cm_LeftShort` |  |  | Left panel: Show only filenames |
| 102 | `cm_LeftLong` |  |  | Left panel: Show all file details |
| 103 | `cm_LeftTree` |  |  | Left panel: Show folder tree |
| 104 | `cm_LeftQuickview` | Y | `[<feature_switch1>]` | Left panel: Enable/disable Quick view |
| 106 | `cm_LeftQuickInternalOnly` | Y | `[<feature_switch1>]` | Left panel: Enable/disable Quick view without plugins/multimedia |
| 107 | `cm_LeftHideQuickview` |  |  | Left panel: Disable Quick view |
| 111 | `cm_LeftExecs` |  |  | Left panel: Show only programs |
| 112 | `cm_LeftAllFiles` |  |  | Left panel: Show all files |
| 113 | `cm_LeftUserSpec` | Y | `[8,9]` | Left panel: Enable last chosen custom filter, or temporarily save current filter (parameter 8), or load temporarily saved filter (parameter 9) |
| 114 | `cm_LeftUserDef` |  |  | Left panel: Set custom filter (show only certain files/folders) |
| 121 | `cm_LeftByName` | Y | `[<sort_action>]` | Left panel: Sort by name |
| 122 | `cm_LeftByExt` | Y | `[<sort_action>]` | Left panel: Sort by extension |
| 123 | `cm_LeftBySize` | Y | `[<sort_action>]` | Left panel: Sort by size |
| 124 | `cm_LeftByDateTime` | Y | `[<sort_action>]` | Left panel: Sort by date-time |
| 125 | `cm_LeftUnsorted` |  |  | Left panel: Change sorting to unsorted |
| 130 | `cm_LeftNegOrder` | Y | `[<feature_switch1>,8,9]` | Left panel: Reverse sort order; use "8" to save sort order, use "9" to restore sort order |
| 131 | `cm_LeftOpenDrives` | Y | `[<drive_letter>,\,.,[,=,<char_code>]` | Left panel: Open drive list or go to drive; parameters: <drive_letter> (drive), \ (root of drive), . (parent folder), [ or = (Network), <char_code> (character code of mentioned parameters) |
| 132 | `cm_LeftPathFocus` |  |  | Focus the path of the left panel |
| 2034 | `cm_LeftDirBranch` | Y | `[<feature_switch1>]` | Left panel: Branch view |
| 2047 | `cm_LeftDirBranchSel` | Y | `[<feature_switch1>]` | Left panel: Branch view, only selected |
| 69 | `cm_LeftThumbs` | Y | `[<feature_switch1>]` | Left panel: Thumbnail view |
| 70 | `cm_LeftCustomViewMenu` |  |  | Left panel: Show custom columns menu |
| 133 | `cm_LeftViewModeList` | Y | `[0-249,<view_name>]` | Left panel: Show custom views menu or switch to specified custom view |

## Right panel

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 200 | `cm_RightComments` | Y | `[<feature_switch1>]` | Right panel: Enable/disable showing comments instead of file details |
| 201 | `cm_RightShort` |  |  | Right panel: Show only filenames |
| 202 | `cm_RightLong` |  |  | Right panel: Show all file details |
| 203 | `cm_RightTree` |  |  | Right panel: Show folder tree |
| 204 | `cm_RightQuickview` | Y | `[<feature_switch1>]` | Right panel: Enable/disable Quick view |
| 206 | `cm_RightQuickInternalOnly` | Y | `[<feature_switch1>]` | Right panel: Enable/disable Quick view without plugins/multimedia |
| 207 | `cm_RightHideQuickview` |  |  | Right panel: Disable Quick view |
| 211 | `cm_RightExecs` |  |  | Right panel: Show only programs |
| 212 | `cm_RightAllFiles` |  |  | Right panel: Show all files |
| 213 | `cm_RightUserSpec` | Y | `[8,9]` | Right panel: Enable last chosen custom filter, or temporarily save current filter (parameter 8), or load temporarily saved filter (parameter 9) |
| 214 | `cm_RightUserDef` |  |  | Right panel: Set custom filter (show only certain files/folders) |
| 221 | `cm_RightByName` | Y | `[<sort_action>]` | Right panel: Sort by name |
| 222 | `cm_RightByExt` | Y | `[<sort_action>]` | Right panel: Sort by extension |
| 223 | `cm_RightBySize` | Y | `[<sort_action>]` | Right panel: Sort by size |
| 224 | `cm_RightByDateTime` | Y | `[<sort_action>]` | Right panel: Sort by date-time |
| 225 | `cm_RightUnsorted` |  |  | Right panel: Change sorting to unsorted |
| 230 | `cm_RightNegOrder` | Y | `[<feature_switch1>,8,9]` | Right panel: Reverse sort order; use "8" to save sort order, use "9" to restore sort order |
| 231 | `cm_RightOpenDrives` | Y | `[<drive_letter>,\,.,[,=,<char_code>]` | Right panel: Open drive list or go to drive; parameters: <drive_letter> (drive), \ (root of drive), . (parent folder), [ or = (Network), <char_code> (character code of mentioned parameters) |
| 232 | `cm_RightPathFocus` |  |  | Focus the path of the right panel |
| 2035 | `cm_RightDirBranch` | Y | `[<feature_switch1>]` | Right panel: Branch view |
| 2048 | `cm_RightDirBranchSel` | Y | `[<feature_switch1>]` | Right panel: Branch view, only selected |
| 169 | `cm_RightThumbs` | Y | `[<feature_switch1>]` | Right panel: Thumbnail view |
| 170 | `cm_RightCustomViewMenu` |  |  | Right panel: Show custom columns menu |
| 233 | `cm_RightViewModeList` | Y | `[0-249,<view_name>]` | Right panel: Show custom views menu or switch to specified custom view |

## File operation

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 903 | `cm_List` | Y | `[/[A,S,V,F,N][T[1-8]][C<codepage>][P<plugin>]] [<filename>]` | View with Lister |
| 1006 | `cm_ListInternalOnly` | Y | `[/[A,S,V,F,N][T[1-8]][C<codepage>][P<plugin>]] [<filename>]` | View single file with Lister without plugins/multimedia |
| 2933 | `cm_ListInternalMulti` | Y | `[/[A,S,V,F,N][T[1-8]][C<codepage>][P<plugin>]] [<filename>]` | View selected files with Lister without plugins/multimedia |
| 2934 | `cm_ListOnly` | Y | `[/[A,S,V,F,N][T[1-8]][C<codepage>][P<plugin>]] [<filename>]` | View single file with Lister with plugins/multimedia |
| 2935 | `cm_ListMulti` | Y | `[/[A,S,V,F,N][T[1-8]][C<codepage>][P<plugin>]] [<filename>]` | View selected files with Lister with plugins/multimedia |
| 3026 | `cm_ListExternal` | Y | `[<filename>]` | Opens file under cursor or specified file with external viewer defined for this file type, or default external viewer otherwise |
| 904 | `cm_Edit` | Y | `[/[C][T[="<folder>"]][N=["<filenames or template>",<<filenames or template>>]][G[0,1]][L[0-3]][V="<verb>"]]` | Edit files and create new files if they don't exist; options: C (create if not exist), T (templates for new files), N (filenames), G (start immediately), L (launch editor or associated program), V (verb) |
| 2931 | `cm_EditNewFile` | Y | `[1]` | Create and edit new text file; parameters: 1 (don't edit the new file) |
| 2943 | `cm_EditFileMenu` |  |  | Choose from various file types to create a new file |
| 2932 | `cm_EditExistingFile` |  |  | Edit file under cursor |
| 905 | `cm_Copy` | Y | `[/[P[0,1]][V[0,1]][B[0-2]][O[0-9]][R[0,1]][S[0,1]][H[0,1]][A[0,1]][G[0,1]][T="<folder>"][W="<filter>"]]` | Copy files/folders; options: P (copy NTFS permissions), V (verify), B (background), O (overwrite), R (preserve paths), S (skip unreadable), H (skip confirmation special files), A (multiple target folders), G (start immediately), T (target file), W (filter files, double all enclosed double quotes) |
| 3100 | `cm_CopySamepanel` |  |  | Copy files/folders to the same folder |
| 3101 | `cm_CopyOtherpanel` |  |  | Copy files/folders to inactive panel |
| 906 | `cm_RenMov` | Y | `[/[P[0,1]][V[0,1]][B[0-2]][O[0-9]][R[0,1]][S[0,1]][H[0,1]][G[0,1]][T="<folder>"][W="<filter>"]]` | Move or rename files/folders; options: P (copy NTFS permissions), V (verify), B (background), O (overwrite), R (preserve paths), S (skip unreadable), H (skip confirmation special files), G (start immediately), T (target file), W (filter files, double all enclosed double quotes) |
| 907 | `cm_MkDir` | Y | `[/N=["<names or template>",<<names or template>>][/G][/L[0-2]][/S="folder"][/s="folder"][/W]]` | Create new folder(s); options: N (names), G (start immediately), L (move cursor or enter folder), S (base folder), s (base folder, but don't create), W (no warning on failure) |
| 911 | `cm_MkDirOther` |  |  | Inactive panel: Create new folder(s) |
| 908 | `cm_Delete` |  |  | Delete files/folders |
| 518 | `cm_TestArchive` |  |  | Test integrity of selected archives |
| 508 | `cm_PackFiles` | Y | `[/[T="<archive>"][D[0,1]][R[0,1]][S[0,1]][M[0,1]][X[0,1]][O[0-4,7,8]][A[0,1]][B[0,1]][C[-1,0,1,2,3]][P="<password>"][G[0,1]][E="<extension>"][Z[0-10][F="<options>"]]]` | Pack files/folders; options: T (target archive), D (pack paths), R (pack subfolders), S (multiple disk), M (delete after packing), X (self extracting), O (overwrite), A (separate archives), B (leave out base folder), C (Encrypt), P (password), G (start immediately), E (packer), F (additional 7-Zip options), Z (zip compression) |
| 2955 | `cm_CopyToArchive` |  |  | Pack files/folders |
| 2956 | `cm_MoveToArchive` |  |  | Pack files/folders and delete the originals |
| 509 | `cm_UnpackFiles` | Y | `[/[T="<folder>"][D[0,1]][O[0-4,7,8]][S[0,1]][P="<password>"][A="<password>"][G[0,1]][W="<filter>"]]` | Unpack archives; options: T (target folder), D (unpack paths), O (overwrite), S (extract archives to separate folders), P (password), A (password for encrypted filenames), G (start immediately), W (filter files, double all enclosed double quotes, /W="" unpacks selection from open archive) |
| 1002 | `cm_RenameOnly` |  |  | Rename files/folders (Shift+F6) |
| 1007 | `cm_RenameSingleFile` |  |  | Rename file under cursor |
| 1005 | `cm_MoveOnly` |  |  | Move files/folders (F6) |
| 1003 | `cm_Properties` |  |  | Show Properties (single file/folder) or calculate occupied space (multiple files/folders) |
| 1008 | `cm_ModernShare` |  |  | Share files with contacts, nearby devices, or apps (Windows 10+) |
| 1004 | `cm_CreateShortcut` | Y | `[/[B[0-2]][O[0-9]][G[0,1]][T="<folder>"][W="<filter>"]]` | Create shortcut files (.lnk); options: B (background), O (overwrite), G (start immediately), T (target folder), W (filter files, double all enclosed double quotes) |
| 1001 | `cm_Return` |  |  | Simulate pressing the Enter key |
| 2800 | `cm_OpenAsUser` |  |  | Open program under cursor as different user |
| 560 | `cm_Split` |  |  | Split a file into multiple parts |
| 561 | `cm_Combine` |  |  | Combine file parts into a single file |
| 562 | `cm_Encode` |  |  | Encode file using MIME/UUE/XXE |
| 563 | `cm_Decode` |  |  | Decode MIME/UUE/XXE/BinHex/yEnc encoded file |
| 564 | `cm_CRCcreate` |  |  | Create checksum (hash/digest) file(s) for selected files/folders |
| 565 | `cm_CRCcheck` |  |  | Verify selected checksum (hash/digest) file(s) |
| 502 | `cm_SetAttrib` |  |  | Change attributes |

## Configuration

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 490 | `cm_Config` |  |  | Open configuration options (opens first page: Layout) |
| 476 | `cm_LayoutConfig` |  |  | Open configuration page Layout |
| 486 | `cm_DisplayConfig` |  |  | Open configuration page Display |
| 477 | `cm_IconConfig` |  |  | Open configuration page Icons |
| 492 | `cm_FontConfig` |  |  | Open configuration page Font |
| 494 | `cm_ColorConfig` |  |  | Open configuration page Colors |
| 497 | `cm_ConfTabChange` |  |  | Open configuration page Tabstops/Data Formats |
| 488 | `cm_DirTabsConfig` |  |  | Open configuration page Folder Tabs |
| 483 | `cm_CustomColumnConfig` |  |  | Open configuration page Custom Columns |
| 2920 | `cm_CustomColumnDlg` |  |  | Change current custom columns |
| 2939 | `cm_ConfigViewModes` |  |  | Open configuration page View Mode |
| 2940 | `cm_ConfigViewModeSwitch` |  |  | Open configuration page Auto Switch Mode (Auto-switch view modes) |
| 499 | `cm_LanguageConfig` |  |  | Open configuration page Language |
| 516 | `cm_Config2` |  |  | Open configuration page Operation |
| 496 | `cm_EditConfig` |  |  | Open configuration page Edit/View (Editor and Viewer) |
| 3036 | `cm_ConfigLister` |  |  | Open Lister's configuration options |
| 487 | `cm_CopyConfig` |  |  | Open configuration page Copy/Delete |
| 478 | `cm_RefreshConfig` |  |  | Open configuration page Refresh (auto-refresh file data) |
| 479 | `cm_QuickSearchConfig` |  |  | Open configuration page Quick Search |
| 489 | `cm_FtpConfig` |  |  | Open configuration page FTP |
| 484 | `cm_PluginsConfig` |  |  | Open configuration page Plugins |
| 482 | `cm_ThumbnailsConfig` |  |  | Open configuration page Thumbnails |
| 481 | `cm_LogConfig` |  |  | Open configuration page Log file |
| 480 | `cm_IgnoreConfig` |  |  | Open configuration page Ignore list |
| 475 | `cm_HistoryConfig` |  |  | Open configuration page History |
| 491 | `cm_PackerConfig` |  |  | Open configuration page Packer |
| 485 | `cm_ZipPackerConfig` |  |  | Open configuration page Zip packer |
| 474 | `cm_7ZipPackerConfig` |  |  | Open configuration page 7-Zip packer |
| 495 | `cm_Confirmation` |  |  | Open configuration page Misc. (confirmations, hotkeys, aliases, sounds) |
| 493 | `cm_ConfigSavePos` |  |  | Save position and size of the Total Commander window and column widths of the file panels |
| 498 | `cm_ButtonConfig` |  |  | Change button bar |
| 583 | `cm_ButtonConfig2` |  |  | Change vertical button bar |
| 580 | `cm_ConfigSaveSettings` |  |  | Save settings |
| 581 | `cm_ConfigChangeIniFiles` |  |  | Open the main configuration files in Notepad |
| 582 | `cm_ConfigSaveDirHistory` |  |  | Save folder history and frequently visited folders list |
| 700 | `cm_ChangeStartMenu` |  |  | Change Start menu |

## Network

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 512 | `cm_NetConnect` |  |  | Network connections |
| 513 | `cm_NetDisconnect` |  |  | Disconnect network drives |
| 514 | `cm_NetShareDir` |  |  | Share current folder |
| 515 | `cm_NetUnshareDir` |  |  | Unshare current folder |
| 2204 | `cm_AdministerServer` |  |  | Show administrative shares on the currently accessed server during the Total Commander session (to go to \\server\c$ etc.) |
| 2203 | `cm_ShowFileUser` |  |  | Show which remote user has opened a local file (run as administrator) |

## Miscellaneous

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 503 | `cm_GetFileSpace` |  |  | Calculate occupied space (Ctrl+L) |
| 505 | `cm_VolumeId` |  |  | Set volume label |
| 510 | `cm_VersionInfo` |  |  | Show Properties of selected file(s)/folder(s) |
| 511 | `cm_ExecuteDOS` |  |  | Open command prompt window |
| 533 | `cm_CompareDirs` | Y | `[0-2]` | Compare file panels: mark newer files and files unique to one side (Shift+F2); parameters: 0 (same as no parameter), 1 (only mark unique files), 2 (mark files with different sizes and unique files) |
| 536 | `cm_CompareDirsWithSubdirs` | Y | `[0-2]` | Compare file panels: mark newer files and files/folders unique to one side; parameters: 0 (same as no parameter), 1 (only mark unique files/folders), 2 (mark files with different sizes and unique files/folders) |
| 2500 | `cm_ContextMenu` |  |  | Show context menu (Shift+F10/Menu key) |
| 3020 | `cm_DriveContextMenu` |  |  | Show drive context menu |
| 2927 | `cm_ContextMenuInternal` |  |  | Show context menu for internal associations |
| 2928 | `cm_ContextMenuInternalCursor` |  |  | Show context menu for internal associations for file under cursor |
| 2930 | `cm_ShowRemoteMenu` |  |  | Context menu for Media Center remote control (Play/Pause) |
| 2600 | `cm_SyncChangeDir` | Y | `[<feature_switch1>]` | Synchronous folder changing (try to go to the same subfolder in the other panel too) |
| 2700 | `cm_EditComment` |  |  | Edit file comment |
| 4001 | `cm_FocusLeft` |  |  | Focus the left file list |
| 4002 | `cm_FocusRight` |  |  | Focus the right file list |
| 4005 | `cm_FocusSrc` |  |  | Focus the file list of the active panel |
| 4006 | `cm_FocusTrg` |  |  | Focus the file list of the inactive panel |
| 4003 | `cm_FocusCmdLine` |  |  | Focus the command line |
| 4004 | `cm_FocusButtonBar` |  |  | Focus the button bar (Alt+Shift+F11) |
| 4007 | `cm_FocusLeftTree` |  |  | Focus the left separate tree |
| 4008 | `cm_FocusRightTree` |  |  | Focus the right separate tree |
| 4009 | `cm_FocusSrcTree` |  |  | Focus the separate tree of the active panel |
| 4010 | `cm_FocusTrgTree` |  |  | Focus the separate tree of the inactive panel |
| 4011 | `cm_FocusMainMenu` |  |  | Focus the main menu (F10) |
| 4012 | `cm_FocusButtonBarVertical` |  |  | Focus the vertical button bar (Alt+Shift+F12) |
| 2014 | `cm_CountDirContent` |  |  | Active panel: Show sizes of folders instead <DIR> (Alt+Shift+Enter) (Abort with Esc) |
| 2913 | `cm_UnloadPlugins` | Y | `[0-31]` | Unload plugins |
| 534 | `cm_DirMatch` |  |  | Compare file panels: mark newer files (and unique files), hide files with the same time stamp and file size |
| 531 | `cm_Exchange` |  |  | Swap left and right file list (Ctrl+U) |
| 532 | `cm_MatchSrc` |  |  | Inactive panel: Go to the same folder as active panel |
| 2918 | `cm_ReloadSelThumbs` |  |  | Reload selected thumbnails |
| 2945 | `cm_ReloadBarIcons` |  |  | Force reload icons in button bars and main menu |
| 2958 | `cm_ReloadFileIcons` |  |  | Reload all file list icons and overlays |

## Parallel port

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2300 | `cm_DirectCableConnect` |  |  | Connect to other PC by cable (via USB or parallel port) |
| 2301 | `cm_NTinstallDriver` |  |  | Install parallel port driver on an NT based OS (run as administrator) |
| 2302 | `cm_NTremoveDriver` |  |  | Remove parallel port driver on an NT based OS (run as administrator) |

## Print

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2027 | `cm_PrintDir` |  |  | Print selected files/folders |
| 2028 | `cm_PrintDirSub` |  |  | Print selected files/folders including subfolders |
| 504 | `cm_PrintFile` |  |  | Print file (Ctrl+F9) |

## Select / unselect

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 521 | `cm_SpreadSelection` |  |  | Select group (Num +) (files only or also folders, depending on configuration) |
| 546 | `cm_SpreadSelectionCurrentExt` |  |  | Select group, suggest extension of file under cursor (files only or also folders, depending on configuration) |
| 3311 | `cm_SelectBoth` |  |  | Select group (files and folders) |
| 3312 | `cm_SelectFiles` |  |  | Select group (files only) |
| 3313 | `cm_SelectFolders` |  |  | Select group (folders only) |
| 522 | `cm_ShrinkSelection` |  |  | Unselect group (Num -) (files only or also folders, depending on configuration) |
| 547 | `cm_ShrinkSelectionCurrentExt` |  |  | Unselect group, suggest extension of file under cursor (files only or also folders, depending on configuration) |
| 3314 | `cm_ClearFiles` |  |  | Unselect group (files only) |
| 3315 | `cm_ClearFolders` |  |  | Unselect group (folders only) |
| 3316 | `cm_ClearSelCfg` |  |  | Unselect group (files only or also folders, depending on configuration) |
| 523 | `cm_SelectAll` | Y | `[[-]<number>]` | Select all (Ctrl Num +) (files only or also folders, depending on configuration); parameter: select every n-th line downwards from the current position (upwards if negative) |
| 3301 | `cm_SelectAllBoth` | Y | `[[-]<number>]` | Select both files+folders; parameter: select every n-th line downwards from the current position (upwards if negative) |
| 3302 | `cm_SelectAllFiles` | Y | `[[-]<number>]` | Select all files; parameter: select every n-th line downwards from the current position (upwards if negative) |
| 3303 | `cm_SelectAllFolders` | Y | `[[-]<number>]` | Select all folders; parameter: select every n-th line downwards from the current position (upwards if negative) |
| 524 | `cm_ClearAll` | Y | `[[-]<number>]` | Unselect all (Ctrl Num -) (files and folders); parameter: unselect every n-th line downwards from the current position (upwards if negative) |
| 3304 | `cm_ClearAllFiles` | Y | `[[-]<number>]` | Unselect all files; parameter: unselect every n-th line downwards from the current position (upwards if negative) |
| 3305 | `cm_ClearAllFolders` | Y | `[[-]<number>]` | Unselect all folders; parameter: unselect every n-th line downwards from the current position (upwards if negative) |
| 3306 | `cm_ClearAllCfg` | Y | `[[-]<number>]` | Unselect all (files only or also folders, depending on configuration); parameter: unselect every n-th line downwards from the current position (upwards if negative) |
| 525 | `cm_ExchangeSelection` |  |  | Invert selection (Num *) (files only or also folders, depending on configuration) |
| 3321 | `cm_ExchangeSelBoth` |  |  | Invert selection (files and folders) |
| 3322 | `cm_ExchangeSelFiles` |  |  | Invert selection (files only) |
| 3323 | `cm_ExchangeSelFolders` |  |  | Invert selection (folders only) |
| 527 | `cm_SelectCurrentExtension` |  |  | Select all files with the same filename extension (Alt Num +) |
| 528 | `cm_UnselectCurrentExtension` |  |  | Unselect all files with the same filename extension (Alt Num -) |
| 541 | `cm_SelectCurrentName` |  |  | Select all files with the same name |
| 542 | `cm_UnselectCurrentName` |  |  | Unselect all files with the same name |
| 543 | `cm_SelectCurrentNameExt` |  |  | Select all files with the same name and extension |
| 544 | `cm_UnselectCurrentNameExt` |  |  | Unselect all files with the same name and extension |
| 537 | `cm_SelectCurrentPath` |  |  | Select all in the same path (for branch view and search results) |
| 538 | `cm_UnselectCurrentPath` |  |  | Unselect all in the same path (for branch view and search results) |
| 529 | `cm_RestoreSelection` |  |  | Restore file selection (Num /) |
| 530 | `cm_SaveSelection` |  |  | Temporarily save selection |
| 2031 | `cm_SaveSelectionToFile` |  |  | Save file selection to file |
| 2041 | `cm_SaveSelectionToFileA` |  |  | Save file selection to file (ANSI) |
| 2042 | `cm_SaveSelectionToFileW` |  |  | Save file selection to file (Unicode) |
| 2039 | `cm_SaveDetailsToFile` |  |  | Save all shown columns to file |
| 2043 | `cm_SaveDetailsToFileA` |  |  | Save all shown columns to file (ANSI) |
| 2044 | `cm_SaveDetailsToFileW` |  |  | Save all shown columns to file (Unicode) |
| 2093 | `cm_SaveHdrDetailsToFile` |  |  | Save all shown columns to file, with headers |
| 2094 | `cm_SaveHdrDetailsToFileA` |  |  | Save all shown columns to file, with headers (ANSI) |
| 2095 | `cm_SaveHdrDetailsToFileW` |  |  | Save all shown columns to file, with headers (Unicode) |
| 2032 | `cm_LoadSelectionFromFile` |  |  | Read file selection from file |
| 2033 | `cm_LoadSelectionFromClip` |  |  | Read file selection from clipboard |
| 2936 | `cm_Select` | Y | `[[-]<number>]` | Select a number of files/folders and go to the next one; default is 1 file/folder; any negative parameter selects only current item and the cursor stays in place |
| 2937 | `cm_UnSelect` | Y | `[[-]<number>]` | Remove selection of a number of files/folders and go to the next one; default is 1 file/folder; any negative parameter unselects only current item and the cursor stays in place |
| 2938 | `cm_Reverse` | Y | `[[-]<number>]` | Reverse selection of a number of files/folders and go to the next one; default is 1 file/folder; any negative parameter toggles only current item and the cursor stays in place |

## Security

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2200 | `cm_EditPermissionInfo` |  |  | Permissions dialog (NTFS) (Windows NT/XP) |
| 2201 | `cm_EditAuditInfo` |  |  | File auditing (NTFS) (Windows NT/XP) |
| 2202 | `cm_EditOwnerInfo` |  |  | Take ownership (NTFS) (Windows NT/XP) |

## Clipboard

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2007 | `cm_CutToClipboard` |  |  | Cut selected files/folders to clipboard (Ctrl+X) |
| 2008 | `cm_CopyToClipboard` |  |  | Copy selected files/folders to clipboard (Ctrl+C) (Ctrl+Insert) |
| 2009 | `cm_PasteFromClipboard` |  |  | Paste file(s)/folder(s) in active file panel (Ctrl+V) (Shift+Insert) |
| 2017 | `cm_CopyNamesToClip` |  |  | Copy filenames to clipboard |
| 2018 | `cm_CopyFullNamesToClip` |  |  | Copy filenames with full path to clipboard |
| 2021 | `cm_CopyNetNamesToClip` |  |  | Copy filenames with full UNC path to clipboard |
| 3035 | `cm_CopyPathOfFilesToClip` |  |  | Copy paths of selected files/folders to clipboard |
| 2029 | `cm_CopySrcPathToClip` |  |  | Active panel: Copy path to clipboard |
| 2030 | `cm_CopyTrgPathToClip` |  |  | Inactive panel: Copy path to clipboard |
| 2036 | `cm_CopyFileDetailsToClip` | Y | `[<number>]` | Copy file details to clipboard; copy all shown details or only those specified by the parameter |
| 2037 | `cm_CopyFpFileDetailsToClip` | Y | `[<number>]` | Copy file details to clipboard with full paths; copy all shown details or only those specified by the parameter |
| 2038 | `cm_CopyNetFileDetailsToClip` | Y | `[<number>]` | Copy file details to clipboard with UNC paths; copy all shown details or only those specified by the parameter |
| 2090 | `cm_CopyHdrFileDetailsToClip` | Y | `[<number>]` | Copy file details to clipboard with headers; copy all shown details or only those specified by the parameter |
| 2091 | `cm_CopyHdrFpFileDetailsToClip` | Y | `[<number>]` | Copy file details to clipboard with headers and full paths; copy all shown details or only those specified by the parameter |
| 2092 | `cm_CopyHdrNetFileDetailsToClip` | Y | `[<number>]` | Copy file details to clipboard with headers and UNC paths; copy all shown details or only those specified by the parameter |

## FTP

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 550 | `cm_FtpConnect` |  |  | Open the FTP Connection Manager (Ctrl+F) |
| 551 | `cm_FtpNew` |  |  | Connect to an FTP server or download a file (Ctrl+N) |
| 552 | `cm_FtpDisconnect` |  |  | Close an FTP connection |
| 553 | `cm_FtpHiddenFiles` | Y | `[<feature_switch1>]` | Show/hide hidden FTP files (filenames that start with a dot) |
| 554 | `cm_FtpAbort` |  |  | Abort current FTP command |
| 555 | `cm_FtpResumeDownload` |  |  | Resume aborted FTP download |
| 556 | `cm_FtpSelectTransferMode` |  |  | Select Binary, ASCII or Auto transfer mode |
| 557 | `cm_FtpAddToList` |  |  | Add selected files to download list |
| 558 | `cm_FtpDownloadList` |  |  | Download files listed in a download list (uploads and some file operations are also supported) |

## Navigation

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 570 | `cm_GotoPreviousDir` |  |  | Go to previous folder in folder history |
| 571 | `cm_GotoNextDir` |  |  | Go to next folder in folder history |
| 572 | `cm_DirectoryHistory` |  |  | Show folder history (filter folders where you didn't stay long) (Alt+Down) |
| 575 | `cm_DirectoryHistoryNoThinning` |  |  | Show folder history (unfiltered) (Alt+Shift+Down) |
| 573 | `cm_GotoPreviousLocalDir` |  |  | Go to previous folder in folder history, no ftp |
| 574 | `cm_GotoNextLocalDir` |  |  | Go to next folder in folder history, no ftp |
| 526 | `cm_DirectoryHotlist` | Y | `[0-5,8-13]` | Open Directory Hotlist (Ctrl+D); parameter: specifies position of hotlist and whether index numbers are shown |
| 2001 | `cm_GoToRoot` |  |  | Go to root folder (Ctrl+\) |
| 2002 | `cm_GoToParent` |  |  | Go to parent folder (Ctrl+PgUp) |
| 2003 | `cm_GoToDir` |  |  | Open folder or (executable) archive under cursor (Ctrl+PgDn) |
| 2121 | `cm_OpenDesktop` |  |  | Go to the virtual folder Desktop |
| 2122 | `cm_OpenDrives` |  |  | Go to the virtual folder This PC (My Computer) |
| 2123 | `cm_OpenControls` |  |  | Go to the virtual folder Control Panel |
| 2124 | `cm_OpenFonts` |  |  | Go to the virtual folder Fonts |
| 2125 | `cm_OpenNetwork` |  |  | Go to the virtual folder Network (Network neighborhood) |
| 2126 | `cm_OpenPrinters` |  |  | Go to the virtual folder Printers |
| 2127 | `cm_OpenRecycled` |  |  | Go to the virtual folder Recycle Bin |
| 500 | `cm_CdTree` |  |  | Open the directory tree dialog to navigate to a folder (Alt+F10) |
| 2024 | `cm_TransferLeft` |  |  | Show folder under cursor in left panel (Ctrl+Left) |
| 2025 | `cm_TransferRight` |  |  | Show folder under cursor in right panel (Ctrl+Right) |
| 2912 | `cm_EditPath` |  |  | Edit path field above file list |
| 2049 | `cm_GoToFirstEntry` | Y | `[<number>]` | Place cursor on first folder or file and move down the specified number of times |
| 2050 | `cm_GoToFirstFile` | Y | `[<number>]` | Place cursor on first file and move down the specified number of times |
| 2051 | `cm_GotoNextDrive` |  |  | Go one drive up (C->D) |
| 2052 | `cm_GotoPreviousDrive` |  |  | Go one drive down (D->C) |
| 2053 | `cm_GotoNextSelected` |  |  | Go to next selected file |
| 2054 | `cm_GotoPrevSelected` |  |  | Go to previous selected file |
| 2055 | `cm_GotoNext` |  |  | Go to next file |
| 2056 | `cm_GotoPrev` |  |  | Go to previous file |
| 2057 | `cm_GoToLast` |  |  | Go to last file |
| 2061-2086 | `cm_GotoDrive[A,C-F,Z]` |  |  | Go to the specified drive |
| 3025 | `cm_OpenDriveByIndex` | Y | `[<drive_idx>]` | Go to drive by index number in drive button bar or drive combo-box |

## Help

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 610 | `cm_HelpIndex` |  |  | Open the Help Index page |
| 620 | `cm_Keyboard` |  |  | Open Help page "Keyboard layout" |
| 630 | `cm_Register` |  |  | Open Help page "How to order Total Commander" |
| 640 | `cm_VisitHomepage` |  |  | Visit https://www.ghisler.com/ |
| 650 | `cm_CheckForUpdates` |  |  | Check for Total Commander updates |
| 690 | `cm_About` |  |  | Show Total Commander's version information |

## Window

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 24340 | `cm_Exit` | Y | `[0-31]` | Exit or restart Total Commander |
| 2000 | `cm_Minimize` |  |  | Minimize Total Commander |
| 2015 | `cm_Maximize` |  |  | Maximize Total Commander window |
| 2016 | `cm_Restore` |  |  | Restore Total Commander window (from maximized state) |

## Command line

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2004 | `cm_ClearCmdLine` |  |  | Clear the command line |
| 2005 | `cm_NextCommand` |  |  | Next command line |
| 2006 | `cm_PrevCommand` |  |  | Previous command line |
| 2019 | `cm_AddPathToCmdline` |  |  | Copy path to command line |
| 3021 | `cm_AddFileNameToCmdline` |  |  | Copy filename to command line (Ctrl+Enter) |
| 3022 | `cm_AddPathAndFileNameToCmdline` |  |  | Copy full filename (including path) to command line (Ctrl+Shift+Enter) |
| 3023 | `cm_ShowCmdLineHistory` | Y | `[<feature_switch1>]` | Open/close command line history (ALT+F8) |

## Tools

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2400 | `cm_MultiRenameFiles` |  |  | Open the Multi-Rename Tool |
| 506 | `cm_SysInfo` |  |  | System information |
| 559 | `cm_OpenTransferManager` |  |  | Open the Background Transfer Manager |
| 501 | `cm_SearchFor` |  |  | Open the Search tool (Alt+F7) |
| 517 | `cm_SearchForInCurdir` | Y | `[<drive_letter>,<char_code>]` | Search in folder under the cursor or in specified drive |
| 545 | `cm_SearchStandalone` |  |  | Search in separate process (Alt+Shift+F7) |
| 2020 | `cm_FileSync` |  |  | Synchronize folders |
| 507 | `cm_Associate` |  |  | Define associations |
| 519 | `cm_InternalAssociate` |  |  | Define internal associations |
| 2022 | `cm_CompareFilesByContent` |  |  | File comparison |
| 2040 | `cm_IntCompareFilesByContent` |  |  | Use internal compare tool |
| 2924 | `cm_CommandBrowser` |  |  | Browse and create internal commands |
| 2941 | `cm_SeparateQuickView` | Y | `[<feature_switch1>]` | Enable/disable Separate Quick view window |
| 2942 | `cm_SeparateQuickInternalOnly` | Y | `[<feature_switch1>]` | Enable/disable Separate Quick view window without plugins/multimedia |
| 2946 | `cm_UpdateQuickView` |  |  | Reload file in Quick view panel |

## View

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2901 | `cm_VisButtonbar` | Y | `[<feature_switch2>]` | Show/hide button bar |
| 2944 | `cm_VisButtonbar2` | Y | `[<feature_switch2>]` | Show/hide vertical button bar |
| 2902 | `cm_VisDriveButtons` | Y | `[<feature_switch2>]` | Show/hide drive button bars |
| 2903 | `cm_VisTwoDriveButtons` | Y | `[<feature_switch2>]` | Show/hide two drive bars |
| 2904 | `cm_VisFlatDriveButtons` | Y | `[<feature_switch2>]` | Buttons: Flat/normal mode |
| 2905 | `cm_VisFlatInterface` | Y | `[<feature_switch2>]` | Interface: Flat/normal mode |
| 2906 | `cm_VisDriveCombo` | Y | `[<feature_switch2>]` | Show/hide drive combobox |
| 2907 | `cm_VisCurDir` | Y | `[<feature_switch2>]` | Show/hide current folder |
| 2926 | `cm_VisBreadCrumbs` | Y | `[<feature_switch2>]` | Show/hide Breadcrumb bar |
| 2908 | `cm_VisTabHeader` | Y | `[<feature_switch2>]` | Show/hide tab header (sorting) |
| 2909 | `cm_VisStatusbar` | Y | `[<feature_switch2>]` | Show/hide status bar |
| 2910 | `cm_VisCmdLine` | Y | `[<feature_switch2>]` | Show/hide Command line |
| 2911 | `cm_VisKeyButtons` | Y | `[<feature_switch2>]` | Show/hide function key buttons |
| 2914 | `cm_ShowHint` |  |  | Show full filename of file under cursor in a tooltip (and place mouse cursor on it) |
| 2915 | `cm_ShowQuickSearch` |  |  | Start quick search for files in the active panel |
| 3018 | `cm_QuickSearch` |  |  | Start quick search for files in the active panel (filter off) |
| 3019 | `cm_QuickFilter` | Y | `[1]` | Start quick search for files in the active panel (filter on); parameter "1" restores last used quick filter (like Ctrl+Shift+S) |
| 305 | `cm_VerticalPanels` | Y | `[<feature_switch1>]` | File windows above each other |
| 2010 | `cm_SwitchLongNames` | Y | `[<feature_switch2>]` | Turn long names on and off |
| 540 | `cm_RereadSource` | Y | `[1-3]` | Active panel: Refresh contents |
| 2023 | `cm_ShowOnlySelected` |  |  | Hide files which aren't selected |
| 2011 | `cm_SwitchHidSys` | Y | `[<feature_switch2>]` | Turn hidden/system files on and off |
| 3013 | `cm_SwitchHid` | Y | `[<feature_switch2>]` | Turn hidden files on and off |
| 3014 | `cm_SwitchSys` | Y | `[<feature_switch2>]` | Turn system files on and off |
| 2013 | `cm_Switch83Names` | Y | `[<feature_switch2>]` | Turn 8.3 names lowercase on/off |
| 2012 | `cm_SwitchDirSort` | Y | `[<feature_switch2>]` | Turn on/off sorting of folders by name |
| 2026 | `cm_DirBranch` | Y | `[<feature_switch1>]` | Show all files in current folder and all subfolders |
| 2046 | `cm_DirBranchSel` | Y | `[<feature_switch1>]` | Show selected files and all files in selected folders |
| 909 | `cm_50Percent` | Y | `[[-]<percentage>]` | Active panel: Resize panel to 50% of the available width (or increase/decrease panel width with specified percentage) |
| 910 | `cm_100Percent` | Y | `[[-]<percentage>]` | Active panel: Resize panel to 100% (or specified percentage) of the available width; negative percentage resizes the left panel |
| 2916 | `cm_VisDirTabs` | Y | `[<feature_switch2>]` | Show/hide folder tabs |
| 2923 | `cm_VisXPthemeBackground` | Y | `[<feature_switch2>]` | Show/hide XP theme background |
| 2917 | `cm_SwitchOverlayIcons` | Y | `[<feature_switch2>]` | Switch icon overlays on/off |
| 2919 | `cm_VisHistHotButtons` | Y | `[<feature_switch2>]` | Show/hide Directory Hotlist and Folder History buttons |
| 2921 | `cm_SwitchWatchDirs` | Y | `[<feature_switch1>]` | Enable/disable auto-refresh file list (setting is not saved) |
| 2922 | `cm_SwitchIgnoreList` | Y | `[<feature_switch2>]` | Enable/disable ignore list file to not show filenames |
| 2925 | `cm_SwitchX64Redirection` | Y | `[<feature_switch2>]` | 32-bit TC on 64-bit Windows: Redirection of system32 folder off/on |
| 3200 | `cm_SeparateTreeOff` |  |  | Disable separate tree panel |
| 3201 | `cm_SeparateTree1` |  |  | One separate tree panel |
| 3202 | `cm_SeparateTree2` |  |  | Two separate tree panels |
| 3203 | `cm_SwitchSeparateTree` |  |  | Switch between 0, 1, or 2 separate tree panels (Ctrl+Shift+F8) |
| 3204 | `cm_ToggleSeparateTree1` |  |  | One separate tree panel on/off |
| 3205 | `cm_ToggleSeparateTree2` |  |  | Two separate tree panels on/off |
| 2948 | `cm_ChangeArchiveEncoding` |  |  | Show popup menu to change the encoding of filenames in an archive |
| 2950 | `cm_SwitchDarkmode` |  |  | Turn dark mode on and off |
| 2951 | `cm_EnableDarkmode` |  |  | Turn dark mode on |
| 2952 | `cm_DisableDarkmode` |  |  | Turn dark mode off |
| 2957 | `cm_SwitchColorsByFileType` | Y | `[<feature_switch2>]` | Enable/disable color filters |
| 2959 | `cm_SwitchFileTipWindows` | Y | `[<feature_switch2>]` | Enable/disable file tooltips |
| 2953 | `cm_ZoomIn` | Y | `[<percentage>]` | Enlarge thumbnails or set the size to specified percentage (10-200) |
| 2954 | `cm_ZoomOut` | Y | `[<percentage>]` | Make thumbnails smaller or set the size to specified percentage (10-200) |

## Start menu

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 701-899 | `cm_UserMenu[1-10]` |  |  | Execute Start menu item 1-199 |

## Folder tabs

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 3001 | `cm_OpenNewTab` |  |  | Create new folder tab (Ctrl+T) |
| 3002 | `cm_OpenNewTabBg` |  |  | Create new folder tab (stay in current folder tab) (Ctrl+Shift+T) |
| 3027 | `cm_OpenNewTabOther` |  |  | Create new folder tab in inactive panel (duplicate of current tab in active panel) |
| 3028 | `cm_OpenNewTabBgOther` |  |  | Create new folder tab in inactive panel (duplicate of current tab in active panel) (stay in current folder tab) |
| 3003 | `cm_OpenDirInNewTab` |  |  | Create new folder tab for folder under cursor (Ctrl+Up) |
| 3004 | `cm_OpenDirInNewTabOther` |  |  | Create new folder tab in inactive panel for folder under cursor (Ctrl+Shift+Up) |
| 3005 | `cm_SwitchToNextTab` | Y | `[0-2]` | Switch to next Tab; parameters: 0 or no parameter (if Ctrl is not pressed, always switch to next tab; if Ctrl is pressed, behave as Ctrl+Tab: switch to next tab or last visited tab depending on configuration), 1 (always switch to last visited tab), 2 (always switch to next tab) |
| 3006 | `cm_SwitchToPreviousTab` |  |  | Switch to previous Tab (Ctrl+Shift+Tab) |
| 3015 | `cm_MoveTabLeft` |  |  | Move current tab to the left |
| 3016 | `cm_MoveTabRight` |  |  | Move current tab to the right |
| 3007 | `cm_CloseCurrentTab` | Y | `[1,2]` | Close tab; parameters: 1 (disable confirmation when closing a locked tab), 2 (switch to tab left of the closed tab) |
| 3008 | `cm_CloseAllTabs` | Y | `[1-3]` | Close all tabs; parameter disables various confirmations |
| 3017 | `cm_CloseDuplicateTabs` |  |  | Close duplicate tabs |
| 3009 | `cm_DirTabsShowMenu` |  |  | Show tab menu |
| 3024 | `cm_RenameTab` |  |  | Rename current tab |
| 3010 | `cm_ToggleLockCurrentTab` |  |  | Lock/unlock current folder tab |
| 3012 | `cm_ToggleLockDcaCurrentTab` |  |  | Lock/unlock current folder tab (when locked, folder change allowed) |
| 3029 | `cm_SetTabOptionNormal` |  |  | Unlock current folder tab |
| 3030 | `cm_SetTabOptionPathLocked` |  |  | Lock current folder tab |
| 3031 | `cm_SetTabOptionPathResets` |  |  | Lock current folder tab (folder change allowed) |
| 3032 | `cm_SetAllTabsOptionNormal` |  |  | Unlock all folder tabs |
| 3033 | `cm_SetAllTabsOptionPathLocked` |  |  | Lock all folder tabs |
| 3034 | `cm_SetAllTabsOptionPathResets` |  |  | Lock all folder tabs (folder change allowed) |
| 535 | `cm_ExchangeWithTabs` |  |  | Swap left and right panel (all folder tabs) (Ctrl+Shift+U) |
| 3011 | `cm_GoToLockedDir` |  |  | Go to the base folder of the locked folder tab |
| 5515 | `cm_SrcTabsList` | Y | `[0-3]` | Show a list of all folder tabs (Ctrl+Shift+A); parameters: 0 or none (show tab titles), add 1 (show paths), add 2 (open quick search) |
| 5516 | `cm_TrgTabsList` | Y | `[0-3]` | Inactive panel: Show a list of all folder tabs; parameters: 0 or none (show tab titles), add 1 (show paths), add 2 (open quick search) |
| 5517 | `cm_LeftTabsList` | Y | `[0-3]` | Left panel: Show a list of all folder tabs; parameters: 0 or none (show tab titles), add 1 (show paths), add 2 (open quick search) |
| 5518 | `cm_RightTabsList` | Y | `[0-3]` | Right panel: Show a list of all folder tabs; parameters: 0 or none (show tab titles), add 1 (show paths), add 2 (open quick search) |
| 5001-5099 | `cm_SrcActivateTab[1-10]` | Y | `[[-]<number>]` | Active panel: Activate folder tab 1-99 (or tab number specified by parameter, negative means counting from the end) |
| 5101-5199 | `cm_TrgActivateTab[1-10]` | Y | `[[-]<number>]` | Inactive panel: Activate folder tab 1-99 (or tab number specified by parameter, negative means counting from the end) |
| 5201-5299 | `cm_LeftActivateTab[1-10]` | Y | `[[-]<number>]` | Left panel: Activate folder tab 1-99 (or tab number specified by parameter, negative means counting from the end) |
| 5301-5399 | `cm_RightActivateTab[1-10]` | Y | `[[-]<number>]` | Right panel: Activate folder tab 1-99 (or tab number specified by parameter, negative means counting from the end) |

## Sort

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 6001-6099 | `cm_SrcSortByCol[1-10,99]` |  |  | Active panel: Sort by column 1-99 |
| 6101-6199 | `cm_TrgSortByCol[1-10,99]` |  |  | Inactive panel: Sort by column 1-99 |
| 6201-6299 | `cm_LeftSortByCol<1-10,99>` |  |  | Left panel: Sort by column 1-99 |
| 6301-6399 | `cm_RightSortByCol[1-10,99]` |  |  | Right panel: Sort by column 1-99 |

## Custom columns

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 271-299 | `cm_SrcCustomView[1-9]` |  |  | Active panel: Activate custom columns view 1-29 |
| 7501-7599 | `` |  |  | Active panel: Activate custom columns view 1-99 |
| 421-449 | `cm_TrgCustomView[1-9]` |  |  | Inactive panel: Activate custom columns view 1-29 |
| 71-99 | `cm_LeftCustomView[1-9]` |  |  | Left panel: Activate custom columns view 1-29 |
| 6501-6599 | `` |  |  | Left panel: Activate custom columns view 1-99 |
| 171-199 | `cm_RightCustomView[1-9]` |  |  | Right panel: Activate custom columns view 1-29 |
| 7001-7099 | `` |  |  | Right panel: Activate custom columns view 1-99 |
| 5501 | `cm_SrcNextCustomView` |  |  | Active panel: Next custom columns view |
| 5502 | `cm_SrcPrevCustomView` |  |  | Active panel: Previous custom columns view |
| 5503 | `cm_TrgNextCustomView` |  |  | Inactive panel: Next custom columns view |
| 5504 | `cm_TrgPrevCustomView` |  |  | Inactive panel: Previous custom columns view |
| 5505 | `cm_LeftNextCustomView` |  |  | Left panel: Next custom columns view |
| 5506 | `cm_LeftPrevCustomView` |  |  | Left panel: Previous custom columns view |
| 5507 | `cm_RightNextCustomView` |  |  | Right panel: Next custom columns view |
| 5508 | `cm_RightPrevCustomView` |  |  | Right panel: Previous custom columns view |
| 5512 | `cm_LoadAllOnDemandFields` |  |  | Load on demand fields for all files |
| 5513 | `cm_LoadSelOnDemandFields` |  |  | Load on demand fields for selected files |
| 5514 | `cm_ContentStopLoadFields` |  |  | Stop loading on demand fields or delayed fields in custom columns view or thumbnails view |
| 5510 | `cm_LeftSwitchToThisCustomView` | Y | `[0-99]` | Left panel: Activate custom columns view 0-99 (for scripting, lparam=view no.) |
| 5511 | `cm_RightSwitchToThisCustomView` | Y | `[0-99]` | Right panel: Activate custom columns view 0-99 (for scripting, lparam=view no.) |

## Custom view

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| 2947 | `cm_ToggleAutoViewModeSwitch` | Y | `[<feature_switch2>]` | Turn automatic view mode switching on/off |
| 8500 | `cm_SrcViewMode0` |  |  | Active panel: Activate default view mode |
| 8501-8749 | `cm_SrcViewMode[1-9]` |  |  | Active panel: Activate custom view 1-249 |
| 8750 | `cm_TrgViewMode0` |  |  | Inactive panel: Activate default view mode |
| 8751-8999 | `cm_TrgViewMode[1-9]` |  |  | Inactive panel: Activate custom view 1-249 |
| 8000 | `cm_LeftViewMode0` |  |  | Left panel: Activate default view mode |
| 8001-8249 | `cm_LeftViewMode[1-9]` |  |  | Left panel: Activate custom view 1-249 |
| 8250 | `cm_RightViewMode0` |  |  | Right panel: Activate default view mode |
| 8251-8499 | `cm_RightViewMode[1-9]` |  |  | Right panel: Activate custom view 1-249 |

## Has parameters

| Number | Command | P? | Parameters | Description |
|--------|---------|----|------------|-------------|
| -2 | `cd` | Y | `<folder> ; [<folder>\]<file> ; [<folder>\]<filter> ; shell:<virtual_folder> ; ::{<folder_GUID>} ; <network_share> [/user:[<username>]] ; <full path>\:` | Navigate to a folder or file or set a filter to only show certain file types; the syntax of <filter> is largely the the same as the parameter of the SelectFiles command; <file> and <filter> cannot be used when the cd command is used in a combined statement; "/user:" must be in lowercase; <full path>\: can be used to navigate to a folder or archive and put the cursor on it instead of opening it |
| -3 | `OpenTabs[L,R]` | Y | `[<filename>]` | Replace the folder tabs with those from a .tab file; command modifiers: <none> (active panel), L (left panel), R (right panel) |
| -4 | `AppendTabs[L,R]` | Y | `[<filename>]` | Add folder tabs from a .tab file; command modifiers: <none> (active panel), L (left panel), R (right panel) |
| -5 | `FtpOpen` | Y | `<stored_ftp_connection> [ \|[*][<path>] ]` | Open a stored ftp connection; use "\|" to specify a different start path; use "*" to always open the ftp session in the active panel (regardless of the default panel for ftp sessions) |
| -6 | `SyncOpen` | Y | `[=][<stored_sync>]` | Open Synchronize Directories with a stored synchronize operation; "=" starts comparing immediately (uses last used options if no stored operation is specified) |
| -7 | `LoadSearch` | Y | `=[=<stored_search>]` | Open Search with a stored search; "=" starts searching immediately; "==" starts searching immediately and feeds the results to TC's file panel |
| -8 | `OpenBar` | Y | `<filename> ; *` | Load button bar from file; parameter "*" opens the default bar |
| -9 | `MultiRename` | Y | `[=[=]]<stored_multirename> ; [==]<UNDO>` | Open the Multi-Rename Tool with a stored rename operation; "=" starts renaming immediately; "==" starts renaming immediately and closes the rename tool afterwards; "<UNDO>" offers to undo last operation; "==<UNDO>" starts undoing immediately |
| -10 | `OpenCustomView[L,R,S,T,B]` | Y | `<custom_columns_name>` | Switch to custom columns view; command modifiers: L (left panel), R (right panel), S (active panel), T (inactive panel), B (both panels) |
| -11 | `SelectFiles[L,R,T][D,B][S][U]` | Y | `<filename_masks> [ \| <filename_masks> ] ; ><stored_search>` | (un)Select files; command modifiers: L (left panel), R (right panel), T (inactive panel), D (folders only), B (files and folders), S (Shift switches between files only and files+folders), U (unselect instead of select) |
| -12 | `cm_Wait` | Y | `<milliseconds>` | Wait x milliseconds |
| -13 | `SaveTabs` | Y | `[<filename>]` | Active panel: Save folder tabs to .tab file |
| -14 | `SaveTabsL` | Y | `[<filename>]` | Left panel: Save folder tabs to .tab file |
| -15 | `SaveTabsR` | Y | `[<filename>]` | Right panel: Save folder tabs to .tab file |
| -16 | `SaveTabs2` | Y | `[<filename>]` | Save folder tabs of both panels to .tab file, tabs of active panel first |
| -17 | `SaveTabs2L` | Y | `[<filename>]` | Save folder tabs of both panels to .tab file, tabs of left panel first |
| -18 | `SaveTabs2R` | Y | `[<filename>]` | Save folder tabs of both panels to .tab file, tabs of right panel first |
| -19 | `OpenLanguageFile` | Y | `[<filename>]` | Switch language by specifying a WCMD_*.LNG file, or change main menu only by specifying a WCMD_*.MNU file; specify nothing (or .MNU for menu only) to switch to the internal English language |
| -20 | `OpenBar1` | Y | `<filename> ; *` | Load main button bar from file; parameter "*" opens the default bar |
| -21 | `OpenBar2` | Y | `<filename> ; *` | Load vertical button bar from file; parameter "*" opens the default bar |
| -22 | `SaveSelection[A,W]` | Y | `<filename>` | Save selection to file; command modifiers: A (ANSI), W (UTF-16), <none> (UTF-16 for NT based systems) |
| -23 | `SaveDetails[H][A,W]` | Y | `<filename>` | Save selection with all details to file; command modifiers: H (include headers), A (ANSI), W (UTF-16) |
| -24 | `LoadSelection` | Y | `<filename>` | Load selection from file |
| -25 | `LoadList[0]` | Y | `<filename>` | Load complete list (like search result) from file; modifier: 0 (suppress errors for files not found) |
| -26 | `ZipFromList` | Y | `[-m] [-o,-os,-on] [-c[0-3]] [-[0-9]] <archive> <list_file>` | Pack files from list; <archive> needs to be quoted if it is specified in the Parameters field and contains spaces, <list_file> needs to be unquoted and specified in Parameters field |
| -27 | `OpenAttributes` | Y | `[=] [+f,-f] [+a,-a] [+r,-r] [+h,-h] [+s,-s] [+L[1,2]] [+c] [+d[<date>]] [+t[<time>]] [<stored_plugin_attributes>]` | Open the Change Attributes dialog; "=" starts changing the attributes immediately and closes the dialog |
| -28 | `OpenBarMenu` | Y | `<filename> ; *` | Open button bar file as dropdown menu; parameter "*" opens the default bar |
