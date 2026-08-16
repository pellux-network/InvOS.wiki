# First-Run Setup

The setup wizard binds physical peripherals to roles. It runs automatically on first boot,
and you can reopen it any time from the Setup page.

> [!IMPORTANT]
> Setup is **read-only until the final save**. Discovery and validation move no items and
> commit nothing. Until you save on the last step, the installation is unchanged.

## Opening the wizard

On first boot it opens by itself, because no valid configuration exists.

Afterwards, press `5` to reach the **Setup** page, then `Enter` to open the full wizard.

## The ten steps

The wizard header shows your position as `n / 10`.

| # | Step | What it does |
|---|---|---|
| 1 | **Discover inventories** | Read-only discovery of the wired inventories on the network. |
| 2 | **Assign Drop-off** | The inventory players deposit into, for importing. |
| 3 | **Assign Pickup** | The inventory retrievals are delivered to, for collecting. |
| 4 | **Storage nodes** | Toggle which inventories pool together as storage. |
| 5 | **Craft buffer** *(optional)* | The chest directly beneath the crafting turtle. Not Pickup. |
| 6 | **Crafting turtle** *(optional)* | The turtle itself, not a chest. |
| 7 | **Main monitor** *(optional)* | The large status monitor. Skip to auto-detect. |
| 8 | **Crafting monitor** *(optional)* | The small monitor showing craft progress. Not a chest. |
| 9 | **Validate layout** | Read-only validation. Moves no items. |
| 10 | **Review and enable** | Save the configuration and start. |

Steps 5 through 8 are optional. Leave the buffer and turtle unbound and crafting is never
constructed — every other behavior is identical. Skip the main monitor and InvOS
auto-detects one if it is present.

## Wizard controls

| Key | Action |
|---|---|
| `Up` / `Down` | Move the selection |
| `Enter` | Choose the highlighted option |
| `Right` | Go to the next step |
| `Left` or `Backspace` | Go to the previous step |
| `R` | Rename the selected storage node *(step 4 only)* |
| `F10` | Cancel setup and return to the Setup page |

While renaming a node: `Enter` saves, `Backspace` deletes a character, `Delete` clears the
field, and `Left` or `F10` cancels the rename.

> [!NOTE]
> `Escape` is not captured, because Minecraft uses it to close the computer screen. Use
> `F10` to back out instead.

## Storage node priority

On step 4, each storage node carries a priority number.

**Lower numbers receive imports first.** Give the containers you want filled first — the
nearest, largest, or most convenient — the lowest numbers. Retrieval draws from wherever
stock actually is and is not affected by priority.

Give each node a recognizable label with `R`. Node labels appear on the Nodes page and in
alerts, so "Main Bank 1" is considerably more useful than a raw peripheral name when
something goes wrong at 2am.

## Validation

Step 9 checks:

- Peripheral availability — is each bound peripheral actually present?
- Required wired-inventory methods — does it behave like an inventory?
- Role collisions — is one container serving two roles?
- Duplicate storage interfaces — is one container bound twice?

It **moves no items**. Validation cannot detect chunk-loading problems or miswired cable;
see [Hardware Setup](Hardware-Setup).

Fix anything it reports before saving. A validation warning saved anyway becomes a runtime
alert.

## Saving

Step 10 commits the configuration. On save, InvOS:

1. Captures this controller's numeric computer ID as the installation identity.
2. Begins indexing immediately — no reboot required.
3. Starts importing anything already sitting in Drop-off.

Indexing an existing store takes a moment; the system reports `INDEXING` until the initial
index is complete, then `READY`.

> [!NOTE]
> The captured computer ID is why a configuration cannot simply be copied to another
> controller. See [Recovery](Recovery#corrupted-configuration).

## Changing configuration later

Reopen the wizard from `5 SETUP` at any time. The same read-only-until-save rule applies, so
you can walk through and review bindings without risk.

Adding a storage node indexes it on the next scan. Removing one takes its stock out of
pooled totals — move the items first, since InvOS will not empty a node you are unbinding.

## See also

- [Hardware Setup](Hardware-Setup) — the physical build the wizard binds to
- [Daily Use](Daily-Use) — what happens once you save
- [Status and Alerts](Status-and-Alerts) — what `INDEXING` and `READY` mean
