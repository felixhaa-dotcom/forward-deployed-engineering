# Marlow committee pack: one-page owner guide (initial version)

> Complete intended version. The owner test used a truncated copy that ended at "Actual on-call and Kestrel": see `review/Tested_Owner_Prompt_Truncated.txt`.

## Who does what

**Sam Okonkwo, technical/operations owner:** takes first call, inspects trace and source-system connection health, owns incidents, arranges authorized IT fixes, checks regression results and records resolution. Marlow IT executes technical changes to vendor connections; named engineer, on-call contact and Sam's actual technical access must be confirmed before handover. No owner may grant themselves access. **Priya Shah, domain champion (proposed):** coaches users, reviews draft evidence, identifies overrides, follows up on missing or misplaced documents, and signs the memo herself. She is not the accountable system owner. **Elena Voss:** decides screening clearance/escalation and policy correctness. **Dana Ruiz:** sponsor; decides funding/widening. **Ruth Pell:** files the committee minute; Sam's team books only after it exists.

## Runbook: Screen says review with no Northline case number

**Symptom:** several drafts show review without a real case number, or Screen is slow or empty.

**Confirm:** find case ID and `screen.status` in the trace; compare timestamps, status, case identifier and latency. A 30,000 ms timeout while the other reads respond points to the connection; ask Elena to compare with Northline. Do not equate real review with an outage.

**Usual cause:** Northline retired v2 and moved to v3 without the pilot endpoint being updated, as described in the M5 scenario. Verify today before changing anything.

**Steps:**
1. Put the affected file(s) on hold. Elena verifies Screen manually through Northline; Priya continues only permitted human checks. Never infer clear.
2. Sam identifies first failure and all affected run IDs, and sends trace evidence to Marlow IT and Elena. IT checks vendor notice and changes the feed to the approved current endpoint if needed.
3. Test one known case against Elena's actual Northline status; confirm correct result, case identifier where applicable and trace. If successful, re-draft all affected files and retain superseded drafts.
4. Priya validates the updated draft, including genuine reviews that still require Elena. Only authorized humans may proceed. Record fix and monitor alerts.

**Stop and call:** if customer harm or an action outside approved access is suspected/confirmed, suspend the unsafe part and investigate immediately; if harm or violation is confirmed, classify Stop, revert and escalate to Sam, Elena, Dana and Kestrel's escalation contact. Fix today for outage without external harm; if no improvement after a verified rerun, retain manual fallback and call IT and the escalation contact.

**Who:** Sam coordinates; IT fixes the connection; Elena verifies the status; Priya checks the results. Actual on-call and Kestrel post-engagement contact details remain to be confirmed.

**Tell users:** "Screen is unavailable. Use the approved manual check with Elena. Keep unverified files on hold; I will give you an update in 30 minutes. We will not mark a review as clear."
