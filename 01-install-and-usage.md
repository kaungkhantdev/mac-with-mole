# Install Mole and common commands

Mole (`mo`) is a free, open-source (GPL-3.0) Mac cleaner you run in Terminal.
- Source: <https://github.com/tw93/Mole>
- Needs macOS 12 or newer, on Intel or Apple Silicon.

> Only install from Homebrew, github.com/tw93/Mole or mole.fit. Sites like molemac.com, moleapp.net and molefit.com are **not** Mole.
> The "Mole" app on mole.fit is a separate paid app. This guide covers the free command-line tool.

## Install
**Option A: Homebrew** (if you already use Homebrew)

```bash
brew install mole
```

**Option B: script** (no Homebrew needed; asks for your password once)

```bash
curl -fsSL https://raw.githubusercontent.com/tw93/mole/main/install.sh | bash
```

Check that it worked:

```bash
mo --version
```

**Recommended:** give Terminal Full Disk Access, so Mole can see every folder:
1. Open System Settings → Privacy & Security → Full Disk Access.
2. Turn on Terminal.
3. Restart Terminal.

## Common commands
| Command | What it does | Deleted files go |
|---|---|---|
| `mo` | Menu with all features | |
| `mo clean` | Removes caches, logs, temp files and developer junk | **Permanently**, and it empties the Trash |
| `mo uninstall` | Removes apps and their leftovers | To the Trash |
| `mo analyze` | Explores disk usage and finds large files | To the Trash |
| `mo status` | Shows live CPU, memory, disk and network | |
| `mo optimize` | Refreshes system caches and services | |
| `mo purge` | Removes old project build folders (`node_modules`, `target`, `dist`) | **Permanently** |
| `mo installer` | Removes old `.dmg`, `.pkg` and `.zip` installers | **Permanently** |
| `mo slim` | Removes Intel code from apps on Apple Silicon Macs | Original app to the Trash |
| `mo history` | Shows what Mole removed and when | |

## Preview before deleting
`--dry-run` shows what would happen and changes nothing:

```bash
mo clean --dry-run
```

```bash
mo uninstall --dry-run --with-data "App Name"
```

```bash
mo purge --dry-run
```

```bash
mo installer --dry-run
```

Add `--debug` to any command for detailed logs.

## Protect things you want to keep
```bash
mo clean --whitelist
```

Select Trash in this list to stop `mo clean` emptying it.

```bash
mo optimize --whitelist
```

```bash
mo purge --paths
```

`--paths` chooses which folders `mo purge` scans.

## Everyday examples
```bash
mo uninstall --list
```

```bash
mo uninstall --with-data "App Name"
```

```bash
mo analyze ~/Downloads
```

```bash
mo analyze /Volumes
```

`/Volumes` shows external drives.

## Update and remove Mole
| | Installed with Homebrew | Installed with script |
|---|---|---|
| Update | `brew upgrade mole` | `mo update` |
| Remove | `mo remove` | `mo remove` |

`mo remove` keeps Mole's logs. To delete them as well:

```bash
rm -rf ~/Library/Logs/mole
```
