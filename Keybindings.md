# Keybindings

Every control on every screen. Press `F1` in the application for the same information
filtered to the screen you are on.

> [!TIP]
> The in-app `F1` modal and the footer hints are generated from the same source as the
> controls themselves, so they never drift from what a keypress actually does. When this
> page and the application disagree, the application is right — please
> [open an issue](https://github.com/pellux-network/InvOS/issues).

## Pages

| Key | Page |
|---|---|
| `1` | Search |
| `2` | Nodes |
| `3` | Requests |
| `4` | Alerts |
| `5` | Setup |
| `6` | Crafting *(only when a turtle and buffer are bound)* |

## Global controls

| Key | Action | Available |
|---|---|---|
| `1`–`6` | Switch pages | Everywhere **except** the quantity, variant, and craft-quantity prompts, the setup wizard, the help modal, and while a recovery release is armed |
| `F1` | Open or close the help modal | Everywhere except inside the help modal itself and while a recovery release is armed |
| `F10` | Back one level | Only where a level exists to pop |
| `P` | Pause or resume automation | Everywhere except the Search and Crafting search boxes, the craft plan review, the setup wizard, the help modal, and while a recovery release is armed |

> [!IMPORTANT]
> `F10` pops exactly **one** level and is a no-op where there is nothing to pop. At a root —
> any plain page, or the Search and Crafting search boxes — it does nothing. Pressing `1` is
> the way back to Search.

`F10` pops from: the quantity prompt, the variant picker, the craft quantity prompt, the
craft plan review, and the craft jobs view. The setup wizard and the rename field have their
own `F10` behavior, listed below.

## Search page

| Key | Action |
|---|---|
| Type | Filter results live |
| `Up` / `Down` | Move the selection |
| `Enter` | Open the retrieve prompt for the selected item |
| `Tab` | Complete the highlighted item and open its retrieve prompt |
| `F3` | Cycle sort: most requested (default), name, stock, recently requested |
| `Delete` | Clear the search box |
| `Backspace` | Delete the last character |

### Retrieve quantity prompt

| Key | Action |
|---|---|
| `Enter` | Request one |
| `S` | Request a full stack |
| `A` | Request everything available |
| `0`–`9` then `Enter` | Request an exact typed quantity |
| `Backspace` | Delete the last digit typed |
| `C` | Plan a craft for what storage cannot fill *(crafting only)* |
| `F10` | Cancel back to Search |

### Variant picker

Shown when the selected item has distinct NBT variants.

| Key | Action |
|---|---|
| `Up` / `Down` | Move among exact variants |
| `Enter` | Choose the highlighted variant |
| `F10` | Cancel back to Search |

## Nodes page

| Key | Action |
|---|---|
| `Up` / `Down` | Scroll the node list |

## Requests page

| Key | Action |
|---|---|
| `Up` / `Down` | Move the selection among requests |
| `R` | Retry the selected request |
| `C` | Cancel the selected request |

## Alerts page

| Key | Action |
|---|---|
| `Up` / `Down` | Move the selection among alerts |
| `A` | Dismiss the selected alert — or, on an `update_available` alert, arm the update confirmation |

### While a recovery release is armed

Releasing an unprovable recovery abandons proof of what an interrupted transfer moved, so
once armed, **every** key either confirms, re-arms, or cancels. Nothing falls through to
ordinary navigation.

| Key | Action |
|---|---|
| `Enter` | Confirm the release |
| `A` | Re-arm the confirmation |
| *any other key* | Cancel the release |

### While an update confirmation is armed

| Key | Action |
|---|---|
| `A` | Confirm and start the update |
| *any other key* | Cancel the update |

### If the turtle is unreachable after confirming

| Key | Action |
|---|---|
| `A` | Proceed, updating the controller only |
| *any other key* | Cancel the update |

> [!NOTE]
> Pressing `A` on an `update_available` alert does not dismiss it — it arms a second
> confirmation. This is the "press `A` twice" described in
> [Installation](Installation#updating).

## Setup page

| Key | Action |
|---|---|
| `Enter` | Open the full setup wizard |

### Setup wizard

| Key | Action |
|---|---|
| `Up` / `Down` | Move the selection |
| `Enter` | Choose the highlighted option |
| `Right` | Go to the next step |
| `Left` or `Backspace` | Go to the previous step |
| `R` | Rename the selected storage node *(storage nodes step only)* |
| `F10` | Cancel setup and return to the Setup page |

### Renaming a storage node

| Key | Action |
|---|---|
| Type | Enter the new name |
| `Enter` | Save the new name |
| `Backspace` | Delete the last character |
| `Delete` | Clear the text |
| `Left` or `F10` | Cancel the rename |

> [!NOTE]
> `Escape` is not captured anywhere in InvOS, because Minecraft uses it to close the
> computer screen. `F10` is the back key.

## Crafting page

Available only when a turtle and buffer are bound.

| Key | Action |
|---|---|
| Type | Filter the recipe list live |
| `Up` / `Down` | Move the selection |
| `Enter` | Open the quantity prompt for the selected recipe |
| `Tab` | Complete the highlighted recipe and open its quantity prompt |
| `F2` | View craft jobs |
| `F3` | Cycle sort: catalogue order (best match while searching), then name |
| `Delete` | Clear the recipe search box |
| `Backspace` | Delete the last character |

### Craft quantity prompt

| Key | Action |
|---|---|
| `0`–`9` | Type the quantity to craft |
| `Enter` | Plan the craft |
| `A` | Plan the maximum craftable amount |
| `Backspace` | Delete the last digit typed |
| `F10` | Back to recipe search |

### Craft plan review

| Key | Action |
|---|---|
| `Enter` | Commit the plan |
| `D` | Toggle delivery between storage and Pickup |
| `P` | Pin the highlighted tag choice |
| `Up` / `Down` | Move among chosen tags |
| `F10` | Back to the quantity prompt |

### Craft jobs

| Key | Action |
|---|---|
| `Up` / `Down` | Move the selection among craft jobs |
| `Enter` | Confirm the selected job |
| `R` | Retry the selected job |
| `C` | Cancel the selected job |
| `F2` | Return to recipe search |
| `F10` | Return to recipe search |

## Help modal

| Key | Action |
|---|---|
| `Up` / `Down` | Scroll the help screen |
| `F1` | Close |
| `F10` | Close |

## Mouse

The terminal is clickable. The navigation bar responds to clicks on every screen, and the
bar prints each page's digit precisely so the shortcut is discoverable.

The wall monitor is **output-only**. It renders a different layout from the terminal, so it
has no hit regions.

## See also

- [Daily Use](Daily-Use) — what these controls are for
- [Crafting](Crafting) — the crafting workflow in context
