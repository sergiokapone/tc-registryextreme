RegistryExtreme 1.0 - the Windows registry in Total Commander (file system plugin, 32 and 64 bit)
=====================================================================================================

RegistryExtreme shows the Windows registry as a virtual folder in Network Neighborhood
("RegistryExtreme"): keys are folders, values are files. You can edit values in a small window
(strings, multi-strings, DWORD / QWORD with Hex / Dec, binary), create, delete, rename, copy and
move keys and values, search the whole registry, take snapshots, compare them with the registry
now and roll back the changes you choose, and clean the leftovers of programs that are gone.
Everything that is deleted, rolled back or cleaned is saved as a .reg file first.
Windows and messages follow the language (English, Ukrainian, Russian) and the dark theme of
Total Commander. Only system DLLs; no installer, no driver, no network.
Requires Windows 7 or later (snapshots: Windows 8 or later). Developed on Windows 10 and
Total Commander 11.58 (64-bit).

INSTALLATION
  Open RegistryExtreme-1.0.zip in Total Commander and confirm. Then: Network Neighborhood
  (\\\ in the command line) -> "RegistryExtreme", or type  cd \\\RegistryExtreme\
  The plugin keeps a few files next to itself, so its folder must be writable.
  Changing HKEY_LOCAL_MACHINE needs Total Commander to run as administrator.

WHAT YOU SEE
  Root: HKEY_CLASSES_ROOT, HKEY_CURRENT_USER, HKEY_LOCAL_MACHINE, HKEY_USERS, HKEY_CURRENT_CONFIG,
  and the rows  -Cleanup- ,  "* Bookmarks" ,  "<> Snapshots" .
  In a key: keys are folders, values are files with an icon per type and the columns
  Type, Size, Date (time of the key's last write), Value. Rows in every key:
    -Add Value-          a new value here
    -Open in regedit-    opens regedit at this key (ShowRegeditEntry=0 hides it)
    -Search-             the search window, starting at this key

KEYS
  Enter / double click   edit the value (or enter the key)
  F3 / F5 on a value     a .reg fragment
  F5                     copy values and keys (also inside the plugin)
  F6                     rename / move
  F7                     new key
  F8                     delete (a .reg copy goes to the Deleted folder first)
  Alt+Enter              open the current key in regedit
  F5 of a .reg file into the plugin imports it (after a question)

COMMANDS (type in the command line while the plugin panel is active)
  goto <path>   go to a key; regedit paths are accepted (Computer\HKLM\..., HKCU\..., quotes)
  find [text]   search window         snap    new snapshot (of the current key)
  clean         cleanup window        bm [name]   bookmark the current key
  new           new value             export  save the current key as a .reg file
  regedit       open regedit here     copypath   copy the path of the current key

SEARCH
  Keys, value names, data; match case, whole string, wildcards (*, ?), binary search, data types,
  size, time of the key's last write; the whole registry or one key. Double click goes to the key,
  Ctrl + double click edits the value.

SNAPSHOTS
  Folder "<> Snapshots": " -New snapshot- " saves the areas you choose (HKCU, HKLM\SOFTWARE,
  HKLM\SYSTEM, HKU or the current key; noisy keys such as MRU lists are skipped). Enter on a
  snapshot compares it with the registry now (or another snapshot): Added / Removed / Changed rows,
  filter, "Save selected to .reg", and "Roll back selected" (an undo .reg is written first,
  Snapshots\Undo).

CLEANUP
  Lists only references to files that are definitely gone from fixed drives: leftover Uninstall
  entries, App Paths, Run / RunOnce, MUICache, SharedDLLs. Nothing is selected for you; the chosen
  entries are saved to Snapshots\Cleaner\*.reg before they are deleted.

SETTINGS (optional, RegistryExtreme.ini next to the plugin, see RegistryExtreme.ini.example)
  Language=auto|uk|ru|en   Theme=auto|light|dark   View=0|32|64   BackupDeleted=1|0
  ShowRegeditEntry=1|0     SnapshotIgnore=<key>;<key>
  SnapshotDir=<folder>     where snapshots, Undo and Cleaner backups are kept (default: %USERPROFILE%\Snaps)

LIMITS
  HKLM changes need administrator rights. Names longer than 259 characters are cut. Snapshots do not
  store key permissions or timestamps; values larger than 2 MB are recorded by size only. No remote
  registry and no permissions editor (use regedit through the "Open in regedit" row).

Freeware, see LICENSE.txt. Source code is not published.
Home page, screenshots, changelog: https://github.com/sergiokapone/tc-registryextreme
