# Setup: running SquirrelDisk from the Desktop

## What the Desktop shortcut points to

`C:\Users\rahul\Desktop\SquirrelDisk.lnk` launches the **release build** of this
repo:

- **Target:** `D:\GAXON\squirreldisk\target\release\squirreldisk.exe`
- **Start in:** `D:\GAXON\squirreldisk\target\release`
- **Arguments:** none

## How it works without VS Code

The exe is a standalone native program (Rust + egui). It does not need VS Code,
a terminal, Cargo or any server running. Double-click the shortcut and it opens.
VS Code is only used to edit the code.

The catch: the shortcut runs whatever exe was last built. Changing the code does
**not** change the app until you rebuild.

## Update the app after changing code

1. Close SquirrelDisk if it is open (Windows cannot overwrite a running exe).
2. In a terminal, from `D:\GAXON\squirreldisk`:

   ```
   cargo build --release
   ```

   A full release build takes about 4-5 minutes; later builds are faster.
3. Double-click the Desktop shortcut. It now runs the new build.

The exe is rebuilt at `target\release\squirreldisk.exe`; there is nothing to
copy or reinstall.

## Notes

- `cargo run` (debug build, `target\debug\`) is **not** what the shortcut uses.
  Use it only for quick tests from the terminal.
- If the shortcut is ever broken, recreate it: right-click
  `target\release\squirreldisk.exe` > Send to > Desktop (create shortcut).
- Last release build done: 2026-12-03, including the expand/collapse-all button
  and the "every copy selected" warning.
