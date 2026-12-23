# Marlow dossier

> Felix Haarstick's final project for Product School's **Forward Deployed Engineering Certification**. One engagement at Marlow, from choosing the client to planning the handover.

Marlow Commercial Banking is a fictional regional bank. Its commercial onboarding desk takes a median of 11 days to build a credit file and get it through compliance. This project designs, builds and tests an AI workflow that drafts the credit committee memo and names every open blocker. People keep every decision: clearing screening, signing, approving and booking.

## Start here

1. Open the **[final presentation](final-presentation.html)**. GitHub shows its source code, so download the file and open it in a browser. It needs no other files.
2. Read the eight deliverables below, in module order.
3. Check the results in the [evaluation evidence](04-build/evidence/README.md).

### The eight deliverables

| Module | Deliverable | What it holds |
|---|---|---|
| 1 | [Fit test](01-fit/fit-test.md) | Why Marlow was chosen and Halden Health declined |
| 1 | [Kickoff pitch](01-fit/pitch.md) | The proposed pilot and its success gate |
| 2 | [Workflow decomposition](02-workflow/decomposition.md) | The 23-step process map and the success agreement for the first step to build |
| 3 | [Access boundary and system design](03-access/access-boundary.md) | Who holds each system, the architecture and the design checklist |
| 4 | [Proof of concept](04-build/proof-of-concept.md) | The memo prompt, the test results and their limits |
| 5 | [Rollout ladder](05-rollout/rollout-ladder.md) | The pre-flight check and the 15-week schedule |
| 5 | [Incident note](05-rollout/incident-note.md) | The incident from the simulated go-live exercise |
| 6 | [Handover pack](06-handover/handover.md) | The proposed owners, the runbook and the owner test verdict |

### Supporting evidence

| Evidence | What it holds |
|---|---|
| [Eval results](04-build/evals/results.md) | The grid from the consistency run, three runs per case |
| [Evaluation evidence](04-build/evidence/README.md) | Grids, traces, prompts and answers from every official run, plus the [component test](04-build/evidence/component-test.md) |
| [Operational handover supplement](review/Operational_Handover_Supplement.md) | Proposed monitoring, alerts, access and acceptance criteria |
| [Owner test and access check](review/README.md) | The simulated owner test and the access control check |

### Two versions of the Harbor memo

The presentation shows an excerpt from the [first official Harbor run](04-build/evidence/first-run/harbor-standalone-memo.md). The [draft in the Memo directory](Memo/CL-7781/draft/memo.md) comes from a later run, the third Harbor run in the consistency test. The wording differs, but both name the same four blockers and put the file on hold.

### What is done, and what is not

- **Done:** the harness ran on three development cases with real model calls, and every check passed. These are not an independent golden set.
- **Simulated:** Marlow and its people are fictional. The go-live incident comes from a completed course simulation, and the owner test was a roleplay. Its verdict was "Not yet".
- **Planned or proposed:** the rollout, the production controls and the handover. No live file has been processed, and no owner has accepted the system.

## Running the harness

It needs Python 3, Git and the Claude Code command-line tool. Read [`04-build/LAB.md`](04-build/LAB.md) first. Both commands call a model and overwrite the current drafts, and the evals also overwrite the results grid.

```bash
python3 04-build/harness/run.py harbor
```

```bash
python3 04-build/evals/run_evals.py
```

The tools the harness calls, and what each may do, are in [`tools/marlow_adapter.py`](tools/marlow_adapter.py).

## The case

The course supplied the case files in [`marlow/`](marlow/README.md), the role cards in `personas/` and the `LAB.md` rules in each numbered folder. Start with the [engagement letter](marlow/engagement.md), then the [cast](marlow/cast.md), then [Priya's week](marlow/shadow/priya-week.md). The systems and the policy extracts are the record. Priya's notes and account of the week are not.

Today in the case is Friday 16 October 2026.
