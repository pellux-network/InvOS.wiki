# Crafting

Optional multi-step crafting through a stationary crafty turtle, planned against what is
actually in stock.

## Enabling it

Crafting activates only when **both** a craft buffer and a turtle are bound in the setup
wizard — steps 5 and 6. Leave them unbound and the craft service is never constructed;
nothing else about the system changes.

Build the topology first: see [Hardware Setup](Hardware-Setup#crafting-topology). The buffer
chest must sit directly above the turtle, and both need wired modems on the same network as
the controller.

Install the turtle's own firmware with the same installer command you used on the computer —
it auto-detects the device. See [Installation](Installation).

## The Crafting page

Press `6` to open Crafting. It lists **every** craftable output in the loaded recipe pack,
including items you currently hold none of — you cannot search for what you do not have.

| Key | Action |
|---|---|
| Type | Filter the recipe list live |
| `Up` / `Down` | Move the selection |
| `Enter` | Open the quantity prompt for the selected recipe |
| `Tab` | Complete the highlighted recipe and open its quantity prompt |
| `F2` | View craft jobs |
| `F3` | Cycle sort: catalogue order (or best match while searching), then name |
| `Delete` | Clear the recipe search box |

## Planning a craft

1. Pick an output and press `Enter`.
2. Type a quantity, or press `A` for the maximum craftable amount. `Enter` plans it.
3. Review the plan. `D` toggles delivery between storage and Pickup, `P` pins the
   highlighted tag choice, and `Up`/`Down` moves among chosen tags.
4. `Enter` commits.

> [!IMPORTANT]
> A quantity means **make that many**, not *top up to that many*. Requesting 250 sticks
> crafts 250 regardless of how many you already have. The "top up" behavior is an ordinary
> Search retrieval.

Results go to **Pickup** by default. Toggle to storage with `D` before committing.

### Tag pinning

Where a recipe accepts a tag — any plank, any log — the planner ranks candidates by what is
actually in stock, with one level of lookahead, so the option you can actually make sorts
first. Press `P` on the plan review screen to pin the highlighted tag to a specific item, and
the planner will use that choice from then on.

> [!NOTE]
> Pinning applies to **tag** choices. Which recipe is chosen for an output with several
> recipes is decided by rank order and cannot currently be pinned from the terminal.

## How a job runs

Ingredients are withdrawn through the same request pipeline as an ordinary retrieval, just
addressed to the buffer instead of Pickup. The turtle pulls from the buffer, crafts, and
drops results back into it; the controller then moves the output to its destination.

**One job runs at a time.** Additional jobs queue, because there is one buffer and one
turtle.

Track jobs with `F2`: `Up`/`Down` selects, `Enter` confirms, `R` retries, `C` cancels, and
`F2` returns to recipe search.

> [!WARNING]
> Craft jobs are **not durable**. A controller restart clears them. Nothing is stranded,
> though — anything left in the buffer with no active job is returned to storage
> automatically.

## When a job blocks

A blocked job stops and names its cause on the Crafting page. `R` retries, `C` cancels.

| Cause | Meaning |
|---|---|
| `INSUFFICIENT_MATERIALS` | The plan cannot be satisfied from stock; the shortfall lists what is missing |
| `TURTLE_UNREACHABLE` | The turtle did not accept or did not answer — check it is running, its modem is attached and lit, and it is on the same wired network |
| `INGREDIENT_MISMATCH` | The buffer did not hold what the controller expected; the turtle refuses rather than crafting something wrong |
| `CRAFT_FAILED` | The craft call itself failed |
| `OUTPUT_MISSING` | The turtle reported success but the buffer holds no result |
| `BUFFER_NOT_EMPTY` | Items were found in the buffer with no job running, left by an interrupted job — they are returned to storage automatically and the alert clears itself |

### `TRANSFER_STALLED` is different

`TRANSFER_STALLED` is not craft-specific. It names any service that has held a transfer for
60 seconds without settling.

No service may begin planning while another has a transfer in flight, so **one wedged
service stops the whole installation** — imports and retrievals included — with "nothing
happens" as the only other symptom. The alert exists so that stall stops looking like
whichever feature you happened to be using.

Nothing intervenes automatically, because forcing a half-finished transfer from outside is
how items get lost. Restart the controller; it reconciles the journal on boot. See
[Recovery](Recovery).

## Recipe packs

The craftable catalogue comes from a generated recipe pack. A fresh installation has none
until one is generated, and the controller runs fine without it — crafting simply reports
nothing craftable.

Only `crafting_shaped` and `crafting_shapeless` recipes are imported, because those are the
only kinds a crafty turtle can perform. Recipes with NBT-bearing results, NBT-constrained
ingredients, or custom ingredient types carrying neither item nor tag are **refused rather
than approximated** — a refused recipe is absent, never miscrafted.

Generating a pack is a host-side task; see
[Development](Development#regenerating-the-recipe-pack).

> [!CAUTION]
> A recipe pack is a snapshot taken when it was exported. Changing a mod, a config flag, or
> a KubeJS script makes it wrong with no indication, and nothing currently detects this.
> Regenerate the pack after changing the modpack.

## See also

- [Hardware Setup](Hardware-Setup#crafting-topology) — the buffer-above-turtle build
- [First-Run Setup](First-Run-Setup) — binding the buffer and turtle
- [Keybindings](Keybindings#crafting-page) — the full control set
- [Troubleshooting](Troubleshooting) — when crafting is unavailable or stuck
