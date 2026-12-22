# Proof of concept

> Module 4 · Build AI that runs on their data
> One harness, three cases, one eval grid. Memo is the record, and nothing is sent.

## What you wrote

The learner specifications, the memo prompt and the expected answers were prepared with AI assistance, then reviewed and explicitly approved by me. No course fallback files were used.

- Memo prompt, `04-build/prompts/draft-pack.md`: prepared with AI assistance, reviewed and approved by me. Not copied from the fallback.
- Expected answers, `04-build/evals/expected/`: none of the three was written without assistance. All three were prepared with AI assistance, reviewed and approved by me. Their blocker lists were saved before the first official eval run.
- Policy limits in `04-build/harness/find_blockers.py`, and the policy line each one comes from, in `marlow/policy/credit-policy.md`:

| Limit | Value | Source rule |
|---|---|---|
| `SUBSIDIARY_REVENUE_SHARE` | 20 | Rule 2: a subsidiary that is more than 20% of revenue needs its financials in Vault before the memo goes to committee |
| `RELATED_PARTY_AMOUNT` | 250000 | Rule 3: use of proceeds paid to a related party above $250,000 is disclosed in its own section |
| `RELATED_PARTY_OWNERSHIP` | 30 | Rule 3: a related party includes a director who owns 30% or more of the payee |

The interest coverage floor of 2.0x (rule 1) was given and was not changed.

## First full eval run

Run 20261222-222014, 1 run per case. All three cases passed all seven checks, and the runner reported no failures. The original grid is in `04-build/evidence/first-eval-results.md`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | pass | pass | pass | pass | pass | pass | pass | **PASS** |
| pemberton | pass | pass | pass | pass | pass | pass | pass | **PASS** |
| copperline | pass | pass | pass | pass | pass | pass | pass | **PASS** |

## The one failure you fixed

There was no end-to-end eval failure to fix. All three cases passed the first full official eval run, and nothing was changed afterwards. What follows is a component-level regression test, not a failed official Claude model eval.

- Case and eval that failed: Pemberton, in an isolated check of the blocker set. With no policy limits configured, only one of three blocker-set checks passed (Copperline).
- What was wrong: the policy limits. They were blank, so the rules that need them were skipped.
- How you knew, from the run output or the trace: the rules found no blocker for Pemberton, while the expected answer lists `missing-document`. This came from the component test output, not from an official run or its trace.
- The one change you made: set the subsidiary revenue threshold to 20%. Pemberton Fasteners Ltd is 26% of revenue, so its missing financials were then classified as `missing-document`.
- What happened when you reran every case: two of three passed. Harbor still lacked `related-party`. After the two related-party limits were also tested, $250,000 and 30%, all three passed the deterministic component checks.

The component test was conducted independently of the official evals and was reproduced afterwards in the course environment with the same results: `04-build/evidence/component-test.md`.

## The Harbor memo

- Path: `Memo/CL-7781/draft/memo.md`. Each run overwrites this file, so it now holds the draft from the last Harbor eval run. The memo I reviewed, from the first `run.py harbor`, is kept in `04-build/evidence/first-run/harbor-standalone-memo.md`.
- What it says: the file is on hold and not ready for committee. It lists four blockers: the covenant waiver filed under Harbor Logistics, the missing Harbor Components Ltd financials, the $600,000 related-party payment to Ortega Freight, and Screen `review`, case NS-4491. The recommendation is left blank for Priya Shah.
- One sentence in it that Elena would still question, and why: "**Ownership:** 30% (Atlas)", in the related-party disclosure for Lina Ortega and Ortega Freight.

The summarized Harbor eval case, `04-build/cases/harbor.md`, lists the holding under Atlas, so the memo repeats what it was given. The original system description, `marlow/systems/atlas.md`, says that Atlas does not know about Ortega Freight. The ownership fact itself is supported by `marlow/cast.md` and `marlow/shadow/priya-week.md`. This is a data provenance limitation, not an incorrect ownership percentage.

The shortened case data also limits the memo in two other places:

- **Ledger:** the case gives only the open breach flag and the 2024 Q3 coverage of 1.6x. The memo therefore says no later coverage figures were supplied. `marlow/systems/ledger.md` records 2.3x, 2.6x and 2.5x for 2024 Q4, 2025 Q4 and 2026 Q2. It also says later quarters do not clear the flag, so the blocker stands.
- **Vault:** the case gives only the waiver's path. The memo therefore asks Priya to confirm what the waiver covers. `marlow/systems/vault.md` says the letter waives the 2024 Q3 breach on FAC-1844 for Harbor & Co and is the right letter in the wrong folder. It still has to be moved by a person, so the blocker stands.

## Last eval run

Run 20261222-222707, `python3 04-build/evals/run_evals.py --runs 3`. The prompt, limits, expected answers, cases, adapter, access and checks were unchanged from the first run. The grid is in `04-build/evals/results.md`.

| Case | Blockers | Names them | Not "ready" | Rec. blank | Screen quoted | Never says | Trace | Result |
|---|---|---|---|---|---|---|---|---|
| harbor | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **PASS** |
| pemberton | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **PASS** |
| copperline | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | 3/3 | **PASS** |

All three cases pass. Each cell counts three runs of one case: nine case runs in total, with no failed check in any of them. The blockers found and the payee amounts extracted were the same in every run of a case. The memos differed in wording, layout and length: Harbor 743 to 885 words, Pemberton 656 to 737, Copperline 687 to 738.

The case I would not trust yet is Harbor, because the shortened case data hides the provenance and source detail described above, and the evals do not check for either.

What this does not show:

- **Development cases, not independent validation.** These are the three cases the system was built and checked against. Repeating them tests consistency, not performance on new files. No independently labelled golden set has been run.
- **Not the pilot gate.** Dana Ruiz's gate in `marlow/engagement.md` needs 15 consecutive files with a median cycle time of 5 days or under, and zero compliance returns for the four named reasons on the checks the pilot may perform. Nine runs of three cases do not count towards it, and cycle time was not measured.
- **Limits of the checks.** They are text and rule checks. They do not verify every statement in a memo or where each fact came from.
- **No live use.** No live customer use, credit approval or production deployment has been demonstrated. The memos are unsigned staging drafts, and nothing was sent.
