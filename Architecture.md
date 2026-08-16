# Architecture

How the controller is put together, and the rules it is built against.

> [!NOTE]
> [`AGENTS.md`](https://github.com/pellux-network/InvOS/blob/main/AGENTS.md) in the repository
> is canonical for the runtime and crafting invariants and carries the reasoning behind each
> one. This page summarizes them so the shape is clear; it does not replace them.

## Overview

InvOS is a CC:Tweaked application written in Lua. The controller runs on one advanced
computer; the optional crafting turtle runs a separate, independent firmware tree.

The host development environment runs Lua 5.4. CC:Tweaked runs **Lua 5.2**. That gap shapes
the testing strategy — see [Development](Development).

## Layers

```
controller/storage/
  main.lua      assembles the application
  app/          services, coordination, setup, UI, monitor rendering
  core/         scanning, indexing, planning, transfers, reconciliation
  shared/       runtime, codec, durable-store helpers
```

### Presentation (`app/`)

The presentation layer is shared across every screen, never duplicated per screen.

| Module | Responsibility |
|---|---|
| `theme.lua` | Palette and semantic color roles |
| `draw.lua` | Drawing primitives |
| `layout.lua` | Screen regions |
| `buffer.lua` | Double buffering |

**Screens name a role, never a color slot** — `Theme.role.focus`, never `colors.pink`. No
renderer keeps its own copy of a drawing helper; `tests/test_ui_purity.lua` fails if one grows
back.

Other `app/` modules:

- `ui.lua` — the state reducer. `UI:reducer` maps a keymap command to a new state plus any
  side-effecting request.
- `coordinator.lua` — the single work loop.
- `keymap.lua` — translates input events to commands.
- `help.lua` — the single source of truth for what every key does, feeding both the footer
  hints and the `F1` modal.
- `import_service.lua`, `requests.lua`, `search.lua`, `match.lua`, `setup.lua`, `alerts.lua`,
  `recovery.lua`, `lifecycle.lua`, `monitor.lua`, `backup.lua`, `updater.lua`, `splash.lua`
- Crafting: `craft_service.lua`, `craft_buffer.lua`, `turtle_link.lua`, `craft_monitor.lua`

`match.lua` holds the shared query tokenizing, abbreviation, and fuzzy matching used by both
Search and Crafting.

### Core (`core/`)

Inventory scanning, indexing, planning, transfers, reconciliation, and registry logic:
`scanner.lua`, `index.lua`, `identity.lua`, `registry.lua`, `inventory_adapter.lua`,
`planner.lua`, `transfer.lua`, `reconciliation.lua`, plus the crafting-specific
`craft_planner.lua`, `craft_prefs.lua`, `recipe_repo.lua`.

### Shared (`shared/`)

`runtime.lua`, `codec.lua`, `store.lua` — durable-store and codec helpers used by both the app
and core layers.

## Dependency injection

`Main.build` in `controller/storage/main.lua` wires everything through an `environment`
table, so inventory, UI, clocks, and failure paths can all be tested without Minecraft.

New modules should match this: focused, and dependency-injected.

## The turtle tree

`turtle/` is a **second live computer** with its own `deployment_manifest.lua`.

- Never deploy controller files to it, or its files to the controller.
- Both manifests define a module named `deployment_manifest`, so tests load one or the other
  by explicit path — never by `require`, and never by prepending the turtle tree to
  `package.path`.
- `turtle/crafter/theme.lua` and `draw.lua` are **deliberate trimmed copies** of the
  controller's versions, not shared modules. The turtle tree cannot require anything under
  `controller/storage/`.

## Rendering rules

1. **Every render must end the frame it begins.** `UI:render` and both monitors hide a
   buffered window, draw, and show it again. A path that returns early or throws without
   ending the frame leaves the window hidden — the application keeps running while the screen
   freezes on the last frame, which is indistinguishable from a hang. Each render has a single
   entry and exit, with the body under `pcall`.
2. **Rendering must never mutate UI state.** Scroll offsets are computed from the selection at
   render time and discarded. `tests/test_ui_purity.lua` enforces this.
3. **Never hardcode a row or column for one screen size.** Derive every position from real
   width and height, and drop whole sections when they do not fit rather than letting them
   overlap. `tests/test_ui_sections.lua` asserts each screen still shows its sections at every
   size its tier claims to support.
4. **Measure block glyphs before drawing them.** `Draw.blockText` paints six columns per
   character; an unchecked number clips mid-glyph at the edge.

The wall monitor is **output-only** — it renders a different layout from the terminal, so hit
regions belong to the terminal alone.

## Runtime invariants

The load-bearing ones. Full list and reasoning in
[`AGENTS.md`](https://github.com/pellux-network/InvOS/blob/main/AGENTS.md#runtime-invariants).

- **Exactly one coordinator work loop** may scan or advance automation. Peripheral calls
  yield, so a second concurrent loop can duplicate transfers.
- **Journal transfer intent before the inventory call.** Never replay an uncertain or
  already-called transfer.
- **Aggregate exact-identity storage deltas are authoritative for reconciliation.** A
  `pushItems` return value is diagnostic only and must never override measured storage truth.
- **Every source in a batch is planned against the same storage snapshot.** A slot one plan
  claims must be reserved before the next source is planned — via the planner's `owned_slots`
  hook — or two item types can both select the first empty slot.
- **A zero-movement or ambiguous operation settles into an explicit blocked or recovery
  state** rather than retrying from unrelated background scan generations. `SHORT_TRANSFER`
  and `PICKUP_FULL` wait for explicit operator retry.
- **A node is only ever scanned for a reason:** requested, never scanned, or stale past
  `scanRefreshInterval`. An idle coordinator with fresh snapshots does no scan work.
- **Item identity is namespaced item ID plus the CC:Tweaked NBT hash.** Never merge distinct
  NBT variants.
- **`inventory.list()` returns only occupied slots**, so scan cost is proportional to occupied
  slots, not inventory size.
- **Every peripheral call yields roughly one server tick**; pure Lua between yields is
  comparatively free. Optimize call count and work-loop ticks, not Lua loop bodies.
- **Journal schemas 1 through 4 must all keep validating, verifying, and recovering.** An
  upgrade must never orphan a journal that was in flight when the controller stopped.

## Crafting invariants

The ones that constrain the design most. Full detail in
[`AGENTS.md`](https://github.com/pellux-network/InvOS/blob/main/AGENTS.md#crafting-invariants).

- A service must never gate itself on a rescan while in a state that forbids scanning.
- Having nothing left to move is not the same as being finished — a drain is done only when
  there is nothing to move **and** no open journal.
- No service may begin planning while another has a transfer in flight. `_stallStep` raises
  `TRANSFER_STALLED` after 60 seconds without intervening automatically.
- A rescan is the only way the controller learns the turtle produced anything.
- `turtle.craft()` reads inventory slots 1-3, 5-7, and 9-11 as the 3×3 grid. Slots 4, 8, and
  12-16 sit outside it.
- `per_cell` is how many crafts *this call* performs, not the step's maximum batch. A turtle
  slot holds one stack, so `per_cell * #cells` routinely exceeds 64.
- A craft quantity means "make N", never "bring stock up to N".
- `rednet.send` throws without an opened modem side, and the turtle's reply arrives as a
  work-loop event — so the link needs an inbox rather than polling.
- An output can have many recipes and the first is not necessarily usable. Recipes and tag
  candidates are tried in rank order with ledger rollback.
- `suckDown` takes the buffer's lowest occupied slot, so staging cannot assume buffer order
  matches recipe order.
- **A live modpack is not a fixture.** Source recipes from the running game, not a jar scan —
  about 10% of modded recipes carry runtime `conditions` a jar scan cannot evaluate.

## See also

- [Development](Development) — repository layout, tests, and the emulator
- [Status and Alerts](Status-and-Alerts) — the state machines these invariants protect
