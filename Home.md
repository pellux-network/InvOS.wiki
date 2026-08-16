<div align="center">
  <img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/wordmark.svg" alt="InvOS — Inventory Operating System" width="380">
</div>

# InvOS Wiki

InvOS is a search-first storage terminal for **CC:Tweaked** (ComputerCraft), backed by
pooled standard containers and an optional crafty-turtle crafting pipeline. One advanced
computer, some wired modems, and no external database or mainframe: point a modpack's
worth of storage at one wired network and get a single searchable inventory back.

- **Repository:** [pellux-network/InvOS](https://github.com/pellux-network/InvOS)
- **License:** MIT
- **Latest release:** [![Release](https://img.shields.io/github/v/release/pellux-network/InvOS)](https://github.com/pellux-network/InvOS/releases/latest) — deployed and live on a real server
- **Status:** [![CI](https://github.com/pellux-network/InvOS/actions/workflows/ci.yml/badge.svg)](https://github.com/pellux-network/InvOS/actions/workflows/ci.yml)

## What it does

- **Search-first retrieval.** Type part of an item name and get live-filtered results while
  background scans keep indexing.
- **One pooled store.** Any number of standard containers appear as a single inventory with
  priority ordering.
- **NBT-aware.** Distinct NBT variants of the same item (enchanted tools, for example) are
  tracked and requested separately.
- **Dedicated Drop-off and Pickup.** Deposits and retrievals are decoupled from storage
  itself, so nothing is scanned mid-request.
- **Optional multi-step crafting.** A stationary crafty turtle resolves ingredients, tags,
  and multi-step trees against what is *actually in stock*, driven by a recipe pack
  generated straight from the running game.
- **Durable by design.** Every in-flight transfer is journaled before the inventory call
  that makes it real, so a crash mid-transfer reconciles from measured storage deltas on
  the next boot.
- **Honest about failure.** A full inventory, an offline node, or an unprovable journal each
  becomes a named, operator-actionable alert instead of a silent stall.

## Screenshots

<table>
<tr>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/02-search.png" width="420" alt="Search page"><br>
<b>Search</b> — live-filtered item list with stock, retrieval, and progress bars
</td>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/07-craft.png" width="420" alt="Craft page"><br>
<b>Craft</b> — browsing craftable recipes against live stock
</td>
</tr>
</table>

See the [User Guide](User-Guide) for the full screenshot set.

## Wiki sections

| Page | Audience | Covers |
|---|---|---|
| **[User Guide](User-Guide)** | Players / server operators | Installation, physical setup, daily use, keybindings, crafting, recovery, troubleshooting |
| **[Developer Guide](Developer-Guide)** | Contributors | Architecture, repository layout, runtime invariants, testing, the emulator, live deployment, releases |

## Quick start

1. Wire one advanced computer, a dedicated Drop-off inventory, a dedicated Pickup
   inventory, every storage container interface, and (optionally) a crafty turtle with its
   buffer chest, all onto one wired modem network.
2. On the computer, run:

   ```
   wget run https://raw.githubusercontent.com/pellux-network/InvOS/main/install.lua
   ```

   Run the exact same command on the turtle — the installer detects which one it's running
   on. This needs `http` enabled in the server's ComputerCraft config.
3. Boot the computer. `startup.lua` launches `/storage/main.lua` automatically and opens the
   full-screen setup wizard on first run. Setup stays read-only until you explicitly save.
4. Deposit items in Drop-off. InvOS imports them into priority order automatically, and
   indexes anything already sitting in storage.

Full detail lives in the [User Guide](User-Guide).
