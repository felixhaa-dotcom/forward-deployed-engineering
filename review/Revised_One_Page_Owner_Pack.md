# Marlow committee pack: one-page owner guide (revised after independent test)

### Who does what

**Sam:** first call, trace, KPIs, access and incidents. Authorized Marlow IT fixes connections. **Analysts:** independently run and validate drafts; Priya coaches and signs, never delegates signature. **Elena:** screening clearance and compliance. **Dana:** funding/widening. **Ruth:** records minute; Sam's team books only thereafter.

**Run a file (course harness):** from the shared repo root, use `python3 04-build/harness/run.py harbor` (or approved case `pemberton` / `copperline`). Archive previous staging draft before rerun; check `Memo/<client>/draft/memo.md`, `04-build/trace.jsonl` and `04-build/runs/`. Verify Atlas entity, Ledger, Vault paths, exact Screen, related-party disclosure, blockers and permitted calls; record case/run ID, outcome and reviewer. Priya signs separately. No automatic clear, submit or book. Run `python3 04-build/evals/run_evals.py` after authorized changes; retain evidence. Use approved Marlow environment/access for actual files.

**Readiness and triage:** ready for human sign-off only with verified required documents/waiver, exact clear Screen, complete related-party disclosure, no unresolved blocker. Priya signs; Elena reviews. Stop on unauthorized readiness/access or unsafe output reaching committee/customer; suspend, revert and escalate to Sam, Elena, Dana and Kestrel. Fix today for wrong/down before harm; Log it for informational issues.

- **Wrong entity:** hold; compare Atlas entity/waiver with Vault path, trace and other affected drafts. A citation as blocker is valid. Priya arranges authorized human filing correction; IT fixes lookup if needed; Elena verifies; rerun affected files.
- **Cycle time:** request receipt to committee-ready human-reviewed pack (proposed definition, agree with Dana). Log case dates in shared reporting register (location to confirm). Median >5 days on latest 15 consecutive files or scoped returns >0: Log it, inspect delays, inform Dana, hold funding/widening; active outage = Fix today.
- **Disputed readiness:** hold; inspect exact clearance, blockers, sources, signature and trace with Elena; correct/retire wrong draft and retest. Legitimate query = Log it.

### Runbook: Screen says review with no Northline case number

**Symptom:** missing genuine case ID or slow/empty Screen. **Confirm:** trace status, timestamp, 30,000 ms timeout; compare Northline via Elena. **Usual cause:** missed v2-to-v3 feed change in M5 scenario; verify.

**Steps:** hold/manual Elena check; identify affected IDs; authorized IT restores approved connection; test known case against Elena's status; rerun all affected files, retain old drafts, validate independently; genuine reviews remain review.

**Stop and call:** use triage above; maintain manual hold on failed recovery. **Who:** Sam, IT, Elena, analyst. **Tell users:** "Screen unavailable. Use Elena's manual verification; hold unverified files. Next update in 30 minutes."

**Transfer gate:** Sam confirms named IT engineer, on-call/Kestrel contacts, shared Marlow versioned prompt/config/tests, authorized maintainer/rollback and working trace/alert access. Record two named analysts each running a file without Priya/FDE assistance. These are open, not supplied facts. Do not transfer or widen; inform Dana.

