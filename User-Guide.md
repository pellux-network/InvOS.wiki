# User Guide

Everything needed to install, configure, and operate InvOS on a live server. For internals
and contribution workflow, see the [Developer Guide](Developer-Guide).

## Contents

- [Physical topology](#physical-topology)
- [Installation](#installation)
- [First setup](#first-setup)
- [Normal use](#normal-use)
- [Keybindings](#keybindings)
- [Crafting](#crafting)
- [Lifecycle states](#lifecycle-states)
- [Recovery](#recovery)
- [Floppy backup](#floppy-backup)
- [Upgrading](#upgrading)
- [Screenshots](#screenshots)

## Physical topology

Use one advanced computer as the controller. Connect it, the Drop-off inventory, the
Pickup inventory, every storage container interface, and (optionally) the status monitor to
**one wired modem network**. Right-click each wired modem so its red connection indicator
is active.

Rules that matter:

- **One inventory interface per physical container.** Duplicate interfaces on the same
  container make it appear twice and corrupt capacity and transfer planning. Setup flags
  identical interfaces, but the physical topology is on you.
- **Drop-off and Pickup must be separate inventories**, and neither can be a pooled storage
  node.
- **Wireless modems don't work** for this — they don't expose adjacent inventories to the
  peripheral network.

For crafting, also wire in:

- A **buffer chest**, sitting directly above a stationary **crafty turtle**. The turtle
  never touches Drop-off or Pickup directly — it only sucks from and drops into the buffer.
- A **1×1 crafting monitor**, separate from the main status monitor.

## Installation

On the computer itself:

```
wget run https://raw.githubusercontent.com/pellux-network/InvOS/main/install.lua
```

Run the **same command** on the crafting turtle — the installer auto-detects which device
it's running on via the `turtle` global. This requires `http` enabled in the server's
ComputerCraft config.

### Manual install (no HTTP)

1. Shut down the target computer.
2. Confirm its numeric computer ID and label.
3. Copy only the files listed in `controller/storage/deployment_manifest.lua`, preserving
   paths relative to `controller/`.
4. Do **not** copy tests, docs, Git files, dev helpers, or any `storage/data` directory.
5. Boot the computer. Root `startup.lua` launches `/storage/main.lua` automatically.

Either way, first boot opens the full-screen setup wizard. Setup stays **read-only** until
the final save — nothing is committed until you explicitly save it.

## First setup

1. Review wired inventory discovery.
2. Assign the dedicated **Drop-off**.
3. Assign the dedicated **Pickup**.
4. Add each physical storage container once, with a recognizable label. **Lower priority
   numbers receive imports first.**
5. Run validation — checks availability, required wired-inventory methods, role collisions,
   and duplicate storage interfaces, without moving any items.
6. Review and save. The installation captures the controller's computer ID and starts
   indexing immediately; no reboot required.

Revisit configuration any time from `5 SETUP`. In the wizard: arrow keys move, `Enter`
selects, `Left`/`Right` (or `Backspace`) step between wizard pages, `R` renames the selected
storage node (on the storage step), `F10` cancels back to the Setup page. **Escape is not
captured** — Minecraft uses it to close the computer screen.

## Normal use

Put items in **Drop-off**. InvOS imports them into healthy storage nodes in priority order.
Anything already sitting in storage is indexed automatically.

Importing is batched: each cycle scans storage, issues every planned move, then rescans to
measure what actually landed — so a cycle's cost is mostly fixed regardless of how much it
carries. Two limits bound a batch:

- `slot_batch_limit` — how many Drop-off slots join one cycle (ships at `1`)
- `batch_limit` — the total moves issued in one cycle

On the terminal, type any part of an item name. Results update live while background scans
continue. Select an item, resolve an exact NBT variant if one exists, and request:

- a single item
- a full stack
- everything available
- an exact typed quantity

Retrieved items land in **Pickup**.

A node is only rescanned when there's a reason: an explicit request (peripheral
reattaching, or a planning/verification gate), or its last scan is older than
`scan_refresh_interval` (default 2 seconds). This is also the *only* way a fresh Drop-off
deposit is noticed — nothing pushes a physical-arrival event, so a deposit can sit unnoticed
for up to `scan_refresh_interval` before import starts. `READY` means the index is both
complete *and* settled, not merely "was complete once."

**Avoid manually moving storage items while a transfer is verifying.** The controller
treats a complete live scan as truth and will wait, not guess, if an unrelated change makes
the result ambiguous.

## Keybindings

Digit keys `1`–`6` jump directly to a page from anywhere; `F10` pops back one level (from a
prompt or modal) and `F1` opens the in-app help screen from anywhere.

| Key | Page |
|---|---|
| `1` | Search |
| `2` | Nodes |
| `3` | Requests |
| `4` | Alerts |
| `5` | Setup |
| `6` | Crafting (only if a turtle and buffer are bound) |

### Search page

| Key | Action |
|---|---|
| Type | Filter results live |
| `Up`/`Down` | Move selection |
| `Tab` | Complete the highlighted item and open its retrieve prompt |
| `Enter` | Open the retrieve prompt for the selected item |
| `Delete` | Clear the search box |
| `Backspace` | Delete last character |
| `F3` | Cycle sort: most requested (default) → name → stock → recently requested |

### Retrieve quantity prompt

| Key | Action |
|---|---|
| `Enter` | Request one |
| `S` | Request a full stack |
| `A` | Request everything available |
| `0`–`9` then `Enter` | Request an exact typed quantity |
| `C` | Plan a craft for whatever storage can't fill (if crafting is enabled) |
| `F10` | Cancel back to Search |

### Nodes page

| Key | Action |
|---|---|
| `Up`/`Down` | Scroll the node list |

### Requests page

| Key | Action |
|---|---|
| `Up`/`Down` | Select a request |
| `R` | Retry the selected request |
| `C` | Cancel the selected request |

### Alerts page

| Key | Action |
|---|---|
| `Up`/`Down` | Select an alert |
| `A` | Dismiss the selected alert — or, on an `update_available` alert, arm the update confirmation |
| `Enter` (during an armed recovery release) | Confirm release |
| `A` (during an armed recovery release) | Re-arm the confirmation |
| *any other key* (during an armed recovery release) | Cancel the release |
| `A` (during an armed update confirmation) | Confirm and start the update |
| *any other key* (during an armed update confirmation) | Cancel the update |
| `A` (if the turtle is unreachable after confirming) | Proceed, updating the controller only |
| *any other key* (if the turtle is unreachable after confirming) | Cancel the update |

Selecting `A` on an `update_available` alert doesn't dismiss it — it arms a second
confirmation ("press A again to update"), which is what the [Upgrading](#upgrading) section
below calls "press `A` twice." Any key other than `A` while armed cancels back out rather
than dismissing the alert.

### Crafting (key `6`)

| Key | Action |
|---|---|
| Type | Filter the recipe list live |
| `Up`/`Down` | Move selection |
| `Tab` | Complete the highlighted recipe and open its quantity prompt |
| `Enter` | Open the quantity prompt for the selected recipe |
| `F2` | View craft jobs |
| `F3` | Cycle sort: catalogue order / best match → name |
| `Delete` | Clear the recipe search box |

**Craft quantity prompt:** `0`–`9` types the amount, `Enter` plans the craft, `A` plans the
maximum craftable amount.

**Craft plan review:** `Enter` commits the plan, `D` toggles delivery between storage and
Pickup, `P` pins the highlighted tag/recipe choice, `Up`/`Down` moves among chosen tags.

**Craft jobs (`F2`):** `Up`/`Down` selects a job, `Enter` confirms, `R` retries, `C`
cancels, `F2` returns to recipe search.

### Global, everywhere

| Key | Action |
|---|---|
| `F1` | Open/close the help screen |
| `F10` | Back one level (only where there's a level to pop) |
| `P` | Pause or resume automation (not inside search boxes, Setup, or an armed recovery release) |

Press `F1` at any time to see the exact controls valid on the screen you're on — the modal
is generated from the same source the footer hints read from, so it never drifts from what
a keypress actually does.

## Crafting

Crafting is entirely optional — it only activates when **both** a buffer inventory and a
turtle are bound in Setup. Leave them unbound and nothing else about the system changes.

- Key `6` opens Crafting and lists **every** craftable output in the loaded recipe pack,
  including items you currently hold none of — you can't search for what you don't have.
- Pick an item, enter a quantity, review the plan, and commit.
- A quantity means **make that many**, not *top up to* that many. Requesting 250 sticks
  crafts 250 regardless of current stock. "Top up" is the ordinary Search retrieval.
- Results go to Pickup by default; toggle destination to storage with `D` before
  committing.
- **One job runs at a time**; additional jobs queue, because there's one buffer and one
  turtle.
- Ingredients are withdrawn through the same request pipeline as an ordinary retrieval,
  just addressed to the buffer instead of Pickup.

### When a job blocks

A blocked job stops and names its cause on the Crafting page; `R` retries, `C` cancels.
Jobs are **not durable** — a controller restart clears them — but nothing is stranded:
anything left in the buffer with no active job is returned to storage automatically.

| Cause | Meaning |
|---|---|
| `INSUFFICIENT_MATERIALS` | The plan can't be satisfied from stock; the shortfall lists what's missing |
| `TURTLE_UNREACHABLE` | The turtle didn't accept or didn't answer — check it's running, its modem is attached, and it's on the same wired network |
| `INGREDIENT_MISMATCH` / `CRAFT_FAILED` | The buffer didn't hold what the controller expected; the turtle refuses rather than crafting something wrong |
| `OUTPUT_MISSING` | The turtle reported success but the buffer holds no result |
| `BUFFER_NOT_EMPTY` | Items were found in the buffer with no job running (left by an interrupted job) — they're returned to storage automatically; the alert clears itself |

`TRANSFER_STALLED` is not craft-specific: it names any service that has claimed a transfer
for over a minute without settling. No service may plan while another has a transfer in
flight, so one wedged service stops the **whole installation** — imports and retrievals
included — with "nothing happens" as the only other symptom. Nothing intervenes
automatically, because forcing a half-finished transfer from outside is how items get lost.
Restart the controller; it reconciles the journal on boot.

## Lifecycle states

| State | Meaning |
|---|---|
| `READY` | Required inventories are healthy and the initial index is complete |
| `DEGRADED` | Search and status stay usable; inventory movement waits while a configured node or required I/O inventory is unhealthy |
| `PAUSED` | Scans and UI stay available; automated movement is stopped by the operator (`P`) |
| `RECOVERING` | Reserved for compatibility — current recovery runs as a background worker without replacing the whole UI |
| `SETUP_REQUIRED` | Configuration is absent, invalid for this computer, or not yet committed |
| `INDEXING` | The initial live inventory index is still being built |
| `ERROR` | Persistence or another critical boundary failed; input stays available when safe |

## Recovery

### Full inventory

Empty or expand the named Drop-off, Pickup, or storage node. The alert stays active while
blocked work is preserved. Most blocked work resumes on its own once the inventory
generation changes or a retry backoff expires. Two cases deliberately **do not** auto-retry,
because a move that measured zero must never be replayed against unrelated background scans:

- `SHORT_TRANSFER` — storage accepted nothing
- `PICKUP_FULL` — Pickup accepted nothing

Both wait for an explicit operator retry (or a controller restart, which clears in-flight
import/request state without touching storage).

### Offline node

Check the wired modem, cable, interface, and chunk loading. Reattaching schedules an
immediate targeted scan. Search stays available in `DEGRADED`, but transfers wait for
**every** configured storage node, so pooled totals never omit inventory silently.

### Ambiguous journal

After a restart, the controller reconciles any unfinished call from the saved exact-identity
total across the recorded storage-node scope — never from remembered Pickup/Drop-off
contents, a compacted slot, or by repeating the call. If every recorded node is healthy,
recovery completes from the measured delta and retires the journal automatically. If the
delta is impossible or unprovable, the UI stays responsive but inventory automation blocks
behind a critical alert. **Do not delete the journal or repeat the request** — restore every
recorded storage node and review any concurrent manual storage changes instead.

If restoring nodes doesn't clear the block, an operator can **release it explicitly** from
the Alerts page (a two-key confirmed sequence). Releasing retires the unprovable journal,
logs a warning naming the release, and lets automation resume — but it means giving up proof
of what the interrupted transfer moved. Compare storage totals against expectations before
doing this.

A Drop-off change noticed *before* any inventory call is issued is not ambiguous, since
nothing was actually sent — the import just abandons that attempt and rediscovers what
Drop-off holds on the next tick.

### Corrupted configuration

The store retains one previous validated configuration. If neither copy is valid, the
controller enters setup. Recover from a configuration-only floppy or reassign inventories by
hand. Never copy a config from another controller without reviewing and committing it —
installation identity is recaptured during recovery.

### Failed metadata

Names and stack sizes enrich gradually in the background. A failed `getItemDetail` call
doesn't stop scanning or input; restore the peripheral connection and let the next
enrichment pass retry.

## Floppy backup

Backups contain **only** validated configuration and item aliases — never program files,
inventory counts, derived indexes, request history, transfer journals, or snapshots.

Insert a writable floppy in a connected disk drive and use the backup action. On a fresh
installation, choose recovery in setup, review every discovered binding, run validation, and
explicitly save. Recovery never enables automation automatically.

## Upgrading

**From inside the app:** open Alerts. If an `update_available` alert is present, press `A`
twice to confirm — this updates both the controller and (if reachable) the crafting turtle,
and reboots automatically.

**From outside the app:** run `wget run .../install.lua update` on the computer.

Both preserve `storage/data/` exactly, since neither touches anything outside the deployment
manifest.

### Manual upgrade

1. Pause automation (`P`) and wait until nothing is `TRANSFERRING` or `VERIFYING`.
2. Make a configuration/alias floppy backup.
3. Shut down the controller.
4. Replace only manifest-listed runtime files. Preserve `storage/data/` in place.
5. Boot, confirm the installation identity, and verify `READY` before resuming normal use.

For rollback, restore previous runtime files while leaving local data in place. Never move
inventory snapshots or journals between computers.

## Screenshots

<table>
<tr>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/01-splash.png" width="420" alt="Boot splash screen"><br>
<b>Boot splash</b> — animated wordmark shown on cold boot
</td>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/02-search.png" width="420" alt="Search page"><br>
<b>Search</b> — live-filtered item list with stock, retrieval, and progress bars
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/03-nodes.png" width="420" alt="Nodes page"><br>
<b>Nodes</b> — every bound inventory node with live utilization
</td>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/04-requests.png" width="420" alt="Requests page"><br>
<b>Requests</b> — outstanding pickups with per-request progress
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/05-alerts.png" width="420" alt="Alerts page"><br>
<b>Alerts</b> — operator-actionable warnings, or confirmation of a healthy system
</td>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/06-setup.png" width="420" alt="Setup page"><br>
<b>Setup</b> — reviewing and changing inventory roles
</td>
</tr>
<tr>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/07-craft.png" width="420" alt="Craft page"><br>
<b>Craft</b> — browsing craftable recipes and current stock
</td>
<td align="center" width="50%">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/08-monitor.png" width="420" alt="Wall-mounted status monitor"><br>
<b>Status monitor</b> — the public wall display beside the terminal
</td>
</tr>
</table>

These are captured in game and include the computer's Minecraft GUI frame.
