# Fork history

Changes in this fork (`guideaxon/squirreldisk`) that are not in upstream
(`adileo/squirreldisk`). Base: upstream 2.6.1 (`d771c10`); merged upstream/main 2.7.0 (`1f13a14`) on 2026-12-19.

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
- **Fix (2026-12-04):** on Windows, "Open containing folder" opened Documents
  instead of the file when the path had a space in it (for example
  `...\2010_11_25_First Snow\...\00039.MTS`). `os_open` in `src/ui/app.rs` passed
  `/select,<path>` with `Command::arg`, which quotes the whole argument when it
  contains a space; Explorer cannot read that and falls back to Documents. The
  path alone is now quoted (`raw_arg`, `/select,"<path>"`), and `/` is turned
  into `\`. Paths without spaces were never affected.
  The same function serves the two buttons on the picture in the preview
  panel and the double-click on a copy, so they are fixed too.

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

## Duplicates: expand/collapse all, warning when a group would lose every copy

- **Date:** 2026-12-03 (commit `d85ffeb`)
- **Files:** `src/ui/dupes.rs` (`any_expanded`, `set_all_expanded`,
  `show_unsafe`, `dupes_unsafe_modal`), `src/ui/app.rs` and `src/ui/modals.rs`
  (new `Modal::DupesUnsafe`), `src/ui/widgets.rs` (`Icon::Collapse`)
- **Change:**
  - **Expand / Collapse all results:** a button in the duplicates toolbar, just
    left of the sort control. It reads "Expand all results" while every group is
    closed and "Collapse all results" once any group is open, with a chevron down
    or up. It shrinks to icon-only in a narrow window. Expanding opens only the
    groups currently visible (after search and filter); collapsing closes all.
  - **Warning alert:** the Move to Trash button used to be disabled when a group
    had every copy selected. It now stays enabled and opens an alert listing up
    to 3 affected groups, with three buttons: **Yes** (goes on to the usual
    confirmation; greyed out when nothing else could be removed), **No** (closes,
    changes nothing) and **Show impacted group** (clears search and filter,
    collapses everything, opens only the affected groups and scrolls to the
    first).
  - **Design decision:** "Yes" does not delete the affected groups. The app's
    rule that one copy always stays is kept, and the code skips any group with
    every copy selected, so "Yes" only proceeds with the other groups. The alert
    text says so.
- **Translations:** the 17 new strings (button, tooltips, alert text, Yes/No)
  were translated into all 24 languages on 2026-12-04.
- **Tests:** `ui::dupes::tests::expand_collapse_and_show_unsafe`.
- **Also in this commit:** `docs/Setup.md`, a docs file unrelated to the code.

## Duplicate list: aligned paths and a select-all header

- **Date:** 2026-12-04
- **Files:** `src/ui/dupes.rs` (`tag`, copy rows in `dupes_list`,
  `dupes_select_all`), `assets/i18n/*.json`
- **Problem:** in a group, the KEEP tag pushed the path of the kept copy to the
  right of the others, so paths could not be compared by eye. There was also no
  way to select or clear every group at once.
- **Change:**
  - **Aligned paths:** every copy row now starts with a tag, KEEP (green) or
    DROP (muted), both the width of the wider of the two, so the folder icon and
    path start at the same x on every row. The shield (protected) and CLONE
    markers moved to the right, just left of the date, so they can never shift
    the path. The path is truncated a little earlier on rows that have them.
  - **Select-all header:** a thin row between the "Always keep" bar and the
    list, with a checkbox in the same column as the group checkboxes, the label
    "Select all groups" and a `selected / total` count. It is the same as
    clicking each group's own checkbox: if every group is selected it clears
    them all, otherwise it selects the unselected ones with the rules' automatic
    choice. Groups already in the target state are left alone. It only acts on
    the groups shown, so a search or filter keeps the hidden ones as they are,
    and the count is of the shown groups. It shows checked, empty or a dash
    (some groups). Hidden when no group is shown.
  - **Design decision:** the control belongs to the group checkboxes, not to the
    "Always keep" rules, so it sits above the list in their column instead of
    next to the rules. A copy-level choice made by hand in a group is lost when
    that group is cleared and selected again, as with the group's own checkbox.
  - **Translations:** `DROP`, `Select all groups`, `Swap` and the two swap
    tooltips added to all 24 languages.
  - **Swap button in the preview panel:** next to the "COPIES" title (both the
    photo/video panel and the single-card panel, through `preview_head`) there is
    a small "Swap" button with a two-arrow icon (`Icon::Swap`). For a group of
    exactly two copies, one kept and one removed, one click turns the choice
    around: the kept copy becomes removed and the other kept
    (`DupesUi::swap_pair`). It is disabled, with a tooltip saying why, when the
    group has more than two copies, when both copies are kept or both removed,
    or when a copy is inside an app's library (those always stay). Like a
    hand-made change, the swap marks the group as manual, so rules no longer
    touch it.
- **Tests:** `i18n::tests::every_translation_parses_and_keeps_placeholders`,
  `ui::dupes::tests::swap_turns_a_kept_and_removed_pair_around`.

## Upstream 2.7.0 merge

- **Date:** 2026-12-19
- Reviewed upstream/main (2.6.1..2.7.0) for security before merging: updater (signed macOS bundle check), sponsor pictures (own server only, size/frame caps), cleanup finder (finds only; `safety` still gates deletes), safety path normalisation. Nothing blocking.
- Conflicts: `os_open` on Windows now uses upstream's `win_shell` (supersedes our `raw_arg` fix); settings toggles keep both `cleanup_stripes` and `limit_disk_readers`; `dupes::tag` keeps our `min_w` argument.
- Still points at upstream: the sponsor server (see the updater entry below for the release repo).

## In-app updater follows this fork's releases

- **Date:** 2026-12-19
- **Files:** `src/main.rs` (`GITHUB_REPO`, new `AGENT_REPO`), `src/scan/remote.rs`
- **Problem:** `GITHUB_REPO` was `adileo/squirreldisk`, so the updater checked upstream's latest release and offered upstream's build. Installing it would replace this fork with a build that lacks our changes (for example the duplicate finder work).
- **Change:** `GITHUB_REPO` is now `guideaxon/squirreldisk`, used by the updater. The remote-agent download in `scan/remote.rs` uses the new `AGENT_REPO` (still `adileo/squirreldisk`), because this fork does not publish `squirreldisk-agent-*` assets and the agent download must keep working.
- **Still to do before the updater can work:**
  - The fork has no GitHub releases yet; until one exists the updater finds nothing.
  - Releases must use a version above the running one (2.7.0 now), or the app sees no update.
  - Release assets must keep the names the updater looks for (the workflow publishes them).
  - On macOS, `MAC_TEAM_ID` in `src/update.rs` is upstream's Apple team, so a fork-built signed app is refused and the updater falls back to the plain executable. The fork needs its own signing identity, or it stays on the fallback.
  - `release.yml` still has `adileo/squirreldisk` in the signing check and the AppImage zsync update string.
