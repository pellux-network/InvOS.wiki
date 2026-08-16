# Installation

Installing, updating, and rolling back InvOS on the controller computer and the crafting
turtle. Wire the network first — see [Hardware Setup](Hardware-Setup).

## Requirements

- An **advanced computer** for the controller. The UI uses color and the full keyboard.
- **Wired modems** and networking cable. Wireless modems do not work; see
  [Hardware Setup](Hardware-Setup).
- `http` enabled in the server's ComputerCraft config, for the network installer. Without
  it, use [Manual install](#manual-install) instead.
- For a modded recipe pack, raise `computer_space_limit` in
  `world/serverconfig/computercraft-server.toml`. It defaults to 1,000,000 bytes, and a
  full modded pack is several megabytes.

## Network install

On the computer:

```
wget run https://raw.githubusercontent.com/pellux-network/InvOS/main/install.lua
```

Run the **exact same command** on the crafting turtle if you are using one. The installer
detects which device it is running on by checking for the `turtle` global, and fetches that
device's own tree.

The bootstrap script is fetched from `main`, but the tree it installs comes from the
**latest published release**, not from the tip of `main`.

### Installer subcommands

| Command | Effect |
|---|---|
| `install.lua` | Install the latest release |
| `install.lua update` | Update an existing installation to the latest release |
| `install.lua reinstall` | Force a full reinstall |
| `install.lua install v1.2.3` | Install a specific tag |
| `install.lua install v1.2.3 http://host` | Fetch from an alternative host |

Pass a subcommand through `wget run` by appending it:

```
wget run https://raw.githubusercontent.com/pellux-network/InvOS/main/install.lua update
```

> [!IMPORTANT]
> The installer never touches `storage/data/`. That path is deliberately absent from both
> deployment manifests, so configuration, aliases, learned metadata, and any active journal
> survive every install, update, and reinstall.

## Manual install

Use this when `http` is disabled.

1. Shut down the target computer.
2. Confirm its numeric computer ID and label.
3. Copy only the files listed in
   [`controller/storage/deployment_manifest.lua`](https://github.com/pellux-network/InvOS/blob/main/controller/storage/deployment_manifest.lua),
   preserving paths relative to `controller/`.
4. For the turtle, copy the files listed in its own
   [`turtle/deployment_manifest.lua`](https://github.com/pellux-network/InvOS/blob/main/turtle/deployment_manifest.lua)
   instead, preserving paths relative to `turtle/`. The two trees never share files.
5. Do **not** copy tests, docs, Git metadata, development helpers, or any `storage/data`
   directory.
6. Boot the computer. Root `startup.lua` launches `/storage/main.lua` automatically.

> [!WARNING]
> Never deploy controller files to the turtle or turtle files to the controller. They are
> two separate computers with two separate manifests, and both manifests define a module
> named `deployment_manifest`.

## First boot

Either install path ends the same way. On first boot the controller plays a brief animated
wordmark, then opens the full-screen setup wizard because no configuration exists yet.

Setup is **read-only until the final save**. Nothing is committed, and no items move, until
you explicitly save on the last step. Continue in [First-Run Setup](First-Run-Setup).

## Updating

### From inside the app

When a newer release is published, an `update_available` alert appears on the Alerts page.

1. Press `4` to open Alerts.
2. Select the `update_available` alert.
3. Press `A` to **arm** the confirmation — this does not dismiss the alert.
4. Press `A` again to confirm and start the update.

This updates the controller and, if it is reachable, the crafting turtle, then reboots
automatically. If the turtle cannot be reached after you confirm, `A` proceeds with the
controller only and any other key cancels.

### From outside the app

```
wget run https://raw.githubusercontent.com/pellux-network/InvOS/main/install.lua update
```

Both routes preserve `storage/data/` exactly.

## Manual upgrade

For a hand-managed installation:

1. Pause automation with `P` and wait until nothing is `TRANSFERRING` or `VERIFYING`.
2. Make a configuration and alias floppy backup — see [Recovery](Recovery#floppy-backup).
3. Shut down the controller.
4. Replace only manifest-listed runtime files. Leave `storage/data/` in place.
5. Boot, confirm the installation identity, and verify the system reaches `READY` before
   resuming normal use.

## Rollback

Restore the previous runtime files while leaving local data in place.

> [!CAUTION]
> Never move inventory snapshots or transfer journals between computers. A journal records
> what one specific controller was doing to one specific set of nodes; replaying it
> elsewhere cannot be reconciled against measured storage.

## See also

- [Hardware Setup](Hardware-Setup) — wire the network before installing
- [First-Run Setup](First-Run-Setup) — the setup wizard
- [Recovery](Recovery) — backups and restoring a broken configuration
