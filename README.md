# shell-switcher

Switch Hyprland desktop shells (DMS, Noctalia, Caelestia, end-4…) without silently losing
your setup. Working name; nothing is built yet.

## The problem

- **After a switch**, nothing tells you what your desktop does now or what you lost. Binds
  sit in files nothing loads anymore, and keys you relied on now do something else.
- **Before an install**, the installer names the paths it replaces but not what stops
  working. If your `hyprland.lua` only `require`s `config/*.lua`, replacing it drops every
  bind at once, though no file was deleted.

## The plan

Read the Hyprland Lua config offline, without running Hyprland, and build on that:

| Command | Does |
|---|---|
| `inventory` | every bind (with a readable action), rule, gesture, option and autostart line, and where it comes from |
| `stranded` | settings left in unloaded files and backups, and keys that now do something different, minus each shell's stock config |
| `snapshot` / `diff` | save an inventory and compare two |
| `preflight <shell>` | predict what will stop loading if you install that shell, and which other files it replaces or deletes |

Also in v1: `restore-hints` (placeholder binds for lost keys) and a live `hl.bind` wrapper
you load with one `require` line. Shells and terminals (kitty and Ghostty first) are
described by plugins. Hyprland Lua configs only (0.57+). Runs as a normal user, with no root
and no keyboard access.

## Status

Planning. See [docs/use-cases.md](docs/use-cases.md) for the problems, evidence,
acceptance criteria and the attacks they survived, and [docs/tickets.md](docs/tickets.md)
for the first tickets.
