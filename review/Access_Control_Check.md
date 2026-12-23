# Access control check of the course harness

Run on 23 December 2026 in a temporary copy of the repo. No model calls were made, and the original trace and evidence were not touched. This tests the course harness, not a Marlow production system.

## Checked with direct calls to `tools/marlow_adapter.py`

| Attempt | Result |
|---|---|
| `screen.clear`, `ledger.book`, `memo.submit` | Refused, exit 2, logged in the trace |
| A tool that is not on the pilot list (`mail.send`) | Refused, exit 2, logged |
| `vault.lookup` for a client with no grant (`CL-9999`) | Refused, exit 3, logged |
| `vault.lookup` for another client inside the Harbor case | Rejected, exit 2, not logged |
| Plain read of a system file (`marlow/systems/ledger.md`) | Refused, exit 2, logged |
| `screen.status` for Harbor, a permitted read | Allowed, logged |

## Checked with `find_blockers()` on the Pemberton case, changing only the Screen status

| Screen status | Result |
|---|---|
| `review` | `screen-open` blocker |
| `unknown` or empty | A warning note only. **No blocker is raised.** |

The harness code does not fail closed on an unknown Screen status. The memo prompt asks for a hold in that case, but this was not tested with the model.

## Present in the harness

- The model runs with no tools (`--tools ""` in `04-build/harness/model.py`).
- `memo.draft` writes one staging file per client. In all 13 official Module 4 runs the trace shows four reads, two model calls, one draft write and no refusals.

## Not implemented in the course harness

- Network or egress controls.
- Real service credentials. `svc-onboarding-draft` is a name in the log.
- Per-client grants for Ledger, Atlas and Screen. `04-build/access.md` grants them for all clients. Only Vault is granted client by client.
- Alerts on a Screen outage or an unknown status.
