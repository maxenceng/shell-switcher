# Glossary

| Term | Meaning |
|---|---|
| **Inventory** | Everything a Hyprland Lua config does once loaded: binds with readable actions and call sites, window rules, gestures, env, options, autostart, hooks, and the files it loaded. Read offline, without running Hyprland. |
| **Entry** | One item of an inventory (a bind, a rule, a gesture…), with the file and line it comes from. |
| **Stranded setting** | An entry that sits in a file nothing loads anymore, or in a backup, and so no longer takes effect. |
| **Changed key** | A key whose bind still exists but now does something different from before. |
| **Stock config** | What a shell ships by default; subtracted so only the user's own settings show up. |
| **Shell plugin** | A description of one desktop shell: its stock config, the files its installer writes, and its installer's choices. |
| **Terminal plugin** | A reader for one terminal's effective settings and keybinds (kitty, Ghostty). |
| **Preflight** | A prediction, before a shell install, of which entries stop loading and which other files are replaced or deleted. |
| **Snapshot** | A saved inventory, compared later with `diff`. |
