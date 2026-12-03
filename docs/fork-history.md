# Fork history

Changes in this fork (`guideaxon/squirreldisk`) that are not in upstream
(`adileo/squirreldisk`). Base: upstream 2.6.1 (`d771c10`).

## Previews of every copy in the duplicate panel (and on Windows)

- **Date:** 2026-12-01
- **Files:** `src/ui/dupes.rs` (`shell_thumb`, `Thumbs`, `path_key`,
  `DupesUi::copy_thumb`, `preview_head`, `dupes_preview_media`), `Cargo.toml`
- **Problem:** duplicate previews were macOS-only (Quick Look), so on Windows
  every group showed a blank "JPG" card. The panel also showed a single preview
  per group, taken from its first local copy.
- **Change:**
  - **Windows previews:** thumbnails come from Explorer
    (`IShellItemImageFactory`, `SIIGBF_THUMBNAILONLY`), up to 480 px, made on two
    background threads. They work for photos, videos, and HEIC/RAW when Windows
    has the codec. A file with no thumbnail of its own shows the old placeholder
    card instead of a generic icon. This also fills in the thumbnails in the
    group list on Windows.
  - **Per-copy previews:** for photo, RAW and video groups the right-hand panel
    now shows a card for every copy, one under the other: its own picture
    (letterboxed in its real shape, with the play/duration/4K/RAW badges), then
    its place, full path and the Keep/Remove switch. The open and show-in-file-
    manager buttons sit on each picture. The column scrolls (mouse wheel or the
    scrollbar) when the cards do not fit, and starts at the top for each newly
    selected group. Only the cards in view are decoded.
  - **Design decision:** each copy's details (place, date, full path, Keep/Remove
    switch) stay directly under its own picture, as one card. The old layout, a
    single preview on top and one separate "COPIES" list below it, was dropped for
    photo, RAW and video groups on purpose. Only the header (name, size, kind,
    fingerprint) stays fixed at the top of the panel; everything else scrolls
    with the cards. Checked in a window that fits the screen: scrolled to the
    very end, the last card shows its picture and details in full.
  - **Unchanged:** other file types keep the old single-card panel, and with no
    group selected the panel keeps its "Pick a file to see it here" hint.
  - **Cache keys:** the thumbnail cache is keyed by `u64` now: a group id, or a
    hash of the path (`path_key`, top bit set) for one copy.
- **Dependency:** `windows` 0.62 (Windows only), the version `trash` already
  pulls in, so no second copy is compiled.
- **Limits:** copies on SSH or cloud places have no local file and keep the
  placeholder card. Photo details (dimensions, date, device) are still macOS-only
  (Spotlight), so on Windows the panel shows the fingerprint only.
- **Tests:** `ui::dupes::tests::shell_thumbnail_of_a_photo` (a real JPG through
  Explorer), `copy_previews_are_keyed_apart`.

## Right-click menu on duplicate copies

- **Date:** 2026-12-01
- **File:** `src/ui/dupes.rs` (`dupes_copy_menu`, `DupesUi::copy_menu`, and the
  copy rows in `dupes_list`, `dupes_preview` and `dupes_preview_media`)
- **Change:** right-clicking a copy of a duplicate file, in the expanded list or
  under "COPIES" in the preview panel, opens a menu with:
  - **Open containing folder:** opens the file manager with the file selected
    (`os_open(path, true)`, the same call as the existing "Show in file manager"
    button).
  - **Copy file path:** copies the full path and shows the "Path copied" toast.
- **Behaviour:** only copies on this machine get "Open containing folder"; SSH
  and cloud copies (and the demo data) get "Copy file path" only. Clicking
  elsewhere or pressing Esc closes the menu. Right-clicking a collapsed group
  row does nothing, since a group has several paths.
- **Translations:** "Open containing folder" and "Copy file path" are new
  strings with no translations yet, so they show in English in every language.

## Duplicate-rule matching accepts Windows paths

- **Date:** 2026-12-01
- **File:** `src/dupes/mod.rs` (`glob_match`)
- **Problem:** "Always keep" rules in the duplicate finder only understood `/`
  as a folder separator. On Windows, copy paths use `\`, so a plain folder rule
  such as `F:\RP_Bak_Photos_Videos\Photos` matched nothing, and so did
  `**/Photos/**`. Only a pattern ending in `\**` happened to work.
- **Change:** the pattern and the path are both converted from `\` to `/` before
  matching. `\` and `/` are now the same separator, so these all work:
  `F:\Photos`, `F:\Photos\`, `f:/photos`, `F:\Photos\**`, `**\Photos\**`,
  `**/Photos/**`. Matching is still case-insensitive, and `Photos` does not match
  `Photos2`.
- **Side effect:** on Linux/macOS (and SSH or cloud paths) a literal backslash in
  a file name is now read as a separator. The only effect is that a rule can
  protect slightly more than before, which is the safe direction.
- **Tests:** `dupes::tests::globs_on_windows_paths`.
