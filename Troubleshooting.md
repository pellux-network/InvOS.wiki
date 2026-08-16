# Troubleshooting

Start from what you see. For the deliberate recovery procedures — journals, backups,
corrupted configuration — see [Recovery](Recovery).

## Nothing is moving at all

Imports stop, retrievals stop, crafting stops, and the UI stays perfectly responsive.

This is the signature symptom of a **stalled transfer**. No service may begin planning while
another has a transfer in flight, so one wedged service stops the entire installation.

1. Check Alerts (`4`) for `transfer_stalled:<service>`. It is raised 60 seconds after a
   service enters `TRANSFERRING` or `VERIFYING` without settling, and names the service.
2. Check the header state. `PAUSED` means someone pressed `P` — press it again.
3. Restart the controller. It reconciles the journal on boot.

> [!CAUTION]
> Do not try to force a half-finished transfer from outside by moving items by hand. That is
> how items get lost. Restart and let reconciliation measure what actually happened.

If the header reads `DEGRADED`, movement is waiting on an unhealthy inventory — see below.

## A container does not appear during setup

| Check | Detail |
|---|---|
| Modem indicator | Right-click the wired modem so its red indicator lights up. An unlit modem is not on the network. |
| Cable continuity | Trace the networking cable from the container to the controller. |
| Modem type | Wireless modems do not work — they do not expose adjacent inventories. |
| Chunk loading | Everything must stay in loaded chunks. |
| Peripheral type | It must be a standard inventory CC:Tweaked exposes as a wired peripheral. |

See [Hardware Setup](Hardware-Setup).

## A container appears twice

Two interfaces are attached to the same physical container. This corrupts capacity
accounting and transfer planning.

Remove the duplicate modem, then re-run setup validation. The wizard flags identical
interfaces it can detect, but the physical topology is yours to get right.

## The system says `DEGRADED`

The header names its reasons. Match them:

| Reason | Fix |
|---|---|
| "no healthy storage" | Every storage node is offline or errored. Check modems and chunk loading. |
| "Drop-off unavailable" | The Drop-off inventory is unreachable. |
| "Pickup unavailable" | The Pickup inventory is unreachable. |
| "*n* storage node(s) unhealthy" | Open Nodes (`2`) and find which are not `READY`. |

Search stays available throughout. Transfers wait for **every** configured node, so pooled
totals never silently omit stock.

Reattaching a peripheral schedules an immediate targeted scan — you should not need to
restart.

## A deposit sits in Drop-off and nothing happens

Give it a couple of seconds first. Nothing pushes an event when an item physically lands, so
a rescan is the only way the controller finds out, and a deposit can sit unnoticed for up to
the scan refresh interval — about two seconds by default.

If it persists:

1. Check the header for `PAUSED` or `DEGRADED`.
2. Check Alerts for `import_blocked:<item>`. That item type cannot currently be placed —
   typically because storage is full.
3. Check whether storage is genuinely full. Empty or expand a node.

An item type that cannot be placed is set aside with a backoff so it does not hide
importable slots behind it, so other items should continue to import.

## A retrieval never arrives

1. Open Requests (`3`) and find the request's state.
2. `BLOCKED` — check Alerts for `request_blocked:<id>`. Usually Pickup is full.
3. `PARTIAL` — some of the request was fulfilled. `R` retries the remainder.
4. `FAILED` — check Alerts for the cause. `R` retries.

Two cases deliberately do **not** auto-retry, because a move that measured zero must never be
replayed against unrelated background scans:

- `SHORT_TRANSFER` — storage accepted nothing
- `PICKUP_FULL` — Pickup accepted nothing

Both wait for an explicit `R`, or for a controller restart.

## Pickup is full

Empty it. The alert stays active while blocked work is preserved; most blocked work resumes
on its own once the inventory generation changes or a retry backoff expires. `PICKUP_FULL`
needs the explicit retry described above.

## The screen is frozen but the computer is running

If the terminal shows a stale frame while the system is otherwise alive, that is a rendering
fault rather than a hang — a render that began a frame without ending it leaves the window
hidden. Restart the controller and
[open an issue](https://github.com/pellux-network/InvOS/issues) with what was on screen.

## Key `6` is missing / crafting is unavailable

Crafting is constructed only when **both** a craft buffer and a turtle are bound. Open the
setup wizard (`5`, then `Enter`) and check steps 5 and 6.

## The Crafting page is empty

No recipe pack is loaded. A fresh installation has none until one is generated; the
controller runs fine without it, with nothing craftable. See
[Development](Development#regenerating-the-recipe-pack).

## An item exists but is not in the Crafting list

Two different things look identical here:

- The item is not craftable in a 3×3 grid. Only `crafting_shaped` and `crafting_shapeless`
  recipes are imported, because those are the only kinds a crafty turtle can perform.
  Anything made in a machine is absent by design.
- The recipe was refused at import — NBT-bearing results, NBT-constrained ingredients, and
  custom ingredient types with neither item nor tag are refused rather than approximated.

> [!NOTE]
> Nothing currently distinguishes "no such item" from "exists but is not grid-craftable" in
> the UI. Both show an empty list.

## A craft job is blocked

The job names its cause on the Crafting page. See the cause table in
[Crafting](Crafting#when-a-job-blocks). `R` retries, `C` cancels.

`TURTLE_UNREACHABLE` is the most common: confirm the turtle is running its firmware, its
modem is attached and lit, and it is on the same wired network as the controller.

## Crafting produced the wrong item, or blocks on `OUTPUT_MISSING`

The recipe pack is probably stale or was built from jars rather than from the running game.

About 10% of modded recipes carry `conditions` that only resolve at runtime, and a jar scan
reports both halves of mutually exclusive pairs. Regenerate the pack from the running game —
see [Development](Development#regenerating-the-recipe-pack).

> [!WARNING]
> A pack is a snapshot from when it was exported. Changing a mod, a config flag, or a KubeJS
> script makes it wrong with no indication, and nothing currently detects this. Regenerate
> after any modpack change.

## Items were left in the craft buffer

They are returned to storage automatically. `BUFFER_NOT_EMPTY` and `craft_buffer_stranded`
both clear themselves once the buffer is drained.

Craft jobs are not durable, so a controller restart clears them — but nothing is stranded.

## Item names are missing or wrong

Display names and stack sizes enrich gradually in the background and are a re-learnable
cache. A failed lookup does not stop scanning or input; restore the peripheral connection and
the next enrichment pass retries.

Some modded items genuinely have no display name available — mods that generate blocks at
runtime ship no static language entry for them.

## The controller boots into setup unexpectedly

Its configuration is absent or invalid *for this computer*. Installation identity is the
controller's numeric computer ID, so a configuration copied from another controller is
rejected. See [Recovery](Recovery#corrupted-configuration).

## Still stuck

Open an issue at
[pellux-network/InvOS/issues](https://github.com/pellux-network/InvOS/issues). Include what
you observed, what you expected, the header state, and any alerts.

## See also

- [Recovery](Recovery) — deliberate recovery procedures
- [Status and Alerts](Status-and-Alerts) — the full alert catalogue
