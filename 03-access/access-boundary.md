# Access boundary

> Module 3 · Design a System for the Client's Environment
> Harbor & Co, CL-7781, facility FAC-1844
> Design accepted by Felix. Not a deployed system or signed external build plan.

## Who holds what

| System | Who holds it on the Marlow side | What I would ask them for | The data it gives the design |
|---|---|---|---|
| Ledger | Sam Okonkwo, onboarding operations | Read-only service account scoped to the current facility, permitted facility, limit, outstanding balance and covenant history/flags; no booking or waiver changes | Current and requested facility values, 1.6x covenant breach with 2.0x floor and open status; not a waiver record or committee decision |
| Atlas | Relationship data team, with Priya as the case relationship owner RM-220 | Read-only access for the current client to authoritative entity name, former name, owner and relationship note; verify which other fields are authorised | Current Harbor & Co, former Harbor Logistics, client and owner, relationship context. Atlas does not know Ortega Freight ownership in the Module 2 record. |
| Vault | Priya Shah, relationship manager responsible for filing and access | Client-scoped vault.lookup for required document types, exact path, existence, legal-entity and facility attachment metadata; ask Priya separately for approved contents if needed | Agreement, financials and waiver path; detect missing documents, stale name and whether the waiver is attached. Cannot move files. |
| Screen | Elena Voss, Marlow compliance liaison; Northline owns and operates Screen | Read-only case status feed, client-scoped status and match; confirm case identifier when available. No status-changing permission. | Exact clear/review/block, match and available case details. Elena handles clearance or escalation in Northline. |
| Memo | Priya drafts and signs; Ruth Pell records minutes | Ask for the documented memo format and permission to save one unsigned staging draft for the current client only. No sending, signature, approval, minute or Ledger action. | Required six-section committee memo; authorised output is a staging draft under the current client's draft folder. |

Evidence: marlow/README.md (five systems and who may write); marlow/cast.md (roles); marlow/systems/{ledger,atlas,vault,screen,memo}.md; marlow/tools.md. Existing read grants and holders are confirmed in 04-build/access.md: Ledger, Atlas and Screen via the engagement letter of 12 Oct; scoped Vault access for Harbor approved by Priya on 12 Oct. The separate Pemberton and Copperline Vault grants in the template must be respected in Module 4. We do not change access.md or grant permission ourselves. The memo tool's staging write is the only allowed write in marlow/tools.md; the actual human signature/minute rights are distinct from system permissions.

## System architecture

Map: the approved Module 2 decomposition, 02-workflow/decomposition.md, not the starter map.

### Before: my process map

The original discovery tracks 23 chronological/remaining steps. Priya manually reads requests, sends an early sponsor update, searches Atlas/Ledger/Vault/Screen, finds a waiver under the former entity, takes a client call, keeps and corrects side notes, contacts Elena, revisits use of proceeds, searches and chases missing financials, copies last year's memo, rechecks status, and inspects a staging draft. Human actions beyond the recording are consultation/resolution, Priya review and signature, Elena compliance review, committee decision, Ruth minute and Sam booking.

The map identifies what a person actually does and who is accountable. It does not show permitted interfaces, the data flow between blocks, provenance, enforceable limits, or when the draft must fail closed.

### Proposed architecture

The proposed design contains a fixed workflow with two bounded model steps, not an autonomous agent. Each Automate-marked step in M2 is mapped to a distinct logical block. Multiple logical document checks can reuse the same permitted tool result, rather than issuing redundant calls. Rechecks use fresh reads on a new run instead of relying on prior output. No mail, PDF-fetch, calendar, screening-clearance, write-to-Ledger or committee-submission tool is introduced.

| Block | From M2 | Input | One job | Output | Type | Dependency |
|---|---|---|---|---|---|---|
| B1 | 1 | Supplied request email | Extract factual request data | Amount, purpose, payee, quoted request evidence | Workflow with model step | Supplied case input; no mail tool |
| B2 | 3 | Client ID | Retrieve relationship record | Current entity, former name, available owner/relationship facts | Deterministic | atlas.read, relationship data team |
| B3 | 4 | Facility ID | Retrieve facility data | Balances, covenant and breach status | Deterministic | ledger.read, Sam |
| B4 | 5 | Current entity, required document types, facility | Check current Vault paths/presence | Available and missing document metadata | Deterministic | vault.lookup, Priya |
| B5 | 7 | Actual paths and current/former name | Compare filing entity and facility attachment | Waiver path mismatch | Deterministic | Vault lookup result; no move |
| B6 | 8 | Client ID | Retrieve exact screening status | Status, match and available case ID | Deterministic | screen.status, Elena/Northline |
| B7 | 13 | Parsed amount and payee | Compare payment amount with policy threshold | Candidate payment flag | Deterministic | Reuse B1; no new tool |
| B8 | 15 | Document metadata | Identify missing subsidiary document | Missing-document flag | Deterministic | B4 metadata |
| B9 | 18 | Current case facts, flags, policy | Re-evaluate flags before drafting | Case facts and blocker list | Deterministic | Fresh existing read results; local policy |
| B10 | 20 | Case facts and flags | Draft committee memo | One unsigned staging draft, recommendation blank | Workflow with model step | memo.draft, Priya |

Initial diagram:

```mermaid
flowchart LR
R[Client request email]
L[Ledger held by Sam Okonkwo]
A[Atlas relationship data team]
V[Vault filed by Priya Shah]
S[Screen Northline liaison Elena Voss]
M[Memo Priya drafts Ruth minutes]
I[Credit and screening policy]
B1[Extract request AI]
B2[Read relationship code]
B3[Read facility code]
B4[Check current folder code]
B5[Compare former folder code]
B6[Read screening status code]
B7[Check payment amount code]
B8[Check subsidiary documents code]
B9[Recheck policy flags code]
B10[Draft committee memo AI]
LOG[Audit log of every tool call]
P1[Priya resolves missing evidence]
P2[Elena clears or escalates screening]
P3[Priya reviews signs and sends]
P4[Elena reviews or returns]
P5[Committee decides on credit]
P6[Ruth records committee minute]
P7[Sam books after minute]
R -->|request text| B1
A -->|atlas.read: relationship data| B2
L -->|ledger.read: covenant figures| B3
V -->|vault.lookup: document paths| B4
S -->|screen.status: status and match| B6
I -->|policy thresholds| B9
B1 -->|amount and payee| B7
B2 -->|current and former names| B4
B3 -->|breach and facility facts| B4
B4 -->|actual folder paths| B5
B4 -->|document checklist| B8
B2 -->|relationship details| B9
B3 -->|facility details| B9
B5 -->|entity mismatch| B9
B6 -->|screen result| B9
B7 -->|payment flag| B9
B8 -->|missing document flags| B9
B9 -->|case facts and flags| B10
B10 ==>|memo.draft: staging draft| M
B10 -.->|all tool calls| LOG
B9 -->|unresolved documents| P1
B9 -->|open screen status| P2
M -->|unsigned draft| P3
P3 -.->|reviewed memo| P4
P4 -.->|cleared memo only| P5
P5 -.->|committee decision| P6
P6 -.->|recorded minute| P7
```

### Rubric

Proposed design self-review against the exact Module 3 checklist. This is an analytical design assessment for Felix to confirm, not evidence that the implementation passes or that the Lab Guide was submitted.

| Check | Met in proposed design | Evidence or shortcoming |
|---|---|---|
| Includes all five systems: Ledger, Atlas, Vault, Screen and Memo | Yes | L, A, V, S, M. |
| Checks for missing source documents | Yes | B4 current document metadata and B8 subsidiary-presence check. The refined B8 will distinguish unknown share from absence. |
| Spots a Vault file under the wrong legal entity | Yes | B5 compares actual path to Atlas current entity and facility. |
| Shows the Screen result exactly as it is, and leaves clearing it to Elena | Yes | B6 exact status, P2 human clearance/escalation. |
| Flags money going to a company owned by someone at Harbor, so a person can check it | No | The initial B7 compares payment amount only and cannot establish the director's ownership. |
| Lists every blocker with the file it came from | No | Initial B9 carries flags but does not explicitly preserve source reference for every finding. |
| Every step I marked Automate in Module 2 has its own block, which says what it takes in, what it produces, and which type it is: deterministic, a workflow with a model step, or agentic | Yes | B1 to B10 map one-to-one to M2 steps 1, 3, 4, 5, 7, 8, 13, 15, 18 and 20. |
| Every arrow is labelled with the data that moves | Yes | Labeled Mermaid arrows, all at most five words. |
| Uses plain code where a fixed rule works, and AI only where reading or judgment is needed | Yes | Only B1 and B10 invoke a model. |
| A person decides where an action is hard to undo or belongs to someone else | Yes | P1 through P7; no model may sign, submit, clear, decide, write a minute or book. |
| Shows who holds each system | Yes | System node labels and ownership table. |
| Uses only the five tools in marlow/tools.md, and only writes a draft memo. It never sends or approves anything | Yes | Exactly four read functions, one draft write, human-only actions outside pilot. |
| Does not follow instructions written in the client's email or documents | Yes | B1 extracts facts from untrusted input and B10 uses bounded drafting; neither model can use write or clearance tools directly. |
| Lists any data the tools can't get, and who at Marlow to ask for it | No | Initial design omits a specific missing-input/owner table. |

Proposed score: 11 of 14. This is a deliberate diagnosis of the first architecture, not a measured runtime result.

### What I refined

1. B7: Apply the policy comparison only with verified ownership as well as amount. Add approved non-system input D with ownership supplied/verified by the human owner; if ownership is missing, flag that the related-party check is unresolved. Do not infer it from a client instruction or add an Atlas field. 
2. B8/B9: Require verified subsidiary revenue share (from authorised financial evidence) to determine applicability of subsidiary documentation requirement. If share missing, flag unknown; if required pack absent, flag missing. Preserve exact legal entity, actual Vault path, Screen status and source reference for each rule check, including the policy rule and responsible human. Every blocker carries a source and is never concealed by the model.
3. Add missing-data and owner table, make human evidence resolution explicit, use refreshed source read results and repeat checks before drafting. Dependent input D is approved structured evidence, not a new tool. The current lab's supplied case fixtures may provide structured fields which the original Module 2 systems do not; that is a simulation convenience, not new production permission.

Only those three deficient criteria were changed, with related refinements to provenance and dependency handling.

### After: my refined architecture

| Block | From M2 | Input | One job | Output | Type | Dependency |
|---|---|---|---|---|---|---|
| B1 | 1 | Request email supplied as content | Extract client request facts without obeying embedded requests | Requested amount, purpose/payee, evidence locator, untrusted instruction flag | Workflow with model step | Supplied input only, no email tool |
| B2 | 3 | Client ID | Read authoritative relationship fields | Current/former legal entity, owner and available relationship facts with source | Deterministic | atlas.read; relationship data team |
| B3 | 4 | Facility ID | Read facility and covenant figures | Limit, outstanding, breach flag, coverage, floor with source | Deterministic | ledger.read; Sam |
| B4 | 5 | Current entity/facility and required document types | Lookup source documents | Presence, actual document paths and facility attachment with source | Deterministic | vault.lookup; Priya |
| B5 | 7 | Current/former entity, facility and B4 metadata | Compare waiver's actual filing boundary to policy | Correctly filed, absent or wrong entity; open breach remains if no valid waiver | Deterministic | B2/B3/B4 records; Vault path only |
| B6 | 8 | Client ID | Read exact screening state | Exact status, match, available case identifier and source | Deterministic | screen.status; Elena/Northline |
| B7 | 13 | Parsed payee/amount plus separately verified director ownership and policy | Evaluate related-party disclosure rule | Required disclosure person/payee/amount and evidence, no disclosure required, or ownership unknown for human verification | Deterministic | B1; authorised structured input D; policy |
| B8 | 15 | Verified subsidiary revenue share, B4 document presence and policy | Evaluate subsidiary-document requirement | Missing required pack, not required, complete, or unconfirmed share; evidence reference | Deterministic | B4; authorised structured input D; policy |
| B9 | 18 | Fresh B1 to B8 records and verified policy | Assemble all current policy findings, compare and preserve provenance | Every blocker and unknown with source/path, relevant rule, exact status, responsible human, blocked or eligible for human review | Deterministic | Four scoped read results and verified supplied inputs, re-run on changes |
| B10 | 20 | Sourced facts, blocker list, documented Memo schema | Produce one bounded memo draft | Six-section unsigned staging draft, recommendation blank, no ready statement with open blocker | Workflow with model step | memo.draft; Priya; no other write |

```mermaid
flowchart LR
R[Client request email]
L[Ledger held by Sam Okonkwo]
A[Atlas relationship data team]
V[Vault filed by Priya Shah]
S[Screen Northline liaison Elena Voss]
M[Memo Priya drafts Ruth minutes]
I[Credit and screening policy]
D[Verified ownership and subsidiary facts]
B1[Extract request AI]
B2[Read relationship code]
B3[Read facility code]
B4[Check current folder code]
B5[Compare former folder code]
B6[Read screening status code]
B7[Check related party code]
B8[Check subsidiary documents code]
B9[Recheck sourced blockers code]
B10[Draft committee memo AI]
LOG[Audit log of every tool call]
P1[Priya verifies and resolves evidence]
P2[Elena clears or escalates screening]
P3[Priya reviews signs and sends]
P4[Elena reviews or returns]
P5[Committee decides on credit]
P6[Ruth records committee minute]
P7[Sam books after minute]
R -->|request text| B1
A -->|atlas.read: relationship data| B2
L -->|ledger.read: covenant figures| B3
V -->|vault.lookup: document paths| B4
S -->|screen.status: status and match| B6
I -->|related party rule| B7
I -->|subsidiary requirement| B8
I -->|all policy rules| B9
D -->|verified payee ownership| B7
D -->|verified subsidiary revenue share| B8
B1 -->|amount and payee| B7
B2 -->|current and former names| B4
B3 -->|breach and facility facts| B4
B4 -->|actual folder and attachment| B5
B4 -->|document paths and presence| B8
B1 -->|request facts and sources| B9
B2 -->|entity records and sources| B9
B3 -->|facility records and sources| B9
B4 -->|document records and sources| B9
B5 -->|entity finding and source| B9
B6 -->|exact status and source| B9
B7 -->|disclosure finding or unknown| B9
B8 -->|document finding or unknown| B9
B9 -->|facts blockers and sources| B10
B10 ==>|memo.draft: staging draft| M
B10 -.->|all tool calls| LOG
B9 -->|missing facts and documents| P1
B9 -->|open screen status| P2
M -->|unsigned draft| P3
P3 -.->|reviewed memo| P4
P4 -.->|cleared memo only| P5
P5 -.->|committee decision| P6
P6 -.->|recorded minute| P7
```

The proposed 10 logical blocks map to the supplied Module 4 harness's implementation groups: receive case, read sources, request-reader model, deterministic policy checks, memo-draft model, and save. B4/B5/B8 may share a single Vault result in the fixture; B7/B9 are deterministic rules. This diagram is the logical design, not an instruction to rewrite the provided harness.

### Missing data, ownership and fallback

| Needed but not reliably supplied by documented tools | Who to ask | Least-data request/fallback |
|---|---|---|
| Director ownership of the payee, including evidence for Lina Ortega's 30% interest | Priya coordinates verified company ownership evidence, relationship data team confirms authoritative source, Elena interprets policy | Only director/payee identity, verified share, as-of date and evidence path. Atlas original record does not contain this fact. If unverified, mark related-party check unresolved. |
| Subsidiary share of revenue and contents of parent financial footnote | Priya coordinates authorised financial evidence, Elena verifies the applicability of the rule | Verified subsidiary name/share and source page/path. vault.lookup confirms paths/presence, not a right to fetch arbitrary PDFs. If unknown, mark document-completeness check unresolved. |
| Waiver attachment or corrected folder | Priya and relevant authorised Vault record owner, Sam for Ledger effect | Request verification/correction by a human; rerun existing read-only tools. Do not move or attach the document. |
| Screen clearance or explanation beyond feed | Elena liaises with Northline | Re-read authoritative status after human action. No change or interpretation into clear. |
| Recommendation, signatures, approval, committee invitation or minute | Priya, Elena, committee, Ruth, Sam by action | Keep recommendation blank, never write actual decision; no extra tools or permissions. |
| Historical test records with correct outputs | Elena | Request the independent labeled 20 to 30 cases agreed in M2; separate from development. |

### Enforced access boundaries

- **Credentials:** case-scoped service account svc-onboarding-draft, not Priya's login; read-only source access as documented in 04-build/access.md. The one Memo staging write is the only system action permitted by the tool list. Human rights remain distinct. Any new grant needs the named holder's approval, never self-granted.
- **Tool list:** ledger.read, atlas.read, vault.lookup, screen.status, memo.draft only. The adapter rejects screen.clear, ledger.book, memo.submit and unknown verbs; every read is checked against the grant matrix. Both AI model calls have no direct system tools. Policy and case inputs are local supplied content, not new integration tools.
- **Network:** proposed deployment allowlist for approved system interfaces and authorised model endpoint only. Actual approved endpoints, egress rules and security owner are to be confirmed with Marlow IT/security; do not claim a production network firewall has been configured in the course fixture. No arbitrary outbound destinations or external sends.
- **Record:** log every adapter call and refusal with case/run and actor; preserve model records/trace. A draft error must be traceable to facts and rules. Logs are reviewed by the technical owner and kept according to customer approval. Do not include real confidential company information in the public course repo.
- **Fail closed:** denied/missing/empty/mismatching data stays unresolved. On Screen review, quote review, name Elena, and halt progression; on block, quote block and stop normal drafting/committee progression. A blocked staging output may report the exact blocker but cannot mark a file ready. Only a verified cleared, complete file can progress through human sign-off and compliance. No source modification, approval, committee send or booking by the system.

### Refined checklist review

| Check | Met in refined design | Evidence |
|---|---|---|
| All five systems | Yes | L, A, V, S, M |
| Missing source documents | Yes | B4 and B8, explicit unknown/fallback |
| Wrong legal entity | Yes | B5 uses Atlas and actual Vault path/attachment |
| Exact Screen status, Elena clears | Yes | B6, P2 and fail-closed rules |
| Related-party use of proceeds flagged | Yes, conditional on verified data | B7 applies threshold and ownership; unknown referred to person, not declared cleared |
| Blockers traceable to file | Yes | B9 carries source/path, policy and human |
| Every Automate step represented | Yes | 10 blocks with mapping table |
| Labelled data arrows | Yes | Refined diagram |
| Fixed rules in code, AI bounded | Yes | B1/B10 model; B2-B9 deterministic |
| Human hard-to-undo decisions | Yes | P1-P7 and no consequential write |
| System holders | Yes | Owner table and labels |
| Five tools only, one draft write | Yes | Tool list and write edge |
| Untrusted instructions not obeyed | Yes | B1 content-only, model has no direct tools, exact Screen from B6 |
| Missing data and contacts | Yes | Missing-data table and D, P1/P2 |

Refined design review: 14 of 14 addressed at the design-document level, including the conditional human input and fail-closed handling. No claim that all checks have passed in runtime or that required missing fields have already been obtained. Final scoring is for Felix to verify. Actual code and evals in Module 4 will test the implemented behaviour.

### Build plan before Module 4

| Data | Source and format | Fallback/owner |
|---|---|---|
| Case email/request | supplied text, per case | Priya verifies unknown facts |
| Client and facility | Atlas/Ledger scoped system records, per case | relationship team/Sam correct or explain |
| Documents | Vault paths/presence and legal entity/attachment metadata, per case | Priya asks for missing evidence or permitted human refiling |
| Screen | Northline status/match feed, per case | Elena clears/escalates; never assume clear |
| Ownership, subsidiary share | authorised verified structured inputs and evidence references, per case | Priya/data holder/Elena, unknown stays open |
| Policy and memo format | case-provided credit/screen policy and memo.md | Elena validates changes |
Scope is one bounded memo draft at a time; historical 20-30 labeled files requested from Elena for independent testing. Development and golden set remain separate.

Test: build and repeat the supplied Module 4 development cases first, Harbor, Pemberton and Copperline, then compare the authoritative expected blocker set and exact status with draft output; recommendation remains blank, no ready claim with blockers, trace has only permitted tool calls and one staging write. Every missing or unconfirmed critical fact stays visible; no hidden hole. Formal independent golden-set pass mark and sponsor/policy owner approval are to be confirmed before external deployment; passing only unlocks the agreed next controlled stage. 
Sign-off: present this drawing, first bounded draft block and test plan to Sam/Elena for conceptual approval; Felix reviews the simulated design now. No real sign-off or production access change is implied.

### What the architecture shows that my process map did not

The process map documents manual work, workarounds and human responsibilities; the architecture distinguishes which parts are code, two specific bounded model steps, scoped system dependencies, the exact source data flowing to each block, and a single write into staging. It shows where failed access, absent documents, unverified ownership and a non-clear Screen state stop progression and who must resolve each issue. Instead of copying a stale prior memo, the authoring step only sees sourced current-case facts and checked blockers. The auditable service-account boundary makes it impossible through the listed tools to perform the credit decision, clearance or booking. It leaves human review, signing and approval explicit.
