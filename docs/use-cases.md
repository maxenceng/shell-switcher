# Use cases: switching Linux desktop shells and terminals without losing my setup

Converged from the map on 2026-12-09. Node ids point into `map.json`; reports are under
`research/`.

## UC1: After a shell switch, nothing tells me what my desktop does now or what I lost

### The problem and who hits it

A Hyprland user who tries Quickshell shells (Noctalia, Caelestia, DMS/dux-shell, end-4)
ends up with a desktop whose behaviour is spread across the shell's files, their own
files, and files nothing loads any more. Nothing lists what the live config does or where
each bind, rule and autostart line comes from. The user finds out what is missing by
reaching for a shortcut that no longer works, or by asking someone to diff configs by hand.

This user hit it repeatedly. Several times they asked for "the remaining discrepancies
with the previous configuration" to be found by hand. On this machine today (checked
2026-12-09 against `hyprctl -j binds`):

- **Six binds are gone.** They sit in `~/.config/hypr/user.lua`, which nothing
  `require`s: SUPER+G (gaming workspace), SUPER+B (Zen), SUPER+ALT+P (colour picker),
  SUPER+CTRL+End (first empty workspace), and SUPER+ALT+Minus/Plus (zoom).
- **Some keys now do something else.**
  - SUPER+D opened a text editor and now toggles fullscreen.
  - The DMS-era SUPER+J and SUPER+L moved focus; now SUPER+J toggles the split and SUPER+L
    locks the session. The user's HJKL navigation is gone.
- **The 4-finger-down "float" gesture in `user.lua` is gone.** The live config has a
  3-finger-left gesture instead.
- **The user carried their kitty settings over by hand** into `kitty/user.conf`, with a
  comment explaining why. That is the manual work the tool should remove, not a loss it
  should report.

Other users: every Hyprland user who switches shells or reinstalls one. Each shell has its
own place for user changes and none reads the others' (n1). CachyOS's own migration note
tells users to "manually move any custom additions" (n1).

### Evidence

- **Nothing lists the full setup at runtime.**
  - `hyprctl -j binds` shows Lua bind actions only as `HL.Dispatcher(name)` plus a
    registry number (n1, n16).
  - hyprctl has no command that lists window rules (n1).
  - Reports: [n1](../../ideas/shell-switch-keeps-setup/research/n1-landscape.md), [n16](../../ideas/shell-switch-keeps-setup/research/n16-recovering-lua-bind-arguments.md).
- **Evaluating the config offline works.** The user's own `hyprland.lua` runs to
  completion in plain Lua against a recorder stub. The stub is built from Hyprland's
  shipped `/usr/share/hypr/stubs/hl.meta.lua`. The run produced:
  - 14 requires, 88 binds, 37 window rules, 6 workspace rules and 1 startup hook;
  - zero runtime-only calls at top level.

  It also lists the loaded files, which exposes `user.lua` as dead config. Source:
  n117, [report](../../ideas/shell-switch-keeps-setup/research/n117-do-shell-lua-configs-call-runtime-hl-api.md).
- **Shell configs evaluate offline too, given a few fake values.**
  - DMS/dux-shell calls `hl.version()` and `pcall(hl.get_config, …)` at top level.
  - Caelestia and end-4 read `$HOME` and only load some files if they exist.
  - Caelestia writes files at top level.

  Every value these calls need can be supplied without a running Hyprland, and writes can
  be redirected (n117).
- **A live wrapper sees every Lua bind.**
  - `hl` is a plain table, and every shell calls `hl.bind(...)` literally, with no cached
    local.
  - `addBind` is only reachable through `hlBind`.
  - A reload rebuilds the state and re-runs `hyprland.lua` from the top.

  Source: n113, [report](../../ideas/shell-switch-keeps-setup/research/n113-does-a-replaced-hl-bind-see-every-shell.md).
- **Lost settings usually survive on disk.**
  - DMS and dux-greeter write timestamped backups of `hyprland.lua`, `binds.lua`, the
    kitty, Ghostty and Alacritty configs, and `/etc/greetd/config.toml`.
  - Caelestia overlays files and never deletes any.
  - cachyos-hypr-noctalia never touches `$HOME`.
  - end-4 is the exception: `rsync --delete`, with an optional backup in
    `~/ii-original-dots-backup`.
  - On this machine nothing was lost from disk, only from what the live config loads.

  Source: n109, [report](../../ideas/shell-switch-keeps-setup/research/n109-how-often-do-lost-settings-survive-on-di.md).
- **Ideas and their check results** (`hold` = verified, novelty 4 of 5):
  - n100, "evaluate `hyprland.lua` in a fake `hl` API": holds.
  - n107, "find settings stranded in unloaded files and backups": partly known.
  - n99, "backup-folder history per setting": holds.
  - n89, "Lua wrapper that records every bind with its source line": holds.
  - n73, "declared behaviour checked live": holds.
  - n95, "placeholder binds for keys the old setup used": holds.

### The solution

Working name **hyprkeep**. The name has an empty, undescribed GitHub repo
(`EnzoPatino/hyprkeep`) and no AUR package; pick the final name at the spike. It is a
command-line tool with no root access, no input-device access and no running Hyprland
required for its core.

1. **`hyprkeep inventory`** (n100). It evaluates `~/.config/hypr/hyprland.lua` in Lua 5.5
   against a recorder generated from `hl.meta.lua`. It reproduces Hyprland's `require`:
   - the config directory first on `package.path`;
   - wildcard loading;
   - tracking of every loaded file.

   It supplies runtime values offline: the version, which config keys exist (from the
   stub's key list), `$HOME`, and which files exist. Writes are redirected into a scratch
   folder. The output lists:
   - every bind: keys, modmask, keycode, and the file:line of the real call site, walking
     past helper functions;
   - each bind's readable action: the dispatcher name and arguments, or, for a closure,
     its source text plus the source of any local function it calls;
   - window and workspace rules;
   - gestures (`hl.gesture`);
   - environment variables (`hl.env`);
   - every `hl.config` key with its value;
   - autostart lines and `hl.on` hooks;
   - the loaded files.
2. **`hyprkeep stranded`** (n107, n99). It finds config files under `~/.config/hypr` and
   in known backup locations that the live config does not load:
   - DMS `.dms-backups/<ts>/`;
   - `.pre-*-restore-*/`;
   - `~/.config.bak`;
   - `~/ii-original-dots-backup`.

   It evaluates each with the same recorder and reports two kinds of entry, each with its
   file and date, newest first:
   - **lost**: a bind, gesture, rule, env var, option or autostart line whose key is absent
     from the live inventory;
   - **changed**: the same key now doing something else (a different dispatcher or
     arguments), or the same option with a different value.

   Before reporting, it removes everything that matches a known shell's stock config, using
   the same fixtures as the tests. That leaves only what the user wrote. Entries that call a
   shell's own command-line tool (`dms`, `qs`, `caelestia`, `noctalia`) are tagged with that
   shell. Restoring them would start or drive the other shell.
3. **`hyprkeep snapshot` and `hyprkeep diff`.** Saves an inventory before a switch and
   reports in plain words what was added, removed or changed afterwards.
4. **Kitty, through the same comparison.** A kitty reader resolves `include` and
   `globinclude` and computes effective values, the last one winning. Kitty backups then go
   through `stranded` and `diff` like Hyprland files. Other terminals are out of scope.
5. **Second priority, `hyprkeep restore-hints`** (n95). It writes a file of placeholder
   binds for lost key combos. Each one shows a notification saying what the combo used to
   do. The user adds the file themselves. Before writing a placeholder, it checks for
   collisions on key, modmask and keycode, because duplicate binds stack and both fire
   (n97).
6. **Second priority, a live wrapper** (n89). An optional first line of `hyprland.lua`
   wraps `hl.bind`, `hl.unbind` and `hl.define_submap`, using a tail call so Hyprland's
   error positions stay right. It catches binds made at runtime through `hyprctl eval`.

Conditions the checks added:
- **Bind identity** is modmask plus physical key, never the text of the bind string. On a
  `fr` layout, a keysym bind and a `code:N` bind on the same physical key are the same key.
  `xkbcli how-to-type` gives the mapping (n19). When the spelling differs between the old
  and the new bind, `diff` and `stranded` note it on the line, so a user who saw one
  spelling fail can still spot it. Whether `code:82` really fails on this build is open
  (n124).
- **The recorder stub is generated** from each release's `hl.meta.lua`, not written by
  hand (n100).
- **Loading the wrapper is the user's choice.** `dms setup` overwrites `hyprland.lua` and
  drops the wrapper line (n113), so after a DMS setup the tool warns that the wrapper is
  no longer loaded.

### Acceptance criteria

1. On this machine, without Hyprland's IPC, `inventory` lists the same set of modmask,
   key and keycode triples as `hyprctl -j binds`. It found 88 binds on 2026-12-09.
2. No bind in the `inventory` output shows an opaque action (a bare number or
   `function: 0x…`). The four zoom binds show the body of `zoomfunction`, not only
   `function() zoomfunction(-0.3) end`.
3. On this machine, `stranded` lists exactly these 6 binds as lost, each with
   `~/.config/hypr/user.lua` as its file:
   - SUPER+G: `focus workspace name:gaming`;
   - SUPER+B: `exec zen-browser`;
   - SUPER+ALT+P: `exec hyprpicker -a -n`;
   - SUPER+CTRL+End: `focus workspace emptym`;
   - SUPER+ALT+Minus and SUPER+ALT+Plus: zoom.

   SUPER+KP_Subtract and SUPER+KP_Add are not in the lost list. They match the live
   `code:82` and `code:86` binds, with the different spelling noted.
4. On this machine, `stranded` lists as changed:
   - SUPER+D: from `exec gnome-text-editor --new-window` to `fullscreen`;
   - SUPER+J and SUPER+L: from DMS-era `focus` (left and right) to `layout togglesplit`
     and `exec … session lock`.
5. `stranded` lists the 4-finger-down `float` gesture from `user.lua` as lost.
6. On this machine, `stranded` lists no lost kitty settings, because `kitty/user.conf`
   carries them and is included.
7. The `dms run -d` autostart line in `user.lua` is tagged as belonging to DMS.
8. With the DMS stock fixture subtracted, `stranded` on
   `.pre-noctalia-restore-*/hypr-dms-dir/binds.lua` lists none of DMS's stock binds.
9. Each stock config (DMS/dux-shell at 2f29431, Caelestia at 66125ba, end-4 at cbd6bd0,
   cachyos-hypr-noctalia 1.2.6-2) runs through `inventory` as a test fixture. Each run:
   - exits 0;
   - writes nothing outside its scratch folder;
   - lists a non-zero number of binds.
10. For the DMS fixture, telling the recorder that the config keys don't exist removes
    exactly the 6 `hl.config` colour keys (glow, blur tint and aurora colours). Telling it
    the version is 0.55 removes exactly the `shadowangle` and `glowangle` animations
    (n117).
11. `diff` between a snapshot taken before and after moving one bind from an included file
    to a non-included one reports exactly that bind as removed.
12. The tool runs as a normal user, without the `input` group or root.

### Still open

- n17: listing window rules at runtime. This is not needed offline, but a live check of
  which rules matched (n73) would need it.
- Backups older than the Lua switch are in hyprlang `.conf` format. `stranded` needs a
  `.conf` reader for them, or must say it skipped them.
- n21: how often shells rename their files. This decides how quickly the backup-location
  list goes stale.
- n73, a written list of required behaviour checked live, comes after `inventory`. It
  reuses the same identity rules, and it is a separate ticket once the core exists.

### Attacks

All seven attacks were checked against the files on this machine and held. Each one is
fixed above.

| # | Attack | Outcome |
|---|---|---|
| 1 | MAJOR WRONG: the kitty settings aren't lost. `kitty/user.conf` carries opacity 0.55, padding and the maps, and it is included, so the old AC4 rewarded a false report. | **Fixed.** The kitty example became evidence of manual work. A kitty reader that resolves includes was added, and AC6 now expects "no lost kitty settings". |
| 2 | MAJOR MISSING: a key now bound to something else is never reported. SUPER+J and SUPER+L were HJKL focus under DMS; now they toggle the split and lock the session. | **Fixed.** `stranded` reports a "changed" kind of entry (AC4). |
| 3 | MAJOR BREAKS: AC3 contradicted the identity rule, since SUPER+KP_Subtract and KP_Add match the live `code:82` and `code:86` binds. The "9 other binds" count was wrong too, since SUPER+CTRL+wheel is live. | **Fixed.** I recounted against `hyprctl -j binds`: 6 lost binds, listed by name. The identity rule stays, and a different spelling is noted on the line. Whether `code:82` fires is now question n176. |
| 4 | MAJOR BREAKS: the lost items drown among about 100 old DMS defaults, and the `dms run -d` autostart would be offered for restore. | **Fixed.** Shell stock configs are subtracted (AC8), and entries that call a shell's own tool are tagged (AC7). |
| 5 | MAJOR MISSING: gestures, env vars and options are out of scope, so the lost 4-finger-down float gesture is invisible. | **Fixed.** The recorder captures `hl.gesture`, `hl.env` and `hl.config` (AC5). |
| 6 | MINOR VAGUE: AC2 accepted a closure's source text that explains nothing, and AC6 pinned counts to n117's way of counting. | **Fixed.** AC2 requires the body of a called local function. AC10 names the 6 keys and 2 animations, not totals. |
| 7 | MINOR WRONG: n16 put the 4 zoom closures in `user.lua`, but they are live in `config/binds.lua:65-70`. Also, the name "hyprkeep" is taken by an empty GitHub repo. | **Fixed.** The n16 finding is corrected on the map, and the name is left for the spike to decide. |

No attack was rebutted, and none stands.

### Draft tickets

1. **Spike: record a Hyprland Lua config offline.** Generate the recorder from
   `hl.meta.lua`, reproduce Hyprland's `require`, and prove AC1 on this machine. Choose the
   implementation language (Lua 5.5 directly, or a host language embedding it) and the
   final name.
2. **`inventory` lists everything a config does.** Covers AC1, AC2, AC9, AC10 and AC12.
3. **`stranded` finds lost and changed settings.** Lost and changed entries, stock-config
   subtraction and shell tags. Covers AC3, AC4, AC5, AC7 and AC8.
4. **`snapshot` and `diff`.** Covers AC11.
5. **Kitty effective-value reader.** Covers AC6.
6. **`restore-hints` placeholder binds** (second priority, n95).
7. **Optional live `hl.bind` wrapper** (second priority, n89).

## UC2: A shell installer tells me which paths it replaces, not what will stop working

### The problem and who hits it

Shell installers do name the paths they replace:
- DMS lists each config as "Will replace" or "Keep existing".
- end-4 prints each sync command and asks before running it.
- Caelestia asks whether to back up `~/.config`.

None of them says what *stops working* as a result. On this machine `hyprland.lua` holds
no binds; it only `require`s `config/binds.lua`, `config/windowrules.lua`,
`config/autostart.lua` and the other `config/*.lua` files. DMS, Caelestia and end-4 all
replace `hyprland.lua` and leave `config/*.lua` on disk. Afterwards nothing loads them, so
every user bind, rule and autostart line stops working at once, though nothing was deleted.
SUPER+G was lost the same way: it sits in a file nothing loads (n109).

end-4 also runs `rsync --delete` on whole directories (`kitty/`, `fuzzel/`, `fish/` minus
`conf.d`, `quickshell/`) and copies over `kdeglobals` and `dolphinrc`. Its prompt names
the directory, not the files inside it that will go. All of those exist on this machine.

Every shell trier hits this at each install.

### Evidence

- **What each installer writes is known from its source** (n109):
  - the DMS deployer (`deployHyprlandConfig`, `shouldReplaceConfig`, the terminal
    deployers);
  - dux-greeter, packaged separately, which is the one that writes
    `/etc/greetd/config.toml`;
  - end-4's `install_dir__sync` and `auto_backup_configs`;
  - Caelestia's `Deployer.place_dir`, in the caelestia-dots/cli repo.
- **Two shells publish a machine-readable file map:** Caelestia's `manifest.toml`
  (`[[components.entries]] src/dest`) and end-4's `3.files-exp.yaml`. So the list of
  written files can be read at whatever commit the user is about to run, rather than kept
  by hand.
- **The losses on this machine are about what gets loaded, not files** (n109): nothing was
  deleted. The two hand-named backup conventions (`dotfiles-backup/*-migration`,
  `.pre-noctalia-restore-*`) were made by hand or by an assistant during recoveries.
- **UC1's inventory can evaluate any entry file** with a given set of files present
  (n117), so it can predict what loads after an install.
- **Related ideas.**
  - n77, "what each shell installer overwrites": holds.
  - n78, "file renames across shell releases": holds.
  - n103, a write guard: holds, but needs root.
  - n96, a trial with rollback: partly known. `/home` here is its own btrfs subvolume, so a
    snapshot before the install is possible (attack on this use case, checked).

### The solution

`hyprkeep preflight <shell>`, built on UC1:

1. **Work out the file layout after the install.**
   - For Caelestia and end-4, read the shell's own file map at the commit about to be
     installed.
   - For DMS, use a hand-written entry pinned to the Go deployer's commit.
   - For dux-greeter, use a separate entry.
   - Installer choices are passed as flags that mirror the installer's own, such as DMS
     `--term kitty` and keep or replace per config. Preflight never guesses them.
2. **Predict what will load.** Build that layout in a scratch folder: a copy of
   `~/.config/hypr` with the shell's files laid over it. Run UC1's `inventory` on it, then
   diff it against the live inventory. Report in plain words:
   - which binds, rules, gestures, options and autostart lines stop loading, with the file
     they still sit in;
   - which ones the shell adds or changes.
3. **List files outside Hyprland separately.** Files such as fish, fuzzel, kdeglobals and
   dolphinrc are listed one by one as replaced or deleted, and as backed up or not. This
   includes each file inside a directory end-4 will `rsync --delete`. Their contents are not
   interpreted.
4. **Snapshot first.** Before the user runs the installer, take a UC1 snapshot, so
   `hyprkeep diff` afterwards compares what really happened with the prediction.

Left out: the write guard (n103) needs root. A btrfs snapshot of `@home` before the install
is a possible later addition, noted under Still open.

### Acceptance criteria

1. On this machine, `preflight dms --term kitty` (replacing `hyprland.lua`) reports every
   bind from `config/binds.lua` as no longer loaded, naming that file.
2. The same holds for `preflight caelestia` and `preflight end-4`.
3. `preflight end-4` lists, as deleted or replaced:
   - each existing file under `~/.config/kitty/`, `~/.config/fuzzel/` and
     `~/.config/fish/` (outside `conf.d`);
   - `~/.config/kdeglobals` and `~/.config/dolphinrc`.

   For each, it says whether end-4's backup prompt would cover it.
4. `preflight dms` without `--term` stops and asks for the terminal choice instead of
   guessing.
5. The DMS entry and the dux-greeter entry are separate. Only the dux-greeter entry lists
   `/etc/greetd/config.toml`.
6. The Caelestia and end-4 entries are read from the shells' own file maps, pinned to a
   commit. Each manifest entry names the installer repo and commit it was read from:
   caelestia-dots/cli and caelestia-dots/caelestia, end-4/dots-hyprland, and the DMS
   deployer.
7. After a real install, `hyprkeep diff` against the preflight snapshot shows no bind loss
   that preflight did not predict.

### Still open

- Whether end-4's file step and Caelestia's deployer can run against a copied config folder
  without their package-install steps. If they can, preflight runs them directly and drops
  the hand-written DMS-style entries for those two. This needs a spike.
- A btrfs snapshot of `@home` before an install (n96), as a one-command undo.
- How often installers change their file maps (n21). Reading the shells' own maps limits
  that cost to DMS and dux-greeter.

### Attacks

All seven attacks were checked. The FATAL one held, and the use case was rewritten around
it, so it is fixed and no longer stands.

| # | Attack | Outcome |
|---|---|---|
| 1 | FATAL BREAKS: preflight ignored files that the new entry file stops loading. All three installers replace `hyprland.lua`, which on this machine only `require`s `config/*.lua`, so every bind stops loading while the old ACs passed with zero binds named. | **Fixed.** The solution is now an inventory of the predicted layout, diffed against the live one (AC1, AC2). I confirmed locally that `hyprland.lua` holds 0 `hl.bind` calls and 14 requires. |
| 2 | MAJOR WRONG: installers do say which files they will replace (the DMS TUI, `dms setup`, end-4's per-command prompt, Caelestia's backup prompt). | **Fixed.** The problem is restated as "names paths, not what stops working". |
| 3 | MAJOR MISSING: end-4 and Caelestia also overwrite fish, fuzzel, kdeglobals and dolphinrc, which all exist here. The old AC3's backup wording was wrong: the folder is skipped only with `--force`. | **Fixed.** Files outside Hyprland are listed one by one (AC3), and the backup wording is corrected. |
| 4 | MAJOR MISSING: Caelestia's `manifest.toml` and end-4's `3.files-exp.yaml` already exist, so a hand-kept table isn't needed. Rollback was wrongly dropped: `/home` is its own btrfs subvolume (`[/@home]`, confirmed). | **Fixed.** File maps are read from the shells themselves (AC6), and the `@home` snapshot is back under Still open. |
| 5 | MAJOR WRONG: `dms setup` never writes `/etc/greetd`; dux-greeter does. Whether kitty.conf is replaced depends on the installer's prompts. | **Fixed.** dux-greeter has its own entry (AC5), and the installer's choices are required flags (AC4). |
| 6 | MINOR WRONG: cachyos-hypr-noctalia has no installer to preflight; the rename is a manual wiki step. | **Fixed.** The old AC5 is dropped. |
| 7 | MINOR WRONG: the backup count was overstated, the version pins disagreed, and Caelestia's install logic is in caelestia-dots/cli. | **Fixed.** The evidence is corrected, and AC6 pins each installer's own repo. |

No attack was rebutted, and none stands. The rewritten use case has not been attacked a
second time.

### Draft tickets

1. **Spike: run the end-4 and Caelestia file steps against a copied config.** Can they run
   without their package-install steps? The answer decides between running the installer
   and reading its map.
2. **File maps per shell.** Read Caelestia's and end-4's maps; write the DMS and
   dux-greeter entries by hand. Covers AC5 and AC6.
3. **`preflight` predicts which settings stop loading.** Builds the layout and diffs the
   inventories. Covers AC1, AC2 and AC4. Depends on UC1 tickets 2 and 4.
4. **`preflight` lists files outside Hyprland.** Covers AC3.
5. **Compare a real install with its prediction.** Covers AC7.

