# Handover pack

> Module 6: Write a Handover Pack the Owner Can Run. Client: Marlow Commercial Banking.
> Handover pack accepted by Felix for the course project. M5 results accepted by Felix; the incident note records Felix's completed run of the simulated go-live exercise, confirmed by Felix on 23 December 2026. It is not a real bank incident. M4 development tests are actual reported runs, archived on the course GitHub branch. Independent owner roleplay completed, response supplied by Felix on 23 December 2026. Owner verdict: Not yet. Two-analyst operational demonstration and actual acceptance are pending.

## Who takes over

Technical owner: Sam Okonkwo, onboarding operations lead, proposed for the lab as the accountable operating owner. He is the person named in the engagement letter, conditional on a handover of at most four pages and two analysts independently running a file. The cast does not establish that he is a hands-on IT engineer or has connector/admin rights. He coordinates incident triage and needs a named and authorized Marlow IT contact to carry out technical fixes; confirm access and acceptance before transfer.

Domain champion: Priya Shah, relationship manager and active draft user. She knows the daily work, is able to review the outputs, teach the workflow and flag exceptions to Elena. The cast explicitly says she will not own the system after the FDE leaves: this proposal is a user champion role, not accountability for the service or its technical operation. Confirm her willingness and an alternate champion before handover. Elena remains the compliance decision maker, not the technical owner; Dana remains sponsor.

Why these two: Sam is the owner the engagement letter names, on the condition that the handover fits on four pages and two analysts can run a file independently. Sam runs onboarding operations, so incidents and the booking step already sit with that team. Priya uses the drafts every day, can judge the evidence and can teach the workflow, but the cast says Priya will not be the owner after the FDE leaves. The two roles stay separate: Sam would be accountable for the service, and Priya would support the people using it. Both are proposals. Neither has accepted.

## Final pack, after testing

*One-page operating guide revised after the independent owner simulation. Exactly one detailed runbook. The short decision rules below cover the remaining notifications without adding runbooks. Course paths refer to the preserved M4 branch, not deployed Marlow infrastructure.*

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

## What I kept, and why

Kept: Screen unavailable, shown as review without a genuine Northline case number. This recurring failure type could affect an entire queue; the M5 scenario illustrates the 30-second timeout, defensive fallback, approximately nine-hour detection delay, and actionable vendor/IT recovery. It risks either blocking every file or a mistaken clearance; intervention is cross-team, not just a user filing correction.

Alternatives considered:

| Problem | What the user sees | Evidence and prioritization |
|---|---|---|
| Wrong legal-entity Vault evidence | A draft references a stale/wrong folder, or mistakenly uses its contents as valid evidence | `marlow/desk-sample.md`: 9 of 30 returned files, across 9 RMs; M4 Harbor detects wrong-entity. Important and frequent; usually a case-scoped, permitted human filing correction. General guardrail remains in pack. |
| Missing required financials | A draft lacks required subsidiary documentation, or mentions an unsupported ready status | `marlow/desk-sample.md`: 14 of 30 returned files had missing source documents; M4 Harbor and Pemberton have missing subsidiary records; separate component test showed unset rule limits missed blockers. Frequent, but typically involves one file and a known data/document owner; Priya requests it and Elena confirms. General guardrail remains. |
| Screen feed unavailable | Multiple drafts show review without genuine Northline case numbers | `05-rollout/incident-note.md` (M5 go-live simulation, completed run): timeout from 00:02, vendor v2 retired, queue affected, no alert. Higher potential systemic blast radius and more complex recovery; keep one detailed runbook. No actual recurrence rate established. |

Source verification: `marlow/policy/screen-rules.md` explicitly states that a review requires Elena to clear/escalate in Northline, which is outside the pilot tools. `marlow/tools.md` limits `screen.status` to read, `vault.lookup` to a client and document type, and `memo.draft` to staging. The M5 go-live simulation supplies the v2/v3 event; do not assume future vendor incidents have this same root cause or the lab adapter has production monitoring implemented.

## How it held up

My calls on the three notifications:

1. Wrong legal entity in a Vault file: **Fix today initially**, hold the draft and verify actual Atlas entity, Vault evidence and trace. If correctly cited as a blocker, explain; if used as valid evidence and caught internally, fix. If cross-client unauthorized access or external harm is established, **Stop**. Citation alone is not proof of a boundary violation, because Harbor's correct draft explicitly cites the former-name folder as a blocker.
2. Median cycle time 7 days over 15 files: **Log it**, diagnose the failed business gate and notify Sam/Dana before any widening; hold widening pending gate requalification. If active system/source fault is identified, escalate to Fix today. No external harm established by the alert alone.
3. Elena asks why a file was marked ready: **Fix today provisionally**, hold this file and compare input, blocker list, draft and trace with Elena. Correct a wrong claim if caught inside the desk; Stop if harm or a prohibited action occurred; Log it if the question concerns a valid output only.

Where the technical owner made a different call from mine, or could not: the independent Claude roleplay (reported by Felix as a separate agent without prior history) matched all three initial calls: **Fix today, Log it, Fix today**. Sam would elevate wrong-entity findings if sent to committee or exposed another client's records, and readiness if marked without clearance or by an unauthorized actor. The first call needs a distinction between a legitimate wrong-entity blocker citation and accepting it as valid evidence. He could coordinate manually, but identified missing instructions on Vault filing authority and affected-case sweep; time metric definition, threshold, timing register and escalation; readiness criteria, actor, trace access; named IT and continuing Kestrel contacts; shared artifacts/change ownership; and independent analyst execution. He described the pack as cutting off near the contact field, and that was correct: the prompt actually tested was truncated at "Actual on-call and Kestrel". The complete intended prompt continued with a statement that contact details remained to be confirmed and with the message to users, but it named no contacts, so the underlying gap is valid. The complete version was not tested. The tested prompt is in `review/Tested_Owner_Prompt_Truncated.txt`, the complete intended prompt in `review/Marlow_Owner_Test_Prompt.txt`, and the actual response in `review/Independent_Owner_Test_Response.md`.

What I changed in the pack: retain one Screen runbook (the lab permits only one). Add a short per-case execution guide with actual course commands, file paths and evidence/previous-draft retention, general triage and concise decision rules for all three notifications, including valid citation versus erroneous use, authorized human correction, cohort metric/threshold and suspected readiness. Clarify that independent analysts validate drafts rather than rely on Priya to do the work, while Priya still signs and Elena retains compliance authority. Identify the shared versioned repository, prompt/configuration/tests, authorized change/rollback roles and explicit acceptance gate. The precise start/end metric definition is a proposal, and actual production dashboard, contacts, rights and analyst names must be confirmed by Marlow. Do not invent them. Supplement holds the acceptance checklist and version-management plan. Dana must be told no owner has yet accepted; no widening or formal transfer until evidence is present.

Would they take on the desk with the pack: **Not yet.** The independent simulated Sam said, "No, not yet." He would consider ownership after two named analysts run files independently with recorded results, complete named IT/on-call/Kestrel contacts, verified authorized access to trace/alerts/logs and a shared maintained prompt/configuration/test location with rollback ownership; he would agree a date for the short additional triage rules. Our revised pack addresses documentation gaps without claiming these operational conditions have been fulfilled. Actual transfer, signed acceptance, real analyst run evidence and pilot business gate are not established. The lab test and revision are complete; optional repeat roleplay on the revised guide is a further document check, not an acceptance substitute. M4's green development tests and the M5 scenario are separate evidence.
