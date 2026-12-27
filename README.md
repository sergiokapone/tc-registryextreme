# RegistryExtreme — the Windows registry in Total Commander

> **Warning: use at your own risk.** Editing, deleting, importing or cleaning the registry can stop Windows or a program from working, and the plugin cannot foresee every case. **Make a snapshot of the registry (or a Windows restore point) before you change anything.** The plugin keeps backups (`Deleted\`, `Snapshots\Auto\`, the History with Undo), but they are a net, not a guarantee. Never import all the files of `Deleted\` or `Snapshots\Auto\` at once: they hold the OLD state of what was changed. The software is provided "as is", without warranty of any kind.

**RegistryExtreme** is a file system plugin (WFX) for [Total Commander](https://www.ghisler.com/) that shows the Windows registry as a virtual folder: **keys are folders, values are files**. You browse it with the same keys as any other panel, edit values in a small window that follows Total Commander's language and **dark theme**, search the whole registry, and — beyond what a registry browser usually does — take **snapshots**, **compare** them with the registry now and **roll back** the changes you choose, and **clean** the leftovers of programs that are gone, always with a backup first.

- **Browse and edit.** Hives, keys and values with their own icons per value type, columns *Type, Size, Date, Value*, 32-bit and 64-bit views. Enter on a value opens an edit window for strings, multi-strings, DWORD / QWORD (Hex / Dec) and binary data. New values, new keys, rename, copy, move and delete work with the usual Total Commander keys.
- **Nothing is lost.** Everything you delete is first saved as a `.reg` file; a rollback writes an undo `.reg`; a cleanup writes a backup `.reg`.
- **Search** in a window of its own: key names, value names and data, match case, whole string, wildcards, binary search, data types, size, time of the last write, the whole registry or one key; double click goes to the key.
- **Snapshots, compare, roll back.** A compressed snapshot of the areas you pick (noisy keys skipped), a list of what was added, removed or changed, and a rollback of just the rows you select.
- **Cleanup** that only lists references to files that are **definitely gone** (leftover uninstall entries, App Paths, autorun entries, MUICache, SharedDLLs); you choose what to delete.
- **Bookmarks**, **`.reg` import** (F5 of a `.reg` file into the plugin), **export of a key** to one `.reg` file, a row **Open in regedit** in every key.
- **Repair and tuning tools (1.1).** Load the registry hives of another Windows (offline repair), **Autoruns** with signature check, a **permissions** dialog, a catalogue of reversible **tweaks**, **compare two keys / `.reg` files** with a live **watch**, and the **registry of another computer**. See [Repair and tuning tools](#repair-and-tuning-tools).
- Windows and messages in **English, Ukrainian and Russian** (external `lang\*.lng` files — easy to add your own language; follows Total Commander), light and dark theme, per-monitor DPI scaling, 32-bit and 64-bit, only system DLLs, no installer, no driver, no network (except the remote registry you ask for).

Freeware. Version **1.8.1**. [Download](https://github.com/sergiokapone/tc-registryextreme/releases/latest)

[![Support the author](https://img.shields.io/badge/Support-monobank%20jar-ffcc00?logo=buymeacoffee&logoColor=black)](https://send.monobank.ua/jar/7EiyaxfeWZ) — RegistryExtreme is free; if it is useful to you, a small donation helps to keep it going.

![Compare a snapshot with the registry now and roll back the chosen changes](screenshots/8-compare.png)

---

## Contents

- [Installation](#installation)
- [What you see](#what-you-see)
- [Editing values](#editing-values)
- [Search](#search)
- [Snapshots: compare and roll back](#snapshots-compare-and-roll-back)
- [Cleanup](#cleanup)
- [Bookmarks, import and export](#bookmarks-import-and-export)
- [Repair and tuning tools](#repair-and-tuning-tools)
- [Commands and keys](#commands-and-keys)
- [Settings](#settings)
- [Safety and privacy](#safety-and-privacy)
- [Limits](#limits)
- [Changelog](#changelog)
- [License](#license)
- [Support](#support)

---

## Installation

1. Download `RegistryExtreme-1.8.1.zip` from the [releases page](https://github.com/sergiokapone/tc-registryextreme/releases/latest).
2. Open the zip in Total Commander (Enter on it) and confirm the installation. Total Commander copies the plugin to its `plugins\wfx\RegistryExtreme` folder and registers it.
3. Open **Network Neighborhood** (the "Network" button of the drive bar, or type `\\\` in the command line) and enter **RegistryExtreme**. Or type `cd \\\RegistryExtreme\` in the command line, or put that command on a button.

Manual installation: copy `RegistryExtreme.wfx` and `RegistryExtreme.wfx64` into one folder and add it under *Configuration › Options › Plugins › File system plugins (.WFX) › Add*.

The plugin keeps a few files **next to itself** (bookmarks, snapshots, backups of deleted keys, settings), so its folder must be writable; in a portable Total Commander that is the normal case.

**Requirements:** Total Commander (developed with 11.58, 64-bit; the 32-bit build is included), Windows 7 or later (developed on Windows 10). Snapshots use the Windows Compression API (`cabinet.dll`, Windows 8 and later). Changing keys under `HKEY_LOCAL_MACHINE` needs Total Commander to run as administrator, like regedit.

## What you see

The root shows the five hives. Inside a key, keys are folders and values are files named like the value; the unnamed value is called **(Default)** in the language of Total Commander. Every file has an icon for its type:

![The icons of RegistryExtreme](screenshots/11-icons.png)

| Column | Contents |
|---|---|
| **Type** | the value type: `REG_SZ`, `REG_DWORD`, … |
| **Size** | the size of the value data in bytes |
| **Date** | the time the key was last written (registry values have no time of their own, so a value shows the time of its key) |
| **Value** | the data as text: strings as they are, numbers as `0x0000000c (12)`, multi-strings joined with `|`, binary data as hex bytes |

For your own column sets the content fields are `type`, `value` and `path` (`[=<fs>.type]`, …). The default column view is set by the plugin; choose *Custom columns* in the panel to use it.

**Service rows** in every key (they sort after the keys and values; the regedit row can be hidden, see [Settings](#settings)):

| Row | Enter does |
|---|---|
| ` -Add Value- ` | a new value in this key |
| ` -Open in regedit- ` | opens regedit at this key |
| ` -Permissions- ` | the Windows permissions / owner dialog for this key |
| ` -Search- ` | the search window, starting at this key |

In the root there are also `Cleanup`, `Autoruns`, `Tweaks`, `Compare keys`, `Load hive`, `Connect remote`, `Settings`, the folders `Bookmarks` and `Snapshots`, and one more pair of hives for every computer you connect to.

Characters that cannot stand in a file name (`\ / : * ? " < > |`) are shown as look-alike Unicode characters in key and value names and are converted back when you open or copy the item. A name that itself holds such a look-alike shows it with `‵` before it. Names longer than 259 characters are cut (a limit of the plugin interface).

**32-bit and 64-bit views.** The 64-bit plugin sees the native registry; `View=32` in the ini shows the 32-bit view (`Wow6432Node`) and `View=64` forces the 64-bit one.

## Editing values

Enter (or a double click) on a value opens the edit window; it has the type in its title, the name (read-only), the value, **Open in regedit**, **OK** and **Cancel**.

![A string value](screenshots/1-edit-string.png)

| Type | How it is edited |
|---|---|
| `REG_SZ`, `REG_EXPAND_SZ` | one line |
| `REG_MULTI_SZ` | one string per line; empty lines are kept as empty strings |
| `REG_DWORD`, `REG_QWORD` | a number; the **Hex / Dec** button switches the notation and converts what you typed; `0x` is accepted in any notation; a number too large for a DWORD is refused |
| `REG_BINARY` and the others | hex bytes, 16 per line (`0a ff 10 …`); anything else is refused and the value is not changed |

![A DWORD value with the Hex / Dec switch](screenshots/2-edit-dword.png)

![A multi-string value](screenshots/3-edit-multi.png)

![A binary value](screenshots/4-edit-binary.png)

If writing is not allowed (for example under `HKEY_LOCAL_MACHINE` without administrator rights), the window says why and offers **Open in regedit**. After a change the panel refreshes itself.

**New value:** Enter on ` -Add Value- ` (or the command `new`). First the name and the type, then the same edit window for the data; if you cancel there, nothing is created.

![The new value window](screenshots/5-new-value.png)

**The usual keys:**

| Key | Does |
|---|---|
| F3 | shows a value as a `.reg` fragment |
| F5 | copies values and whole keys (also to another key of the plugin); copying a value out of the plugin writes a `.reg` fragment |
| F6 | renames or moves values and keys |
| F7 | creates a key |
| F8 | deletes values and keys; a `.reg` copy goes to the `Deleted` folder first |
| Alt+Enter | opens the current key in regedit |

A hive itself is never deleted.

## Search

Enter on ` -Search- ` (or the command `find` / `find text`) opens the search window. It runs on its own thread, so Total Commander stays usable, and it can search while you work.

![The search window](screenshots/6-search.png)

- **What:** keys, value names, data (strings, multi-strings, numbers as decimal and hex, binary data as hex bytes).
- **How:** match case, whole string, wildcards `*` and `?`, **binary search** (enter hex bytes, matches inside any value).
- **Where:** the whole registry (`HKEY_CLASSES_ROOT` is skipped there because it is a merge of two other branches) or one key, with or without subkeys. The key field accepts a path pasted from regedit.
- **Filters:** data types (REG_SZ, REG_DWORD, …), size (`=`, `<`, `>`, `<=`, `>=`, `≠`), time of the last write of the key (from / to, `YYYY-MM-DD HH:MM`).
- **Results:** Key, Name, Type, Value. **Double click** or Enter goes to the key in Total Commander, **Ctrl + double click** edits the value, the context menu has *Go to the key, Edit, Open in regedit, Copy path, Copy value, Remove from the list*.
- Up to 20 000 results; **Stop** ends a long search at once.

## Snapshots: compare and roll back

The folder **Snapshots** in the root holds your snapshots as files; ` -New snapshot- ` creates one (or use `snap` in the command line, which offers the key you are in).

![A new snapshot](screenshots/7-new-snapshot.png)

A snapshot stores **keys, values, their types and data** for the areas you choose: `HKEY_CURRENT_USER`, `HKEY_LOCAL_MACHINE\SOFTWARE`, `HKEY_LOCAL_MACHINE\SYSTEM`, `HKEY_USERS` or the current key. Keys that change all the time on their own (recent documents, UserAssist, MRU lists, shell bags, caches, device enumeration, …) are **skipped** by default; add your own in the ini (`SnapshotIgnore`). The whole `HKEY_CURRENT_USER` is about 35 000 entries, read in a fraction of a second and stored in about a megabyte (compressed `.resnap` files).

Enter on a snapshot opens the **compare window**: the snapshot against the registry now, or against another snapshot (the *Compare with* list).

![Compare and roll back](screenshots/8-compare.png)

- Rows are **Added** (green), **Removed** (red) and **Changed** (amber), with *Before* and *After*; a filter box and the three check boxes narrow the list.
- Double click goes to the key in Total Commander. **Save selected to .reg** writes the new state of the chosen rows, which is handy to see (or repeat) what an installer did.
- **Roll back selected** (available when you compare with the registry now) makes the registry equal to the snapshot for the rows you selected: what was removed is created again, changed values get their old data back, what appeared is deleted. It asks first:

  ![The question before a rollback](screenshots/9-rollback-confirm.png)

  and before touching anything it writes an **undo file** (`Snapshots\Undo\undo-<time>.reg`); double-click it to put the registry back as it was a moment ago.
- A typical use: snapshot, install a program, compare, look at what it did, roll back what you do not want.

The light theme looks like this:

![The compare window in the light theme](screenshots/8-compare-light.png)

`.resnap` files can be copied in and out of the folder with F5 (for example to keep a snapshot of a clean system).

## Cleanup

Enter on `Cleanup` in the root (or the command `clean`) opens the cleanup window. It is deliberately **conservative**: it lists only references to files that are **definitely gone**, and it never "optimizes" or "repairs" anything else.

![The cleanup window](screenshots/10-cleanup.png)

| Category | What is listed |
|---|---|
| **Programs (Uninstall)** | uninstall entries whose uninstaller, icon and install folder are all missing (Windows Installer entries are left alone) |
| **App Paths** | registered program paths that point to a missing file |
| **Startup (Run)** | `Run`, `RunOnce` entries (current user, all users, 32-bit) of missing programs |
| **MUICache** | cached names of programs that no longer exist |
| **SharedDLLs** | counters of DLLs that no longer exist |

A reference counts as dead only if it is an **absolute path on a fixed drive that is present** and the file is really not there. Network and removable drives that are not connected, relative commands such as `notepad.exe`, and files that you simply have no access to are never listed.

Nothing is selected for you. Select the rows (Ctrl+A or **Select all**), press **Delete selected**, confirm; the chosen entries are first written to `Snapshots\Cleaner\clean-<time>.reg` — double-click that file to restore them. A double click on a row goes to the key.

## Bookmarks, import and export

- **Bookmarks.** The folder `Bookmarks` in the root. `bm` (or `bm name`) in the command line bookmarks the key you are in; F7 in the folder and a registry path (as copied from regedit) adds that path; Enter goes to the key; F8 deletes, F6 renames. They are stored in `Bookmarks.ini` next to the plugin (Unicode).
- **Import.** F5 of a `.reg` file into the plugin asks for a confirmation and imports it with `reg.exe` (the 32-bit or 64-bit view as set by `View=`). Keys under `HKEY_LOCAL_MACHINE` need administrator rights.
- **Export.** The command `export` saves the key you are in, with all subkeys, as one `.reg` file (a Save dialog opens). F3 / F5 on a single value gives a `.reg` fragment. **F5 or drag of a key** (a folder) into a disk panel gives, by default, one file `<key>.reg` with the whole key and its subkeys (inside a folder named like the key); with `CopyKey=single` the same file is written without that folder; with `CopyKey=folder` you get the tree of folders with one `.reg` fragment per value instead. The copied value files always get the `.reg` extension.
- **Jump from outside.** To open a key from a script or a button, start Total Commander with `TOTALCMD64.EXE /O /S /L="\\\RegistryExtreme\HKEY_CURRENT_USER\Software"`. The `goto` command in the command line takes a path as regedit shows it (`Computer\HKLM\…`, `HKCU\…`, with quotes or without).

## Repair and tuning tools

Added in 1.1; they are meant for repairing a system and for tuning one. Rows in the root of the plugin; every window follows the language and the theme of Total Commander.

### Offline hives (`Load hive`)

Repairing a Windows that does not start, or reading another disk, an old `Windows.old` or a mounted virtual disk: pick a hive file (`SYSTEM`, `SOFTWARE`, `SAM`, `SECURITY`, `DEFAULT`, `NTUSER.DAT`, `UsrClass.dat`) and the plugin loads it with `RegLoadKey` as `HKEY_LOCAL_MACHINE\RE_<drive>_<name>`. If the file sits in a `…\Windows\System32\config` folder you are asked whether to load **all** hives of that Windows together with the `NTUSER.DAT` of every user. Then browse, edit, search, compare and take snapshots as usual.

- Needs administrator rights (backup and restore privileges); the plugin says so if they are missing.
- Hives of the running Windows are in use and cannot be loaded.
- Unload with the ` -Unload hive- ` row at the root of a loaded hive, or `quote unload all`. Until unloaded, a hive stays loaded until Windows restarts.
- Command: `load [file or folder]`, `unload [all]`.

### Autoruns (`Autoruns`)

Everything that starts with Windows in one list: `Run`, `RunOnce`, `Policies\Explorer\Run` (current user, all users, 32-bit), `Winlogon` (Shell, Userinit …), `AppInit_DLLs`, **Image File Execution Options** debuggers, **services and drivers** that start automatically, **context-menu handlers**, **Active Setup**, the **Startup folders** and **logon / boot tasks** of the Task Scheduler.

Each entry shows the command, whether the file exists, whether it carries a valid **signature** (embedded or catalog) and the company from its version resource. Signed Microsoft entries are hidden by default, which leaves the interesting ones. A **filter box** narrows the list to the entries that contain the text; right click on the headers sizes the columns to their content. **Tabs** split the list by kind: All, Run + Startup (Run keys and Startup folders together, the short list Task Manager shows), Services, Drivers, Tasks, Context menu, Other (Winlogon, AppInit, IFEO, Active Setup) and Problems (a missing file or no signature); each tab shows its count. Missing files are red, unsigned ones amber, and the **Command / file** column shows the **icon of the program** the entry starts.

- **Go to key** (or a double click) opens the key in Total Commander (the Startup folder or the task in Explorer).
- **Disable / enable** a `Run` entry the way Task Manager does (the `StartupApproved` key), without deleting it.
- **Delete selected** for `Run`, `RunOnce`, `Policies\Run`, Active Setup, context-menu handlers and Startup-folder files, after a `.reg` backup (files are moved to the backup folder). Services, Winlogon, AppInit, IFEO and tasks cannot be deleted here, because that can break Windows.
- **Check on VirusTotal** hashes (SHA-256) the file of the selected entry (for a Startup-folder shortcut, the file it points to) and opens its VirusTotal page in the browser. The file itself is not uploaded and no key is needed; if VirusTotal has never seen that exact file, its page offers to upload it, and that is your choice.
- Command: `auto`.

### Permissions (` -Permissions- `)

The standard Windows dialog (the one regedit has): permissions, **Advanced**, **owner**, inheritance to subkeys. Applied with `SetNamedSecurityInfo`, so inheritance is propagated. A key owned by `TrustedInstaller` can be taken over when Total Commander runs as administrator. Command: `perm`.

### Tweaks (`Tweaks`)

![Tweaks](screenshots/12-tweaks.png)

A catalogue of well-known, reversible settings (Explorer, taskbar and Start, privacy, system): file extensions and hidden files, the classic context menu of Windows 11, taskbar search box, Task View button, ads in Start, Widgets and Copilot policies, telemetry, error reporting, Game DVR, OneDrive, long paths, NumLock, Sticky Keys prompt, dark mode for apps, the lock screen. The list shows whether each tweak is applied now (green); **Apply** and **Revert** work on the selected ones. Before every change the previous state of all touched values is saved to `Snapshots\Tweaks\*.reg` (double-click it to put things back). Some changes need an Explorer restart or a sign-out. Command: `tweaks`.

#### Your own tweaks

Every `.reg` file in the folder `Tweaks` next to the plugin (or in the folder set by `TweaksDir` in the ini or in the Settings window) is one more tweak, shown in the group **Custom tweaks (.reg)**; **Refresh** reads the folder again; the button **Folder of own tweaks** shows it in the other panel of Total Commander. The package comes with 23 ready ones taken from the script [win10_11_tweaks.bat](https://github.com/wincmd64/scripts/blob/main/win10_11_tweaks.bat) (ads and suggestions, protected system files, compact Explorer, taskbar clicks, clipboard history, startup without delay, ...): keep the ones you want, delete the rest.

![Own tweaks](screenshots/14-tweaks-own.png)

A tweak is a normal `.reg` file (only `REG_DWORD` and `REG_SZ` values are used); lines starting with `;` are comments for the plugin, regedit ignores them:

```
Windows Registry Editor Version 5.00

; Name: Show protected system files
; Name.ru: Показывать защищённые системные файлы
; Description: With "Hidden items" on, also show the protected files

[HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced]
; off: dword:00000000
"ShowSuperHidden"=dword:00000001
```

- `Name` and `Description` (also `.uk` / `.ru` / `.en` variants) give the texts; without a name the file name is used.
- The tweak is **on** when every value of the file equals the registry. **Apply** writes the values; **Revert** writes the value of the `; off:` line just above it (`dword:..`, `"text"` or `delete`; without the line the value is deleted).
- Up to 18 values in a file; `HKEY_LOCAL_MACHINE` needs administrator rights. The previous state is saved to `Snapshots\Tweaks\*.reg` before every change, as for the built-in tweaks.

### Compare keys and `.reg` files, watch (`Compare keys`)

![Compare keys](screenshots/13-compare-keys.png)

Two boxes, **A** and **B**: each is a key (regedit style: `HKCU\Software\X`, `Computer\HKEY_LOCAL_MACHINE\…`) or the path of a `.reg` file. The result is the same list as in the snapshot compare window (added, removed, changed, with the old and new data), filterable and exportable to `.reg`. Two keys are compared relative to each other, so `HKCU\Software\A` against `HKCU\Software\B` shows only what differs inside them. A `.reg` file is read by the plugin itself (strings, DWORD, binary, expand and multi-strings). Command: `compare [A | B]`.

**Watch** turns the window into a live monitor: it remembers the state of key A, follows the key and its subkeys with `RegNotifyChangeKeyValue`, and after every change shows what was added, removed or changed since the start. Good for finding out what a setting, a program or an installer really writes. Press **Stop watching** to end it.

### Remote registry (`Connect remote`)

Asks for a computer name or IP address and adds `HKEY_LOCAL_MACHINE@NAME` and `HKEY_USERS@NAME` to the root. Browsing, editing, export and the key search work there. It needs the **Remote Registry** service on that computer (it is off by default in current Windows), an administrator account there and RPC through the firewall. ` -Disconnect- ` at the root of such a hive closes the connection. The whole-registry search and the snapshots cover the local registry only. Command: `remote [computer]`, `disconnect`.

## Commands and keys

Type these in Total Commander's command line while the plugin panel is active (an unknown command shows this list):

| Command | Does |
|---|---|
| `goto <path>` | goes to a key; accepts regedit paths (`Computer\HKEY_LOCAL_MACHINE\…`, `HKLM\…`, quotes); a value path goes to its key |
| `find [text]` | the search window, from the current key |
| `snap` | a new snapshot (of the current key if you are in one) |
| `clean` | the cleanup window |
| `bm [name]` | bookmarks the current key |
| `new` | a new value in the current key |
| `export` | exports the current key to a `.reg` file |
| `regedit` | opens regedit at the current key |
| `copypath [ps \| reg]` | copies the registry path of the current key to the clipboard (regedit style; `ps` = `Registry::HKEY_…`, `reg` = `HKEY_…` for `reg.exe`) |
| `load [file or folder]`, `unload [all]` | loads / unloads an offline hive |
| `auto` | the Autoruns window |
| `tweaks` | the Tweaks window |
| `compare [A \| B]` | compares two keys or `.reg` files; with no arguments opens the window |
| `perm` | the permissions dialog of the current key |
| `remote [computer]`, `disconnect` | connects to / disconnects from another computer |

In the search, compare and cleanup windows: **Esc** closes, **Ctrl+A** selects all rows, **Enter** or a **double click** goes to the key, **Del** removes a row from the search list.

## Settings

The settings are optional and live in `RegistryExtreme.ini` next to the plugin (see `RegistryExtreme.ini.example`). The easy way is the root row **`Settings`**: it opens a window with all of them (and the version of the plugin), and writes only the keys you changed. The table below lists the keys for editing by hand.

| Key | Meaning |
|---|---|
| `Language` | `auto` (follow Total Commander, default); `en` is built in, or any language code matching `lang\<code>.lng` (`uk`, `ru`, or your own translation) |
| `Theme` | `auto` (follow Total Commander's *DarkMode*, default), `light`, `dark` |
| `View` | `0` native (default), `32` the 32-bit view, `64` the 64-bit view |
| `AutoBackup` | `1` (default): a restore point of the branch before the first change in it (`Snapshots\Auto\`); `0` off |
| `AutoKeep` / `AutoMaxMB` / `AutoMinutes` | how many restore points are kept (20) / the biggest branch that is kept, MB (64) / one point per branch per this many minutes (30) |
| `ProtectSystemKeys` | `1` (default): ask before deleting or moving a system branch; `0` off |
| `MassDeleteLimit` | `25` (default): more than this many deletes in a row (gaps under 10 s) ask once, default answer No, and No stops the rest; `0` off |
| `AutoFullSnapshot` / `FullKeep` / `FullSnapshotRoots` | `0` (default); `1` = a full snapshot of the registry (about 10 s, 25-30 MB) before a mass delete, a big `.reg` import (over 256 KB), cleanup and rollback, saved as `Auto full <time>.resnap` in the snapshot folder; the newest `FullKeep` (3) are kept; roots default to HKCU, HKLM\SOFTWARE, HKLM\SYSTEM, HKU |
| `ReadOnly` | `0` (default); `1`: the plugin refuses every change |
| `BackupDeleted` | `1` (default): save deleted keys and values as `.reg` in `Deleted\` first (values deleted one after another from one key share one file); `0` off |
| `DeletedDays` | `30` (default): files in `Deleted\` older than this are removed when the plugin first deletes something in a session; `0` keeps them all |
| `ShowRegeditEntry` | `1` (default): the ` -Open in regedit- ` row in every key; `0` hides it |
| `ShowBookmarkEntry` | `1` (default): the ` -Add to bookmarks- ` row in every key; `0` hides it |
| `HelpEntry` | `1` (default): the `Help.md` row in the root (the manual); `0` hides it |
| `TweaksDir` | folder of your own tweaks (`.reg` files shown in the Tweaks window); env variables allowed, a relative path is taken from the plugin folder; default `Tweaks` |
| `CopyKey` | `reg` (default): F5 / drag of a key writes one `.reg` file with the whole key, inside a folder named like the key; `single`: the same `.reg` file without that folder; `folder`: a folder tree with a `.reg` fragment per value |
| `History` | `1` (default): journal of every change made by the plugin, with Undo (root row `History`); `0` off |
| `HistoryKeep` / `HistoryDays` | how many changes are kept (100) / entries older than this many days are removed (60, `0` = never) |
| `SettingsEntry` | `1` (default): the root row `Settings`, which opens the settings window (every setting of this table, no ini editing needed); `0` hides it |
| `ServiceRowsLast` | `1` (default): the service rows (` -Add Value- `, ` -Search- `, `Autoruns` …) sort after the keys and values, by an invisible leading character in their name; `0` = plain names |
| `SnapshotIgnore` | extra keys that snapshots skip, full paths separated by `;` |
| `SnapshotDir` | folder for snapshots (and the `Undo` and `Cleaner` backups in it); env variables allowed, a relative path is relative to the plugin folder; default `%USERPROFILE%\Snaps` |

**Files the plugin creates next to itself:** `Bookmarks.ini`, `Snapshots\` (`*.resnap`, with `Undo\`, `Cleaner\` and `Auto\`), `Deleted\`.

## Safety and privacy

- **No copy, no silent delete.** When a complete copy cannot be saved, the plugin asks before deleting; an Undo whose copy is incomplete deletes nothing.
- **Backups first.** Delete (F8) → `Deleted\*.reg`; rollback → `Snapshots\Undo\*.reg`; cleanup → `Snapshots\Cleaner\*.reg`. They are ordinary `.reg` files: double-click to restore.
- **Nothing is changed without your action.** The plugin only reads until you edit, delete, roll back, clean or import; the cleanup never selects anything for you; a hive is never deleted.
- **No driver, no telemetry; network only if you connect to a remote registry.** It talks only to the Windows registry API and `reg.exe` (for `.reg` import) and starts regedit when you ask.
- **Snapshots contain your registry data** (program settings, paths, possibly user names and keys). Treat the `.resnap` files like a copy of the registry before you share them.
- **Automatic restore points** (`AutoBackup=1`, the default). Before the first change inside a branch (`HKCU\Software\Vendor`, `HKLM\SOFTWARE\Vendor`, a service, ...) the plugin saves that branch as a `.reg` in `Snapshots\Auto\` (once per branch per 30 minutes, the newest 20 files are kept, a branch bigger than 64 MB is skipped). Double-click the file to put the branch back. The History (Undo) is the precise tool, the restore points are the net under it. Settings: `AutoKeep`, `AutoMaxMB`, `AutoMinutes`.
- **Questions before the dangerous ones** (`ProtectSystemKeys=1`, the default): deleting or moving a direct child of a hive (`HKLM\SYSTEM`, `HKCU\Software`, ...) or a well-known system branch (`CurrentControlSet\Services`, `Winlogon`, `Windows\CurrentVersion`, ...) asks first, the default answer is No.
- **Mass-delete guard** (`MassDeleteLimit=25`, the default): Total Commander deletes a selected folder key by key, so a mistaken F8 (or a move) on a whole branch looks like thousands of single deletes. After 25 deletes in a row the plugin asks once (default No); No stops the rest. Set `0` to switch it off.
- **Full snapshot before the dangerous ones** (`AutoFullSnapshot=1`, off by default because it takes about 10 s): before a mass delete (after you answer Yes), a big `.reg` import, a cleanup or a rollback the plugin saves a snapshot of HKCU, HKLM\SOFTWARE, HKLM\SYSTEM and HKU as `Auto full <time>.resnap` in the snapshot folder (open it in the Snapshots window to compare or roll back). At most one per 10 minutes; the newest `FullKeep` (3) are kept.
- **Read-only mode** (`ReadOnly=1`): the plugin refuses every change (edit, new value, F5 / F6 / F7 / F8, import, rollback, cleanup, tweaks, autoruns). Browsing, search and export keep working. Handy when someone else uses your Total Commander.
- **Never import all the files of `Deleted\` or `Snapshots\Auto\` at once.** They hold the OLD state of things that were changed, so importing many of them puts old values back over newer ones. Take the one file you need.
- Editing the registry can make a system or a program stop working. The restore points above are made for you; for a big change still take a snapshot of the whole area.

## Limits

- Changing `HKEY_LOCAL_MACHINE` needs administrator rights (run Total Commander as administrator); the plugin reports what failed.
- Registry names longer than 259 characters are cut in the file list; such items cannot be reached.
- Snapshots store keys, values, types and data, **not** key permissions, key class or timestamps; a rollback restores values but not security descriptors. A value larger than 2 MB is recorded by its size only and cannot be restored from the snapshot.
- `HKEY_LOCAL_MACHINE\SYSTEM` changes all the time by itself; a snapshot of it is mostly useful right before and after a driver or service install.
- The remote registry needs the Remote Registry service and an administrator account on the other computer; snapshots, cleanup and the whole-registry search work on the local registry only. The remote part was tested only up to the connection error, not against a real second computer.
- The Autoruns list reads scheduled tasks from `System32\Tasks`; some of them are readable only with administrator rights.
- Total Commander's own search (Alt+F7) walks the registry like a disk and matches names only; use the plugin's search window, which also looks into the data.
- Developed on Windows 10 with Total Commander 11.58 (64-bit); the 32-bit build is built from the same source.

## Changelog

### 1.8.1 (2026-12-27)

#### Fixed
- **Tweaks — "Instant menus" crash on Revert:** fixed a `NULL` off-value (`MenuShowDelay` now reverts properly to `"400"` instead of crashing Total Commander).
- **Binary column preview:** fixed missing `...` truncation suffix on long `REG_BINARY` values (it was previously written past the NUL terminator).
- **`quote goto` with plugin prefix:** fixed stripping `\\RegistryExtreme\` / `\\\RegistryExtreme\` paths (previously stripped only 11 characters instead of the full prefix).

### 1.8 (2026-12-16)

#### Added
- **External translations (`lang\*.lng`).** All UI strings are now stored in UTF-8 `lang\*.lng` files (`en.lng` template, `uk.lng`, `ru.lng`) with built-in English fallback, pluralization rules (`en`, `slavic`, `polish`, `czech`, `french`, `none`), format-specifier validation, and automatic discovery in the Settings window. Adding a new language only requires copying `lang\en.lng` to `lang\<code>.lng`.
- **Unified per-monitor DPI UI.** Every window and message box now uses per-monitor DPI (`GetDpiForWindow` / `SystemParametersInfoForDpi`), monitor work-area clamping, crisp rectangular themed buttons, accessible native checkboxes/radio buttons, and scrollable long message boxes (`Ctrl+C` copies the text).
- **Tabbed Settings window.** Reorganized into 3 compact tabs (*General*, *Safety & backups*, *Paths & snapshots*; `Ctrl+Tab` switches tabs) so the dialog fits comfortably on high-DPI displays, with modern folder pickers (`IFileOpenDialog`) for `SnapshotDir` and `TweaksDir` and immediate language reload on save.
- **History window:** column sorting and keyboard shortcuts (`Enter` / `Del`), plus dark ListView header styling.
- **Permissions dialog:** localized access-right and inheritance labels.

#### Fixed
- **Settings overflow at ≥ 150% DPI** (the previous 21-row vertical stack exceeded 1080p height).
- **Button overlaps at minimum window widths** in Autoruns (`VirusTotal` / `Close`) and History (`Clear journal` / `Close`), and squeezed date boxes in Search.
- **Binary value editor** widened so 16 hex bytes no longer wrap awkwardly onto a second line; fixed `0x` hex-prefix parsing when switching between Decimal and Hexadecimal.
- **Search context menu:** disabled *Edit value* and *Copy value* on key rows.
- **Tweaks:** fixed out-of-bounds language indexing with 4th+ `.lng` languages; custom `.reg` tweaks now match `; Name.<code>:` / `; Description.<code>:` dynamically for any language code.
- **Stability:** removed global thread-argument race in Compare; fixed writing into a `const` buffer when adding a bookmark from a hive root.

### 1.7 (2026-12-16)

A review of the whole code. Several of the fixed bugs could **lose data**: please update.

#### Added
- **The version is shown in the Settings window.**
- **A question before deleting without a complete safety copy** (a part of the key cannot be read, or the copy file cannot be written). The default answer is No.
- A `.reg` export says when parts of the key could not be read.

#### Fixed: data could be lost
- **Renaming a key only in letter case** (`foo` → `Foo`) deleted the key with everything in it and reported success.
- **A change of letter case in a Cyrillic value name** removed the value (Cyrillic letters were compared case-sensitively).
- **Renaming a value that has the same name as a key** acted on the key and removed it.
- **A value with `\` in its name** (SharedDLLs, MuiCache, MountedDevices): deleting it could delete another value of a sub key; F3 and F5 did not work on it.
- **Moving a key into its own sub key** copied it into itself without end.
- **"No" to deleting a system branch** came only after its contents were gone; the question is now asked first.
- **Undo could delete keys it had not saved** (keys that cannot be read). With an incomplete copy it now deletes nothing and only writes back what was saved.
- **A roll back to a snapshot could delete keys that existed all along** and only could not be read when the snapshot was taken.
- **Values named with the look-alike characters** `∕ ꞉ ∗` could make an action hit another value; such a character is now shown with `‵` before it.
- Two deleted keys with the same name could overwrite each other's copy in `Deleted\`.
- The **multi-string editor** showed nothing after the first empty line and dropped empty lines when saving.

#### Fixed: other
- **F7 crashed Total Commander** with `History=0` or in a remote registry.
- A large F8 filled the History with one entry per item and pushed out everything older; one F8 is now one entry.
- Cleanup with `View=32` scanned one registry view and deleted in another.
- Bookmarks: renaming only in letter case removed the bookmark; two keys with the same name shared one bookmark.
- `quote goto` with the path of a value did not arrive when the key name has a special character.
- Autoruns stopped listing after a very long command.
- A value named like a key had the folder icon; a compare with an unreadable snapshot showed "no differences"; tweaks handled only 64 selected rows, and their backup `.reg` did not escape quotes in names; a move done only half now reports it and stays in the History.

#### Notes
- Snapshots made with an earlier version do not mark the keys that could not be read. **Take a new snapshot before you roll back.**

### 1.6.7 (2026-12-15)

#### Fixed
- **A path longer than about 1000 characters is refused instead of being silently cut.** A cut path could point at a parent key, so a delete could hit the wrong key.
- **A damaged or forged snapshot file (`.resnap`) is rejected** when its header is wrong (missing string terminators, impossible sizes, no memory for it), instead of overflowing buffers.
- **Import that runs longer than 2 minutes** no longer reports a false failure: the message says it is still running in the background and points to History.
- Out of memory while listing a key no longer loses the list built so far (the row is skipped).

### 1.6.6 (2026-12-15)

#### Fixed
- **A bookmark of a deleted key did nothing** (only an error sound). Enter on it now opens the nearest existing parent key and says that the bookmarked key is gone (delete the bookmark with F8).

### 1.6.5 (2026-12-15)

#### Fixed
- **F8 on a whole key ended with an error window** ("no access or file in use") on the rows every key shows (`-Search-`, `-Add Value-`, `-Open in regedit-`, `-Permissions-`, `-Add to bookmarks-`, `-Disconnect-`, `-Unload hive-`): Total Commander tries to delete them with the folder. Deleting those rows is now a harmless no-op.
- **Moving keys out of the registry deleted them.** Ctrl+Shift+F5, F6 and Shift+F6 on registry keys made Total Commander copy them and then delete the originals from the registry (found in issue #5: all keys of `HKEY_CLASSES_ROOT` were lost this way). The plugin now cancels such a move with a hint (copy with F5, delete with F8 when you are sure). Moving snapshot files still works.

#### Added
- **Mass-delete guard** (`MassDeleteLimit`, 25): after 25 deletes in a row (gaps under 10 s) the plugin asks once, default No; No stops the rest.
- **Optional full registry snapshot** (`AutoFullSnapshot=1`, off by default, about 10 s): taken before a mass delete, a big `.reg` import, cleanup and rollback; the newest `FullKeep` (3) are kept as `Auto full <time>.resnap`.
- **Automatic restore points** (`AutoBackup`, on by default): before the first change in a branch it is saved as a `.reg` in `Snapshots\Auto\` (once per branch per 30 minutes, the newest 20 are kept, nothing over 64 MB).
- **A question before deleting or moving a system branch** (`ProtectSystemKeys`, on by default): a direct child of a hive, `CurrentControlSet\Services`, `Winlogon`, `Windows\CurrentVersion` and similar. The default answer is No.
- **Read-only mode** (`ReadOnly=1`): every change is refused. All new options are in the Settings window.
- **Mass-delete guard** (`MassDeleteLimit`, 25 by default): after that many deletes in a row the plugin asks once, default No.
- **Optional full registry snapshot** (`AutoFullSnapshot=1`) before a mass delete, a big import, cleanup and rollback; the newest `FullKeep` (3) are kept.

#### Notes
- Do not import the files of `Deleted\` or `Snapshots\Auto\` all at once: they are the old state of what was changed (issue #5).

### 1.6.4 (2026-12-15)

#### Added
- **A row ` -Add to bookmarks- ` in every key** (next to ` -Open in regedit- `): Enter bookmarks the key you are in. Hide it with `ShowBookmarkEntry=0` (also in Settings). Issue #5.
- **A row `Help.md` in the root**: F3 or Enter shows a short manual (keys, rows, commands, bookmarks, History) in the language of the plugin. Hide it with `HelpEntry=0` (also in Settings).
- Two new icons for these rows.

### 1.6.3 (2026-12-15)

#### Fixed
- **The `Deleted` folder no longer fills up with one file per value.** TC deletes a selection one value at a time; values deleted one after another from the same key now go into one `.reg` file (a selection of 300 values used to leave 300 files).

#### Added
- **History:** several entries can be selected (Ctrl+A selects all); *Undo selected* and *Remove from journal* work on the whole selection, newest change first.
- `DeletedDays` (default 30): files in `Deleted\` older than this are removed automatically; `0` keeps them all.

#### Notes
- A shortcut (Ctrl+Shift+F5) for bookmarks is not added yet: it is not known what Total Commander sends to a file system plugin for it. Bookmarks stay with the `bm` command and F7 in the `Bookmarks` folder.

### 1.6.2 (2026-12-15)

#### Changed
- Check boxes, radio buttons and the message boxes of the plugin windows are drawn smooth (rounded, anti-aliased) and share one look with the other plugins of the same author; the message boxes keep the Total Commander theme (dark / light).

### 1.6.1 (2026-12-15)

#### Added
- **Autoruns: a text filter** above the list (name, command, company, category, place; not case sensitive). It works together with the tabs, and the counts on the tabs follow it. Esc clears it before it closes the window (issue #4).
- **Autoruns: right click on the column headers** gives "Size all columns to fit the content" and "Default column widths" (issue #4).

### 1.6 (2026-12-15)

#### Added
- **Autoruns: tabs** by kind (All, Run + Startup, Services, Drivers, Tasks, Context menu, Other, Problems) with the number of entries on each; they replace the filters "Only problems" and "Only classic startup" (issue #4).
- **Autoruns: icon of the program** in the Command / file column (issue #4).
- **Autoruns: Check on VirusTotal** opens the VirusTotal page of the file by its SHA-256; nothing is uploaded (issue #4).
- A separate icon for the row `New snapshot`; larger glyphs in the icons of the value types (binary, number, expandable, string).

### 1.5 (2026-12-13)

#### Added
- **The History now records every change the plugin makes**, not only the panel operations: **import of a `.reg`** (F5 of a file into the plugin), **tweaks** (Apply / Revert), **Cleanup**, **Autoruns** (delete, enable / disable) and **Roll back selected** of a snapshot. Each can be undone from the History window like a copy or a delete.
- For an import the plugin reads the file first and saves only what it touches: the values it sets or deletes, the keys it deletes, and keys it creates as "did not exist" (the undo removes them again, with the new parent keys).

#### Fixed
- A string value with a line break was written into `.reg` files (F5 of a value, backups, History) as a quoted text that does not import back correctly; such strings are now written as `hex(1):`, byte for byte.
- Undo found the wrong key or value when its name had characters outside the ANSI code page (for example Chinese, or Cyrillic on an English Windows), spaces at the ends, or the name `-`; names longer than 299 characters were cut. The journal is now stored in Unicode.
- Deleting a key exported its whole tree twice (backup in `Deleted` and the History); now once.
- Undo of a large change runs one import instead of one per key or value.
- A very long path could overflow an internal buffer.

### 1.4.2 (2026-12-11)

- **Right click on the plugin folder > Properties opens its Settings window** (also from the row `Settings`). On a key, Properties still opens it in regedit.
- **Fixed:** after a plugin menu (right click in the plugin windows) the menus and dialogs of Total Commander itself turned **light** in a dark theme. The plugin now restores the menu theme mode it changed.
- **Fixed:** tweaks with a long text value (for example a command line) were never shown as applied: string values are now compared up to 899 characters (was 63).

### 1.4.1 (2026-12-11)

#### Added
- **`TweaksDir`** (ini and Settings window): the folder of your own tweaks can be anywhere (environment variables allowed); default `Tweaks` next to the plugin.
- **Button "Folder of own tweaks"** in the Tweaks window: shows that folder in the other panel of Total Commander (creates it when missing).

#### Notes
- The group of the `.reg` tweaks is now called **Custom tweaks (.reg)**.

### 1.4 (2026-12-11)

#### Added
- **Your own tweaks.** Every `.reg` file in the folder `Tweaks` next to the plugin is a tweak in the Tweaks window (group **Custom tweaks (.reg)**): the title and description come from `; Name:` / `; Description:` comment lines, the value written on Revert from `; off:`. Apply, Revert and the backup before every change work as for the built-in tweaks.
- 23 ready tweaks from the script `win10_11_tweaks.bat` by wincmd64 in the folder `Tweaks` of the package (issue #3).

#### Notes
- Only `REG_DWORD` and `REG_SZ` values are used, up to 18 per file. Services, scheduled tasks and power settings of that script are not registry values and are not included.

### 1.3.1 (2026-12-11)

#### Added
- **`CopyKey=single`** (also in Settings): F5 / drag of a key gives one `<key>.reg` file and no extra folder (issue #1).

#### Fixed
- **All plugin windows** (cleanup, autoruns, tweaks, search, compare, new snapshot) **open centered on the Total Commander window**, like the Settings window; before, they appeared wherever Windows put them (issue #3).

#### Notes
- Total Commander always creates a folder for a copied directory first; with `CopyKey=single` the plugin writes the file next to it and removes the empty folder (the way the old Registry plugin did it). The default stays `reg`: the file inside a folder.

### 1.3 (2026-12-11)

- **History of changes with Undo.** New root row `History`: before every copy, move, delete, new key and edited value the plugin saves the previous state (a `.reg` per touched key or value, in `<SnapshotDir>\History\`). The window lists the changes, newest first; **Undo selected** puts the previous state back (undo from the newest down). Remote registries are not recorded (since 1.5 also imports, tweaks, cleanup, autoruns and snapshot roll-backs are); HKLM needs administrator rights, as the change itself did.
- **Cleaning the journal:** remove one entry, remove entries older than `HistoryDays` (default 60), clear all; old entries are also removed automatically, at most `HistoryKeep` (100) are kept. `History=0` (or the check box in Settings) switches the journal off.
- Everything of 1.2.2 is included (one `.reg` per copied key, `.reg` extension of copied values, second CLSID of the classic context menu tweak).

### 1.2.2 (2026-12-11)

- **Copying a key (F5 or drag) gives one `.reg` file** with the whole key and its subkeys (in a folder named like the key). The old behaviour, a folder tree with a `.reg` fragment per value, is `CopyKey=folder` (also in the Settings window).
- **The files of copied values now have the `.reg` extension** (they were written without any extension).
- **Tweaks:** "Classic context menu (Windows 11)" also sets the second CLSID `{51668040-5e31-4023-bbe3-149163bd80f1}` that current Windows 11 builds need (issue #2, thanks to `supra107`).

### 1.2.1 (2026-12-05)

- **Design pass:** every row of the root has its own icon (Autoruns, Tweaks, Compare keys, Connect remote, Load / Unload hive, Permissions, Settings: a gear), no row shares the broom of Cleanup any more. The rows of the root lost their glyphs and dashes (`Bookmarks`, `Snapshots`, `Settings`, `Cleanup` ...) and are recognised only directly under the root, so a key called "Settings" stays a key. The rows inside keys keep `-Search-` style names, without the extra leading space.
- Autoruns: wider status and category columns, "Task" instead of "Task (Scheduler)".

### 1.2 (2026-12-05)

- **Settings window:** the root row `Settings` (or the command `settings`) opens a window with check boxes, fields and lists for every ini setting: language, theme, registry view, service rows, backups of deleted keys, the snapshot folder and the keys snapshots skip. Only the changed keys are written to the ini; the panel refreshes at once.

### 1.1.3 (2026-12-03)

- **Sorting:** click a column header in the Autoruns, Cleanup, Search results, Tweaks and Compare windows (click again to reverse; the arrow shows the order).
- **Autoruns:** a third filter, "Only classic startup (Run, Startup folders)", gives the short list that Task Manager shows (what startup-list plugins display).
- Fixed: the snapshot window showed an empty disabled check box when no key was open; the row is now hidden. Double-click on a row of the Cleanup window opened the wrong key after sorting.

### 1.1.2 (2026-12-02)

- Fixed: with Quick View in the other panel, the cursor on a service row (` -Add Value- ` …) ended in "error loading file"; such rows now give a one-line hint text (also for F3 / F5).
- Fixed: column headers were in English when Total Commander asked for them before the plugin had read the language.
- Service rows now sort after the keys and values (an invisible leading character; `ServiceRowsLast=0` turns it off). The default column view no longer shows the extension column.

### 1.1.1 (2026-12-02)

- **Tweaks:** 14 more registry tweaks imported from the open-source WinUtil project (MIT, see `NOTICE.txt`), shown as the group **WinUtil (MIT)**; a filter box in the Tweaks window.

### 1.1 (2026-12-02)

- **Offline hives:** load hive files of another Windows (or all of them at once) under `HKEY_LOCAL_MACHINE\RE_…`, unload.
- **Autoruns:** one list of everything that starts with Windows, with file check, signature and company; disable / enable `Run` entries, safe delete.
- **Permissions:** the Windows permissions / owner dialog for a key.
- **Tweaks:** a catalogue of reversible settings with a `.reg` backup before every change.
- **Compare keys / `.reg` files** and **Watch** (live changes of a key).
- **Remote registry** of another computer.
- `copypath ps` and `copypath reg`. The ` -Add Value- ` row is no longer shown directly under a hive (values cannot be added there). New ini setting `SnapshotDir` (default `%USERPROFILE%\Snaps`).

### 1.0 (2026-12-02)

First public release.

- Registry as a virtual folder (keys = folders, values = files) with columns, own icons per type and 32 / 64-bit views.
- Edit window for strings, multi-strings, DWORD / QWORD and binary data; new values, new keys, delete, rename, copy and move; `.reg` fragments and key export; `.reg` import.
- Search window with names, data, binary, wildcards, data types, size and time filters.
- Snapshots, compare (with the registry now or another snapshot) and rollback with an undo file.
- Conservative cleanup of dead references (Uninstall, App Paths, Run, MUICache, SharedDLLs).
- Bookmarks, the **Open in regedit** row, a `goto` command that understands regedit paths.
- English, Ukrainian and Russian; light and dark theme; backups before every deletion.

## Third-party data

The tweaks in the group **WinUtil (MIT)** (registry path, value, original value, title, description) come from [WinUtil](https://github.com/ChrisTitusTech/winutil) by CT Tech Group LLC, MIT licence; the licence text is in `NOTICE.txt`. Only data is used, no code.

## License

RegistryExtreme is **freeware**: free for private, educational and commercial use; you may copy and distribute the original, unmodified archive. The source code is not published. See [LICENSE](LICENSE).

RegistryExtreme is an independent work, written from scratch. It was inspired by the classic *Registry* plugin for Total Commander, shares no code with it and is not affiliated with it.

Bugs and questions: [open an issue](https://github.com/sergiokapone/tc-registryextreme/issues) here.

## Support

RegistryExtreme is free and has no ads or paid version. If it saves you time, you can support its development:

- **[monobank jar](https://send.monobank.ua/jar/7EiyaxfeWZ)** (cards of any bank, Apple Pay / Google Pay),
- or the **Sponsor** button at the top of this repository.

A star on GitHub and a word on the Total Commander forum help too. Thank you!
