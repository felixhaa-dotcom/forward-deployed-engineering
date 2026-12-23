# Incident note: Screen did not answer on go-live day

> This note documents Felix Haarstick's completed run of the Module 5 go-live simulation, a course exercise. It is not a real-world banking incident.

To: Elena Voss (compliance) and Dana Ruiz (head of commercial banking)
Cc: Priya Shah (relationship manager)
From: the FDE on the Marlow pilot

## What happened, and when

Northline discontinued its v2 Screen feed at midnight on Sunday and migrated to v3. Although Northline notified Marlow on Friday, the pilot's connection was not updated.

The first recorded failure occurred on Monday at 00:02. Every subsequent Screen request timed out after 30 seconds. The adapter correctly failed closed, reporting review without a case number instead of incorrectly clearing a file.

Atlas, Ledger and Vault continued to operate normally. The Screen feed was restored at 11:32, resulting in an outage of approximately 11 hours and 30 minutes from the first recorded failure. No automated alert was triggered, delaying detection until Priya reported the issue.

### Timeline (Monday)

- 00:02 First Screen call with no answer, in the overnight batch.
- 09:04 Go-live run drafts four files. Every Screen call times out.
- 09:30 Priya reports that every draft says Screen review.
- 10:40 Found where it fails: the Screen call gets no answer, since midnight.
- 10:42 Triage call: Fix today.
- 10:45 Holding message to Priya.
- 10:57 Messaged Elena with the evidence.
- 11:02 Elena: Northline moved the feed to v3 at midnight on Sunday. She calls Marlow IT.
- 11:32 Marlow IT points the pilot at the v3 feed.
- 11:34 Canary: Pemberton drafted once. Screen answered in 190 ms, clear.
- 11:42 Re-drafted every file from the outage window (six files).
- 11:49 Priya confirms the re-drafted queue.

## What we first thought

The incident appears to be caused by a failure of the Northline Screen feed rather than the memo drafting model. The system is calling the v2 endpoint, which does not respond within 30 seconds.

The last successful Screen check was on Sunday at 22:15, after our pilot update. The first recorded failures occurred on Monday at 00:02, and all four morning calls also timed out.

Atlas, Ledger and Vault respond normally. The Screen adapter fails closed by reporting review without a case number, and the model reproduces that status.

I suspect a change to the Northline feed or its connectivity. Elena and Marlow IT should verify the endpoint, recent vendor changes and network connectivity before we attempt a fix.

## Triage

Fix today. Why: Fix today because the Northline Screen feed is returning no response, but the system fails closed and there is no evidence that an incorrect clearance reached a customer or committee. Keep unaffected work running, hold affected files until their Screen status is verified, and prioritize Pemberton ahead of its 14:00 committee meeting.

## Who it affected

Six files in Priya's queue were affected between 00:02 and 09:04: Albury Tooling, Fenmore Dairy, Pemberton Tools, Harbor & Co, Copperline Foods and Ridgeway Print.

All six drafts incorrectly displayed review without a case number. Another analyst reported the same symptom, although the full extent of the impact beyond Priya's queue has not yet been confirmed.

Pemberton's 14:00 credit committee submission was at risk. No incorrect clearance or customer-facing output was reported. Following recovery, Priya confirmed that Pemberton could proceed to committee. See the credit policy note below.

## What we did and what happens next

We classified the incident as Fix today, instructed Priya not to use the affected drafts and escalated the issue to Elena with supporting trace and run history evidence.

Marlow IT updated the Screen connection to v3 at 11:32. A canary test on Pemberton at 11:34 returned clear in 190 ms. All six affected files in Priya's queue were re-drafted at 11:42.

At 11:47, Priya confirmed that Pemberton showed clear and would proceed to the 14:00 committee. At 11:49, Priya confirmed the re-drafted queue. Harbor and Copperline correctly retained their genuine compliance reviews, with case numbers NS-4491 and NS-5102 respectively.

**Credit policy note on Pemberton:** the restored `clear` result settles its Screen status only. Priya's statements record the intention to take the file to committee. They do not establish that every credit policy requirement was met. The Module 4 draft (`Memo/CL-5120/draft/memo.md`) was on hold because the financial statements for Pemberton Fasteners Ltd were missing. That subsidiary is 26% of revenue, above the 20% threshold in credit policy rule 2. This note has no record that the statements were provided later, so that requirement must be checked before the memo goes to committee.

To prevent recurrence and address any remaining impact, we propose the following actions:

- Marlow IT, supported by the FDE, should implement automated monitoring and alerting for Screen feed timeouts by Tuesday at 12:00.
- Elena and Marlow IT should establish a documented vendor change notification process that includes the pilot team by Friday.
- The FDE should verify whether any additional files or users were affected and ensure that all affected drafts are corrected by Monday at 16:00.

## When you will hear from us again

I will provide Elena and Dana with a follow-up update today, Monday, at 16:00, with Priya copied. The update will confirm Pemberton's committee outcome, the full scope of affected files, feed stability and progress on the preventive actions. Any recurrence or material risk will be communicated immediately.
