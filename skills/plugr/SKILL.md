---
name: plugr
description: Use when the user asks about their audio plugins, music apps, plugin updates, DAW projects (Ableton, Logic, FL Studio) or cleaning up their plugin library on a Mac with Plugr installed.
---

# Working with Plugr

Plugr scans every plugin (VST3, VST2, AU, AAX, CLAP) and music app on the user's Mac, checks developers' sites for updates, and reads which plugins each Ableton, Logic and FL Studio project uses. The `plugr` tools read that data and make small, reversible changes to it.

- Start with `get_summary` for any broad question.
- Updates: `list_updates` gives one row per product and names the update app that installs it (Native Access, Softube Central, Waves Central…). Update through that app rather than downloading installers. A "major upgrade" is usually paid; offer `ignore_update` with mode `major-upgrades` if they don't want it.
- Installing: Plugr's tools don't install, but if the user asks you to update their plugins and you can control this Mac (computer use), do it yourself. Open one update app at a time with `open_update_app`, click through its free updates, then `rescan_plugins` with that `updateApp`. If a product has no update app, use the installer from its `downloadPage` and nowhere else. Ask before a paid upgrade. Never type passwords: ask the user to enter the password or sign in. If you can't control the Mac, open the app or page and let the user install.
- After anything is updated, call `rescan_plugins` for those products before re-checking, so Plugr reads the new versions.
- Usage questions ("what do I actually use", "which reverb do I use most") go to `usage_by_type`, `project_usage` and `list_projects`. Projects can't be opened by Claude; `show_in_plugr` and `reveal_in_finder` show them to the user.
- `find_cleanup` lists duplicates, old versions and Intel-only plugins. Plugr never deletes files through these tools; tell the user how to remove something themselves and mention any projects that still use it.
- If a tool says Plugr isn't running, ask the user to open Plugr. If it says a license is needed, relay that message as written.
