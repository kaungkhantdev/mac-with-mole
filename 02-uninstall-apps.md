# Uninstall a Mac app completely (with Mole)

Replace `App Name` with the app's name and `appname` with a distinctive part of it.

## 1. Before you start
- Quit the app with **Cmd + Q**. If it has a menu bar icon, quit it there too.
- Eject the app's installer disk (`.dmg`) if it's still open in Finder.
- Check the exact name Mole uses:

```bash
mo uninstall --list
```

## 2. Uninstall the app and its data
Preview first (nothing is removed):

```bash
mo uninstall --dry-run --with-data "App Name"
```

Then uninstall (files go to the Trash):

```bash
mo uninstall --with-data "App Name"
```

Names with spaces need the quotes.

## 3. Find leftovers
```bash
find ~ -maxdepth 4 -iname '*appname*' 2>/dev/null
```

```bash
find /Library -maxdepth 3 -iname '*appname*' 2>/dev/null
```

Keep the `*` stars, or the search only finds exact matches. Also search for the company name, for example `*axosoft*` for GitKraken.

## 4. Delete leftovers
**Option A: to the Trash, with Mole**

```bash
mo analyze ~/Library/Application\ Support
```

Press `/` and type the name, then `Space` to select, `⌫` to delete, and confirm.

**Option B: permanently, without the Trash**

```bash
rm -rf "/path/to/leftover"
```

## 5. Finish
```bash
mo clean --dry-run
```

Then empty the Trash, so the app can't be put back.

## mo analyze keys
| Key | Action |
|---|---|
| ↑ ↓ | Move |
| Enter or → | Open folder |
| Esc or ← | Back |
| Space | Select |
| ⌫ | Delete (to Trash) |
| / | Filter by name |
| P / O | Preview / Open |
| Q | Quit |

## Good to know
- To the Trash: `mo uninstall`, `mo analyze`
- Permanent: `mo clean`, `mo purge`, `mo installer`. `mo clean` also empties the Trash.
- Mole doesn't remove:
  - folders in your home directory starting with a dot (`~/.appname`)
  - folders with a different name (for example `GitKrakenCLI`)
  - caches of a running app
  - data while the app's installer disk is open
- `mo clean` removes a deleted app's data only after 30 days untouched.
