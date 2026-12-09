# Draft tickets

Not filed yet. Each `##` is one issue: the heading is its title, the text under it its body.
"UC1 AC3" means acceptance criterion 3 of UC1 in [use-cases.md](use-cases.md).

## Spike: record a Hyprland Lua config offline

Generate a recorder from `/usr/share/hypr/stubs/hl.meta.lua`, reproduce Hyprland's
`require`, and list the same binds `hyprctl -j binds` does on this machine (UC1 AC1).
Choose the implementation language (Lua 5.5 directly, or a host language embedding it)
and the final name ("hyprkeep" is taken on GitHub).

## `inventory` lists everything a config does

Binds with readable actions and their call site, window rules, gestures, env, options,
autostart, hooks and loaded files. Covers UC1 AC1, AC2, AC9, AC10, AC12.

## `stranded` finds lost and changed settings

Entries in unloaded files and backups that are lost, or whose key now does something
else. Subtracts each shell's stock config and tags shell-CLI entries.
Covers UC1 AC3, AC4, AC5, AC7, AC8.

## `snapshot` and `diff`

Save an inventory and compare two. Covers UC1 AC11.

## Kitty effective-value reader

Resolve kitty's `include`s to effective values, so a switch that rewrites `kitty.conf` can
be checked. Covers UC1 AC6.

## `restore-hints` placeholder binds

Second priority (n95). Suggest placeholder binds for lost keys.

## Optional live `hl.bind` wrapper

Second priority (n89). Wrap `hl.bind` at load to record every bind, including closures.

## Spike: run the end-4 and Caelestia file steps against a copied config

Can they run without their package-install steps? The answer decides between running the
installer and reading its file map.

## File maps per shell

Read Caelestia's `manifest.toml` and end-4's `3.files-exp.yaml` at a pinned commit; write
the DMS and dux-greeter entries by hand. Covers UC2 AC5, AC6.

## `preflight` predicts which settings stop loading

Build the post-install layout in a scratch folder, run `inventory` on it and diff against
the live one. Installer choices are required flags. Covers UC2 AC1, AC2, AC4.
Depends on `inventory` and `snapshot`/`diff`.

## `preflight` lists files outside Hyprland

Each file replaced or deleted (including inside directories end-4 `rsync --delete`s), and
whether it is backed up. Covers UC2 AC3.

## Compare a real install with its prediction

After an install, `diff` against the preflight snapshot shows no unpredicted loss.
Covers UC2 AC7.
