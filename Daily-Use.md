# Daily Use

Depositing, searching, and retrieving — and how InvOS decides when to look at your
inventories.

## Depositing

Put items in **Drop-off**. InvOS imports them into healthy storage nodes in priority order,
lowest number first. Anything already sitting in storage when you commission the system is
indexed automatically.

You do not need to sort, stack, or organize anything. Mixed drop-offs are normal.

### How importing is batched

Each import cycle scans storage, issues every planned move, then rescans to measure what
actually landed. Because a cycle's cost is mostly fixed regardless of how much it carries,
one cycle drains several Drop-off slots at once.

Two limits bound a batch:

| Limit | Default | What it caps |
|---|---|---|
| `slot_batch_limit` | 8 | How many Drop-off slots join one cycle |
| `batch_limit` | 16 | The total moves issued in one cycle |

Every item type in a batch is still measured separately against its own before-and-after
storage total, so a batch spanning many types is proven exactly as rigorously as a single
type would be.

> [!NOTE]
> These are build-time defaults in `controller/storage/main.lua`, not settings exposed in
> the setup wizard. Changing them means changing the environment table the application is
> built with.

## Searching

Press `1` for **Search** and type any part of an item name. Results filter live while
background scans continue, so the list stays current as stock changes.

Sorting cycles with `F3`:

1. Most requested *(default)*
2. Name
3. Stock
4. Recently requested

Search matches on tokenized names with abbreviation and fuzzy matching, so partial and
out-of-order fragments generally find what you mean.

## Retrieving

Select an item and press `Enter` — or press `Tab` to complete the highlighted item and open
its prompt in one step. If the item has distinct NBT variants, an exact variant picker
appears first; choose the one you want with `Up`/`Down` and `Enter`.

At the quantity prompt:

| Key | Request |
|---|---|
| `Enter` | One |
| `S` | A full stack |
| `A` | Everything available |
| `0`–`9` then `Enter` | An exact typed quantity |
| `C` | Plan a craft for whatever storage cannot fill *(crafting only)* |

Retrieved items land in **Pickup**. Track outstanding retrievals on the Requests page (`3`),
where `R` retries and `C` cancels the selected request.

## NBT variants

Item identity is the namespaced item ID plus the CC:Tweaked NBT hash. Distinct variants are
never merged, so an enchanted pickaxe and a plain one are separate entries with separate
stock counts, and you retrieve exactly the one you asked for.

## When InvOS actually scans

A node is rescanned only when there is a reason:

- It has been **explicitly requested** — a peripheral reattaching, or a planning or
  verification gate demanding fresh truth.
- It has **never been scanned**, including a node just knocked offline.
- Its last scan is **older than the scan refresh interval** (2 seconds by default).

An idle controller with fresh snapshots does no scan work at all.

> [!IMPORTANT]
> Nothing pushes a physical-arrival event when an item lands in Drop-off. A rescan is the
> only way the controller finds out. That makes the scan refresh interval the upper bound
> on how long a fresh deposit sits unnoticed before an import even starts — normally up to
> about two seconds.

`READY` means the index is both complete **and** settled, not merely that it was complete
once.

## Pausing

Press `P` anywhere outside a text box to pause or resume automation. While `PAUSED`, scans
and the UI stay available but no items move. Pause before maintenance, and before a manual
upgrade.

`P` is not available inside the Search or Crafting search boxes, in the setup wizard, or
while a recovery release is armed — in those contexts the key means something else.

## Things to avoid

> [!WARNING]
> **Avoid manually moving items in storage while a transfer is verifying.** The controller
> treats a complete live scan as truth. If an unrelated change makes a measured delta
> ambiguous, it waits rather than guessing — which is correct, but it means your manual
> shuffle can block automation until it is resolved.

Emptying Drop-off by hand mid-import is safe: a change observed before any inventory call
has been issued is not ambiguous, because nothing was sent. The import abandons that attempt
and rediscovers what Drop-off holds on the next tick.

## See also

- [Keybindings](Keybindings) — every control, including the ones this page skips
- [Crafting](Crafting) — making what you do not have
- [Status and Alerts](Status-and-Alerts) — what the state in the header means
- [Troubleshooting](Troubleshooting) — when a deposit or retrieval does not complete
