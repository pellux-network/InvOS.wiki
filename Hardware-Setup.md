# Hardware Setup

The physical build: what to place, how to wire it, and the rules that make the difference
between a working installation and a corrupt one.

## The core network

Everything lives on **one wired modem network**. Attach a wired modem to each of the
following, connect them with networking cable, and **right-click every modem** so its red
connection indicator lights up. An unlit modem is not on the network.

| Component | Required | Notes |
|---|---|---|
| Advanced computer | Yes | The controller. Runs the terminal UI. |
| Drop-off inventory | Yes | Where players deposit items. |
| Pickup inventory | Yes | Where retrievals are delivered. |
| Storage containers | Yes, one or more | Pooled into a single searchable store. |
| Status monitor | Optional | Output-only wall display. |
| Craft buffer chest | For crafting | Must sit **directly above** the turtle. |
| Crafty turtle | For crafting | Stationary. |
| Crafting monitor | For crafting | A separate 1×1 monitor. |

## Rules that matter

> [!WARNING]
> **One inventory interface per physical container.** Two interfaces on the same container
> make it appear twice, which corrupts capacity accounting and transfer planning. The setup
> wizard flags identical interfaces it can detect, but the physical topology is your
> responsibility.

> [!WARNING]
> **Drop-off and Pickup must be separate inventories**, and neither may also be a pooled
> storage node. Retrieval verification depends on controlled storage state rather than on
> mutable Pickup contents, so a container serving two roles breaks that reasoning.

> [!CAUTION]
> **Wireless modems do not work.** They do not expose adjacent inventories to the peripheral
> network, so a wirelessly connected chest is invisible to the controller.

## Container choice

Any standard inventory that CC:Tweaked exposes as a wired peripheral works — chests, double
chests, barrels, and most modded containers. There is no special block to craft.

Scan cost is proportional to **occupied slots**, not total capacity, because
`inventory.list()` returns only occupied slots. A mostly empty double chest scans about as
fast as a mostly empty barrel, so large containers are not penalized for being large.

## Crafting topology

Crafting activates only when both a craft buffer and a turtle are bound during setup. If you
are not crafting, skip this section entirely — nothing else changes.

```
        ┌─────────────────┐
        │  Buffer chest   │   ← wired modem, on the network
        └────────┬────────┘
                 │  directly above
        ┌────────┴────────┐
        │  Crafty turtle  │   ← wired modem, on the network
        └─────────────────┘
```

- The **buffer chest sits directly above the turtle.** The turtle reaches it with
  `suckDown` and `dropDown`.
- The turtle **never touches Drop-off or Pickup directly.** It only pulls from and pushes
  into the buffer; the controller moves everything else.
- The turtle is **stationary**. It is a crafting peripheral, not a robot, and moving it
  breaks its relationship with the buffer above it.
- The **crafting monitor is a separate 1×1 monitor**, distinct from the main status monitor.

> [!NOTE]
> The buffer must not be Pickup, and must not be a storage node. The setup wizard prompts
> for "the chest directly beneath the crafting turtle — not Pickup" for exactly this reason.

## Chunk loading

Every component must stay loaded. A storage node in an unloaded chunk goes offline, and the
system enters `DEGRADED` rather than silently omitting that node's stock from pooled totals.
See [Status and Alerts](Status-and-Alerts).

## Verifying the build

Before running the setup wizard, confirm:

- [ ] Every modem's red indicator is lit.
- [ ] Drop-off, Pickup, and every storage container are distinct physical containers.
- [ ] No container has two modems or two interfaces.
- [ ] The buffer chest, if any, is directly above the turtle.
- [ ] Everything is in loaded chunks.

The wizard's validation step checks peripheral availability, required wired-inventory
methods, role collisions, and duplicate storage interfaces — without moving any items. It
cannot check chunk loading or your cable routing.

## See also

- [Installation](Installation) — installing the software
- [First-Run Setup](First-Run-Setup) — binding these components to roles
- [Troubleshooting](Troubleshooting) — when a node will not appear
