# Kickoff pitch

> Module 1 · Choose the Right Client and Pitch the Plan
> Marlow Commercial Banking. First meeting with Dana Ruiz.

## 1. The problem or the use case

Last quarter, 118 credit files took a median of 11 days and averaged 2.3 compliance returns. I propose one focused pilot: prepare a source-grounded, policy-checked committee memo draft for commercial credit onboarding, highlighting missing or inconsistent evidence before compliance review. We will not automate credit decisions. (Sources: marlow/engagement.md, marlow/desk-sample.md.)

## 2. How the work is done today

Priya assembles a file from Ledger (facilities and covenants), Atlas (client record), Vault (documents), and Screen (screening status), then drafts and signs the Memo. Elena reviews compliance, the committee decides, Ruth records the minute, and Sam's team books only after it exists. (Sources: marlow/README.md, marlow/cast.md.)

## 3. A rough system sketch

Request + read-only source records → check completeness and policy → draft memo with evidence and unresolved items → Priya reviews and signs → Elena reviews compliance and clears or escalates screening as needed → committee decides → Ruth records minute → Sam's team books facility.

The system only produces a staging draft. It cannot clear Screen, send to committee, approve credit or update Ledger. The sketch is a discovery hypothesis, not a confirmed workflow map.

## 4. How we will know it works

On 15 consecutive files, measure median cycle time from request to committee pack: 11 days today, five days or less to pass. Count compliance returns caused by missing source documents, wrong-entity Vault filings, unresolved Screen status or undisclosed related-party use of proceeds: zero on checks the pilot is permitted to perform. Both conditions must hold before Dana funds the pilot. Review at the November 20 checkpoint; engagement ends December 18.

## 5. What we don't know yet

1. Priya: Which manual steps, handoffs or workarounds cause delays and rework?
2. Elena: What evidence makes a draft complete and correct, and what must remain a human decision?
3. System owners: Which fields and records can we lawfully read, and which dependencies or permissions are missing?
4. Sam: What must two analysts be able to do independently to accept the handover?

## 6. The ask

Dana: confirm this narrow scope, the 15-file gate and the checkpoint. Sam: provide analyst time and help secure approved read-only access plus a staging-only draft path; own the handover, limited to four pages, with two analysts operating independently. Elena: agree the policy checks, label test cases and retain compliance authority. Kestrel's platform team will review recurring patterns found in more than one file.
