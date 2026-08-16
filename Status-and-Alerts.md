# Status and Alerts

What the system state in the header means, what each node's state means, and what the alerts
on page `4` are telling you.

## System lifecycle

The controller reports one overall state, derived fresh from current conditions.

| State | Meaning |
|---|---|
| `READY` | Every required inventory is healthy and the initial index is complete |
| `INDEXING` | The initial live inventory index is still being built |
| `DEGRADED` | Search and status stay usable, but inventory movement waits while a configured node or required I/O inventory is unhealthy |
| `PAUSED` | Scans and the UI stay available; automated movement is stopped by the operator (`P`) |
| `SETUP_REQUIRED` | Configuration is absent, invalid for this computer, or not yet committed |
| `ERROR` | Persistence or another critical boundary failed; input stays available where it is safe |
| `RECOVERING` | Reserved. Recovery currently runs as a background worker rather than replacing the whole UI, so this state is not reached in normal operation. |

### Precedence

The state is derived in a fixed order, and the first condition that matches wins:

1. `ERROR` — a persistence or journal error exists
2. `SETUP_REQUIRED` — no valid configuration
3. `RECOVERING`
4. `PAUSED` — the operator pressed `P`
5. `INDEXING` — the initial index is incomplete
6. `DEGRADED` — any of: no healthy storage, Drop-off unavailable, Pickup unavailable, or one or more storage nodes unhealthy
7. `READY`

This matters when diagnosing: a paused controller with an offline node reports `PAUSED`, not
`DEGRADED`, because pause is checked first. Resume, and the `DEGRADED` underneath becomes
visible.

`DEGRADED` names its reasons — "Drop-off unavailable", "2 storage node(s) unhealthy" — so
the header tells you which condition to chase.

> [!IMPORTANT]
> `READY` means the index is complete **and** settled, not merely that it was complete once.

## Storage node states

The Nodes page (`2`) shows each bound node's own state.

| State | Meaning |
|---|---|
| `DISCOVERED` | Seen on the network, not yet scanned |
| `SCANNING` | Being read right now |
| `READY` | Scanned and current |
| `STALE` | Its snapshot is older than the refresh interval |
| `OFFLINE` | Not reachable — modem, cable, interface, or chunk loading |
| `ERROR` | A peripheral call against it failed |
| `DISABLED` | Configured but deliberately not in use |

> [!NOTE]
> Transfers wait for **every** configured storage node, so pooled totals never silently omit
> inventory. One offline node blocks movement while leaving search available.

## Request and import states

Retrievals on the Requests page (`3`) and background imports walk similar paths.

**Requests:** `DRAFT` → `QUEUED` → `PLANNING` → `TRANSFERRING` → `VERIFYING` → `COMPLETE`,
with `BLOCKED`, `PARTIAL`, `FAILED`, and `CANCELLED` as off-ramps. A `BLOCKED`, `PARTIAL`, or
`FAILED` request can return to `PLANNING` on retry (`R`).

**Imports:** `PENDING` → `PLANNING` → `TRANSFERRING` → `VERIFYING` → `COMPLETE`, with the
same off-ramps.

## Craft job states

`QUEUED` → `PLANNING` → `STAGING` → `CRAFTING` → `COLLECTING`, looping back to `PLANNING` for
each further step, reaching `DELIVERING` only after the last step, then `COMPLETE`.

`CONFIRMING` exists because planning is deferred until a job activates: a job queued behind
others can resolve to materially different work than you approved, so it asks again rather
than running that silently.

## Alerts

Press `4` for Alerts. Each alert has a severity, and the list sorts by severity.

| Severity | Meaning |
|---|---|
| `critical` | Automation is blocked or something needs proof it cannot supply |
| `warning` | Something needs attention but work continues or is preserved |
| `info` | Informational |

`A` dismisses the selected alert. Alerts that describe a live condition come back until the
condition is resolved.

### The catalogue

| Alert | Severity | Meaning |
|---|---|---|
| `update_available` | info | A newer release exists. `A` arms the update; `A` again confirms. |
| `config_recovery` | warning | Configuration needs review after being recovered |
| `alias_recovery` | warning | Item aliases could not be recovered and were reset |
| `identity_mismatch` | critical | The stored configuration belongs to a different computer |
| `journal_recovery` | varies | An unfinished transfer is being reconciled, or cannot be |
| `setup_save` | warning / critical | Setup could not be saved, or saved with a topology warning |
| `transfer_stalled:<service>` | critical | A transfer has not settled for 60 seconds; nothing else can start |
| `import_blocked:<item>` | warning | An item type cannot currently be placed |
| `import_failed:<item>` | critical | An import failed outright |
| `import_reconciliation:<id>` | warning / critical | An import's measured delta did not match expectation |
| `import_overdelivery:<id>` | critical | More arrived than was planned |
| `request_blocked:<id>` | warning | A retrieval cannot currently proceed |
| `request_failed:<id>` | critical | A retrieval failed outright |
| `request_reconciliation:<id>` | warning / critical | A retrieval's measured delta did not match expectation |
| `request_overdelivery:<id>` | critical | More was delivered than requested |
| `recovery_overdelivery:<id>` | critical | Recovery measured more movement than the journal describes |
| `journal_retire:<id>` | warning | A completed journal could not be retired |
| `craft_blocked:<job>` | warning | A craft job stopped; the alert names the cause |
| `craft_buffer_stranded` | warning | Items sat in the buffer with no active job. They are returned to storage automatically and this clears itself. |

Alerts keyed by item, request, job, or service append that identifier, so two blocked
retrievals produce two distinct alerts rather than overwriting one another.

> [!WARNING]
> `transfer_stalled` is the one to act on immediately. No service may plan while another has
> a transfer in flight, so one wedged service stops **the whole installation** — imports and
> retrievals included. See [Recovery](Recovery) and
> [Troubleshooting](Troubleshooting#nothing-is-moving-at-all).

## The status monitor

The optional wall monitor is **output-only**: it renders its own layout, auto-detects its
size tier, and shows the stored-item total in large block digits readable across a base. It
has no controls — every interaction happens at the terminal.

<div align="center">
<img src="https://raw.githubusercontent.com/pellux-network/InvOS/main/docs/assets/screenshots/08-monitor.png" width="520" alt="Wall-mounted status monitor">
</div>

## See also

- [Troubleshooting](Troubleshooting) — symptom-first diagnosis
- [Recovery](Recovery) — resolving blocked and unprovable states
- [Daily Use](Daily-Use#when-invos-actually-scans) — why a node might be `STALE`
