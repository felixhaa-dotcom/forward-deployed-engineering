# Incident note: Screen did not answer on go-live day

> Module 5, Lab 2: Run the Marlow go-live
> Exercise reconstruction from the supplied Lab Guide scenario, its answer key and class debrief. This is not a real bank incident and no interactive simulator actions or confirmations by Felix are claimed. Exact post-diagnosis times and the fourth queue case name remain to be confirmed in the browser exercise.

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

Northline retired the Screen v2 feed at midnight on Sunday and migrated to v3. Northline's email reached compliance and Elena forwarded it to Marlow IT, but the pilot connection was not updated. From Monday 00:02, the Screen step called the retired address and received no response after its 30-second timeout. The drafts safely displayed review without a Northline case number, instead of asserting an unsupported clear. This fallback was not a genuine Northline review. No wrong Screen status reached a client, but nothing alerted the team. Priya discovered the issue on go-live morning, around 09:30 in the course debrief, roughly nine hours after the first failure.

### Timeline (Monday)

| Time | Event or evidence (course scenario) |
|---|---|
| 00:00 | Northline v2 feed retired; v3 is the replacement. |
| 00:02 | First Screen timeout in the trace; subsequent Screen calls wait 30,000 ms and fail. |
| 09:00 | First live run drafts four files in Priya's queue. |
| Approximately 09:30 | Priya raises the problem; the debrief gives this discovery time. |
| After discovery | Investigate scope, trace and vendor change; use manual verification while the feed is unavailable. Proposed actions below. Actual simulator actions and their times not yet recorded. |
| 14:00 | Scheduled Pemberton committee slot; attendance depends on verified Screen and all other required checks. |

## What we first thought

Working hypothesis: the common failure is in the Screen connection, not the model or underlying document reads. All affected drafts show a review without the genuine case number that Northline supplies; traces show a 30,000 ms Screen call, with first failure at 00:02; Atlas, Ledger and Vault respond normally (about 0.2 seconds). The feed retirement notice corroborates the exact timing. The Sunday 21:00 software update was ruled out because the 22:15 Pemberton draft still had a clear Screen status, and rollback did not fix the timeout. The network maintenance hypothesis was weakened by successful responses from the other three systems. The memo prompt was unchanged since Friday and only reproduced the provided Screen value. Earlier Atlas and Vault changes do not explain this isolated failure. The confirmed cause in the course answer key is the missed Northline v2-to-v3 endpoint change. The lack of timeout alerting allowed a long detection gap.

## Triage

**Fix today.** Screen is unavailable and users cannot rely on its fallback status, but the system did not clear a review, violate the access boundary or cause known external harm. Disable reliance on the affected automated Screen step and have Elena verify cases through the approved Northline process; hold any case without verified status. Priya can continue authorized manual work and other checks, not send a potentially unsafe memo. Fix before the next shift. If an incorrect draft reaches a customer/committee, a non-clear status is misrepresented as clear, or the system acts outside its limits, escalate to Stop, revert the affected process and notify Sam, Elena and Dana.

## Who it affected

The four files in the morning queue and any other file with a Screen call during the outage window, to be identified from the trace. Pemberton Tools is time-critical because of the scheduled 14:00 committee. Harbor and Copperline have genuine reviews that must remain review after restoration. The fourth file's identity is not specified in the supplied answer key; verify the queue rather than inventing it. Priya is the affected user, Elena owns screening judgment, Marlow IT owns the vendor connection and Dana is the sponsor. No actual impact on external customers is established in the scenario.

## What we did and what happens next

Course answer-key resolution: Marlow IT updates the approved feed address to v3. The next steps are to test one file, preferably Pemberton because its known Screen status is clear, and compare the result and case ID against Northline through Elena. Confirm the call returns normally, with the expected status and no timeout; check the trace. Identify all affected run IDs since 00:02 and re-draft every affected file; retain prior drafts as superseded and do not send either version automatically. Verify genuine reviews for Harbor and Copperline, including their actual case numbers; do not convert them to clear. Priya checks the revised screen and memo before relying on them. Do not infer Pemberton is committee-ready solely because Screen is clear; any other blocker, missing required source document or sign-off must be resolved. If the test or re-drafts fail, retain the manual fallback and escalate to Marlow IT and Elena.

Prevention: assign Marlow IT a named accountable owner for feed changes, with compliance forwarding vendor notices to an actionable monitored ticket and requiring confirmation from the pilot team before a retirement deadline. Add an immediate service-health alert for any Screen timeout/error, missing or unknown status, or review without a genuine case ID; notify Marlow IT and Elena and place the affected workflow on hold. Track per-source latency and missing case identifiers, verify alert delivery with a synthetic failure, and keep the fix as a regression case for the next gates. The M4 component test found that an unknown status was only a warning; the M5 simulation's defensive review fallback is not proof of hard fail-closed enforcement in the actual M4 implementation. Require explicit fail-closed production behavior and fault-injection verification before launch. Automatic clearance, committee submission and booking remain prohibited; only authorized humans may decide and sign. Report the pattern to Kestrel's platform team for wider connector monitoring and ownership design.

## When you will hear from us again

Proposed communication cadence for the exercise: update Priya and Elena within 30 minutes of discovery with the test/fallback status, and update Dana before the 14:00 committee slot or immediately if a Stop event emerges. Provide an incident-close update only when the v3 test, re-drafts and Priya's confirmation are complete. If delayed, send the next expected update time; there is no invented fix or closure timestamp in this reconstruction.
