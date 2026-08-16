# Recovery

Deliberate recovery procedures: journals, backups, and restoring a broken configuration. For
symptom-first diagnosis, start at [Troubleshooting](Troubleshooting).

## The principle

InvOS journals transfer intent **before** the inventory call that makes it real, and
reconciles from **measured storage deltas** rather than from what a call claimed it did. A
`pushItems` return value is diagnostic only; it never overrides measured storage truth.

That is why recovery sometimes blocks rather than proceeding: the system will not assert
something it cannot prove from a complete scan.

## Full inventory

Empty or expand the named Drop-off, Pickup, or storage node. The alert stays active while
blocked work is preserved.

Most blocked work resumes on its own once the inventory generation changes or a retry backoff
expires. Two cases deliberately do **not** auto-retry:

| Case | Meaning |
|---|---|
| `SHORT_TRANSFER` | Storage accepted nothing |
| `PICKUP_FULL` | Pickup accepted nothing |

Both wait for an explicit operator retry (`R` on the Requests page), or for a controller
restart, which clears in-flight import and request state without touching storage.

> [!IMPORTANT]
> A move that measured zero must never be replayed automatically. A background scan
> completing elsewhere is not evidence that the relevant inventory changed, so an automatic
> retry could duplicate a transfer that actually succeeded.

## Offline node

Check, in order: the wired modem's indicator, the networking cable, the inventory interface,
and chunk loading.

Reattaching schedules an immediate targeted scan — no restart needed. Search stays available
in `DEGRADED`, but transfers wait for **every** configured storage node so pooled totals never
silently omit inventory.

## Ambiguous journal

After a restart, the controller reconciles any unfinished call from the saved exact-identity
total across the recorded storage-node scope. Never from remembered Pickup or Drop-off
contents, never from a compacted slot, and never by repeating the call.

**If every recorded node is healthy**, recovery completes from the measured delta and retires
the journal automatically. Nothing is required of you.

**If the delta is impossible or unprovable**, the UI stays responsive but inventory
automation blocks behind a critical alert.

### Resolving a blocked journal

1. **Restore every recorded storage node.** Bring back anything offline, and reload chunks.
   This is the fix in the overwhelming majority of cases.
2. **Review concurrent manual changes.** If someone moved items in storage by hand during the
   interrupted transfer, the delta may no longer be provable.

> [!CAUTION]
> Do **not** delete the journal, and do **not** repeat the request. The journal is the only
> record of what was in flight. Deleting it discards the evidence reconciliation needs;
> repeating the request risks moving the items twice.

### Explicit release

If restoring nodes does not clear the block, an operator can release it explicitly from the
Alerts page.

1. Open Alerts (`4`) and select the recovery alert.
2. Arm the release. Once armed, **every** key either confirms, re-arms, or cancels — no key
   falls through to ordinary navigation.
3. `Enter` confirms. `A` re-arms. Any other key cancels.

Releasing retires the unprovable journal, logs a warning naming the release, and lets
automation resume.

> [!WARNING]
> Releasing means **giving up proof** of what the interrupted transfer moved. Compare storage
> totals against what you expect before doing this. It is a last resort, not a routine
> unblock.

### What is not ambiguous

A Drop-off change noticed *before* any inventory call was issued is not ambiguous, because
nothing was sent. The import simply abandons that attempt and rediscovers what Drop-off holds
on the next tick. You will not see a recovery alert for this.

## Corrupted configuration

The store retains one previous validated configuration. If neither copy is valid, the
controller enters setup.

Recover either from a configuration-only floppy backup, or by reassigning inventories by hand
through the setup wizard.

> [!CAUTION]
> Never copy a configuration from another controller without reviewing and committing it.
> Installation identity is the controller's own numeric computer ID and is recaptured during
> recovery — a foreign configuration raises `identity_mismatch`.

Recovery **never enables automation automatically**. You review every discovered binding, run
validation, and explicitly save.

## Failed metadata

Display names and stack sizes enrich gradually in the background and are a re-learnable
cache. A failed `getItemDetail` call does not stop scanning or input.

Restore the peripheral connection and let the next enrichment pass retry. Nothing needs
recovering — learned metadata is never authoritative for stock.

## Floppy backup

Insert a writable floppy in a connected disk drive and use the backup action.

### What a backup contains

**Only** validated configuration and item aliases.

It does **not** contain program files, inventory counts, derived indexes, request history,
transfer journals, or snapshots. The scanned index is derived state and is never persisted as
authoritative stock truth, so there is nothing there worth backing up.

### Restoring

1. On a fresh installation, choose recovery in setup.
2. Review every discovered binding.
3. Run validation.
4. Explicitly save.

Recovery never enables automation on your behalf.

## What survives an update

Every install, update, and reinstall preserves `storage/data/` exactly — configuration,
aliases, learned metadata, and any active journal. That directory is deliberately absent from
both deployment manifests, so the installer never writes to it.

> [!CAUTION]
> Never move inventory snapshots or transfer journals between computers. A journal describes
> what one controller was doing to one set of nodes; it cannot be reconciled anywhere else.

## See also

- [Troubleshooting](Troubleshooting) — symptom-first diagnosis
- [Status and Alerts](Status-and-Alerts) — the alert catalogue
- [Installation](Installation#rollback) — rolling back a release
