<div align="center">
  <img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/wordmark.svg" alt="InvOS — Inventory Operating System" width="380">
</div>

# InvOS Wiki

InvOS is a search-first storage terminal for **CC:Tweaked** (ComputerCraft), backed by
pooled standard containers and an optional crafty-turtle crafting pipeline. One advanced
computer, some wired modems, and no external database or mainframe: point a modpack's
worth of storage at one wired network and get a single searchable inventory back.

[![Release](https://img.shields.io/github/v/release/pellux-network/InvOS)](https://github.com/pellux-network/InvOS/releases/latest)
[![CI](https://github.com/pellux-network/InvOS/actions/workflows/ci.yml/badge.svg)](https://github.com/pellux-network/InvOS/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](https://github.com/pellux-network/InvOS/blob/main/LICENSE.md)

## What it does

- **Search-first retrieval.** Type part of an item name and get live-filtered results while
  background scans keep indexing.
- **One pooled store.** Any number of standard containers appear as a single inventory with
  priority ordering.
- **NBT-aware.** Distinct NBT variants of the same item — an enchanted tool, for example —
  are tracked and requested separately.
- **Dedicated Drop-off and Pickup.** Deposits and retrievals are decoupled from storage
  itself, so nothing is scanned mid-request.
- **Optional multi-step crafting.** A stationary crafty turtle resolves ingredients, tags,
  and multi-step trees against what is *actually in stock*, driven by a recipe pack
  generated from a running game.
- **Durable by design.** Every in-flight transfer is journaled before the inventory call
  that makes it real, so a crash mid-transfer reconciles from measured storage deltas on
  the next boot.
- **Named failures.** A full inventory, an offline node, or an unprovable journal each
  becomes a named, operator-actionable alert rather than a silent stall.

<table>
<tr>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/02-search.png" width="420" alt="Search page"><br>
<b>Search</b> — live-filtered item list with stock and progress bars
</td>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/07-craft.png" width="420" alt="Craft page"><br>
<b>Craft</b> — browsing craftable recipes against live stock
</td>
</tr>
</table>

## Quick start

1. Wire one advanced computer, a dedicated Drop-off inventory, a dedicated Pickup
   inventory, and every storage container interface onto **one wired modem network**. See
   [Hardware Setup](Hardware-Setup) for the rules that matter.
2. On the computer, run:

   ```
   wget run https://raw.githubusercontent.com/pellux-network/InvOS/main/install.lua
   ```

3. Boot the computer. `startup.lua` launches the application and opens the setup wizard on
   first run. Setup stays read-only until you explicitly save.
4. Deposit items in Drop-off. InvOS imports them into priority order automatically, and
   indexes anything already sitting in storage.

> [!NOTE]
> The installer needs `http` enabled in the server's ComputerCraft config. Without it, see
> the manual install in [Installation](Installation).

Full detail: [Installation](Installation) → [Hardware Setup](Hardware-Setup) →
[First-Run Setup](First-Run-Setup).

## Where to go

### Getting started

| Page | Covers |
|---|---|
| [Installation](Installation) | Installing, updating, and rolling back on the computer and the turtle |
| [Hardware Setup](Hardware-Setup) | Wired-network topology and the physical rules that make it work |
| [First-Run Setup](First-Run-Setup) | The ten-step setup wizard, node priority, and validation |

### Using InvOS

| Page | Covers |
|---|---|
| [Daily Use](Daily-Use) | Depositing, searching, retrieving, and how scanning is timed |
| [Crafting](Crafting) | Enabling crafting, planning jobs, and what blocks them |
| [Keybindings](Keybindings) | Every control on every screen |
| [Status and Alerts](Status-and-Alerts) | Lifecycle states, node states, and the alert catalogue |

### When things go wrong

| Page | Covers |
|---|---|
| [Troubleshooting](Troubleshooting) | Symptom-first lookup: what you see, what causes it, what to do |
| [Recovery](Recovery) | Full inventories, offline nodes, unprovable journals, floppy backup |

### Contributing

| Page | Covers |
|---|---|
| [Architecture](Architecture) | How the controller is put together and the rules it is built against |
| [Development](Development) | Repository layout, test suites, the emulator, releases |

## Project

- **Repository:** [pellux-network/InvOS](https://github.com/pellux-network/InvOS)
- **License:** MIT
- **Runtime:** CC:Tweaked / CraftOS, Lua 5.2
