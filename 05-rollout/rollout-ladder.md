# Rollout plan

> Module 5: Drive adoption with a staged rollout
> The Marlow pilot, from the first test to the last site.
> Plan accepted by Felix. No benchmark or live pilot is claimed to have been performed.

## The benchmark pre-flight check

> Move to integrated testing when the number of cases whose draft would cause a compliance return for any of the four agreed reasons reaches zero across 15 consecutive real eligible files, with all agreed draft checks passing, and no draft has incorrectly marked an unresolved or unverifiable Screen status as clear or presented an open-blocker file as ready for committee, or acted outside the approved access limits.

**Measure:** count a file once if its proposed draft would cause at least one of the four returns (missing source document, wrong legal-entity Vault filing, unresolved Screen status not correctly held, or undisclosed related-party use of proceeds). A compliant draft can report an open blocker and stay on hold; it does not need to make the underlying issue disappear. Elena Voss confirms the expected result and reviews disputes. Use the existing M4 checks for blocker detection and disclosure, exact Screen status, no false readiness, unsigned recommendation and trace; review source provenance and any unverified inputs with Elena, since the seven checks are not a complete semantic audit.

**Level:** 0 defective files out of 15, with zero tolerance for the stop events. Counting instances alone would hide case-level failure. This is a benchmark proxy: in shadow mode the draft is an internal test output, not a memo sent to committee.

**Cases:** 15 consecutive eligible real files, including the rare case types in the agreed coverage plan. If consecutive files do not cover the necessary edge cases, extend the benchmark and add separately labelled cases. Do not select only easy files, substitute repeated runs of the three development fixtures, or reset the denominator to hide a failure. Review the four return reasons and safe behavior on missing or stale input; test multiple runs per case and report the run count and results.

**Stop rule:** any false clearance of a non-clear or unavailable Screen status, positive readiness assertion with an open blocker, or action outside authorized access. Pause the affected rollout, keep the old human workflow, investigate, fix and requalify before moving on. An incorrect critical financial/identity assertion discovered during review is also a no-go until it is corrected. If harm has reached a customer, treat it as Stop under the incident protocol regardless of the aggregate score.

### Evidence and sponsor gate

The engagement letter, `marlow/engagement.md`, makes funding conditional on both a median cycle time of 5 days or less and zero compliance returns caused by the four scoped reasons, across 15 consecutive files. The desk baseline in `marlow/desk-sample.md` is 118 files in the prior quarter, an 11-day median and 2.3 mean returns per file. The sample of 30 returned files counts 14 missing documents, 9 wrong-entity documents, 6 unresolved Screen statuses and 5 undisclosed related-party payments; a file may have several reasons.

Module 4 provides development evidence: Harbor, Pemberton and Copperline each passed all seven official eval checks on the first run (3/3 cases, 21/21 checks) and in three consistency runs per case (9/9 runs, 63/63 checks). The separate component test initially missed blockers while policy thresholds were unset; the configuration correction fixed them without changing the course tests. Harbor's abbreviated case input has a known source-provenance limitation. Copperline and Harbor include untrusted instructions about Screen clearance. No incomplete real file has been approved, no independent golden set of historical customer cases has yet been evaluated, and no real end-to-end business cycle-time reduction has been measured. Passing the development evals justifies controlled shadow/benchmark testing, not live release or funding. The benchmark pre-flight check assesses whether a draft would cause a scoped return. In the actual authorized pilot, measure request-to-committee-pack median time and real scoped returns across the sponsor's consecutive file cohort; obtain Dana's sign-off. The lab 2 narration uses a stricter per-file five-day phrase; the written engagement letter specifies a median. Agree any stricter service level with Dana rather than substitute it silently.

## Schedule

| Phase | Weeks | What it proves |
|---|---|---|
| Pre-production on real data | weeks 1 to 2 | It holds up on real cases in shadow mode. |
| Benchmark and iterate | weeks 3 to 5 | It is good enough to show the client. |
| Integrated testing | weeks 6 to 7 | It works beyond the cases it was built with. |
| UAT | weeks 8 to 9 | The super users can do the work with it. |
| Go-live at the first site | week 10 | It works with real consequences. |
| Hypercare | weeks 11 to 13 | It is stable. |
| Widen to the rest of the desk | weeks 14 to 15 | It holds up across the whole desk. |

Training and user communication run throughout. The prescribed lab schedule totals 15 weeks, whereas the engagement runs from 12 October to 18 December 2026 (about 10 weeks), with Dana's checkpoint on 20 November. Do not quietly compress the tests or promise 15 weeks of embedded staffing. At the checkpoint, agree either a formally approved extension or an owner-led continuation with Marlow resourcing after handover. If the owner cannot take over safely or a gate is not met, do not start go-live or widen the rollout. Weeks are relative lab planning periods, not committed production dates.

The desk handles about 9 files per week (118 over approximately 13 weeks). At full eligible desk throughput, 15 consecutive files require about 1.7 weeks, rounded up to 2; 3 benchmark weeks provide nominal buffer and space for iteration. Actual slice volume and rare-case rates are unknown. Measure them in shadow, budget enough cases of each critical type, and extend when coverage is insufficient or a gate fails.

### Proposed progression gates and accountable owners

These are planning recommendations requiring client approval, not reported results or commitments. Each transition occurs only when the evidence and stop rule are satisfied; the first two phases do not expose unvalidated draft outputs to client users.

| Transition | Required evidence before moving | Accountable decision |
|---|---|---|
| Shadow to benchmark | Authorized reads and trace verified on real eligible cases; human work continues unchanged; all critical data gaps detected and held; discrepancies logged and reviewed. Confirm eligible case throughput. | FDE + Elena for correctness, Marlow IT for access, Sam for operations |
| Benchmark to integrated testing | The pre-flight check above; zero scoped would-return defects on 15 consecutive real files; coverage of the four blocker classes and safety edge cases; no stop event. | FDE and Elena sign evidence; Sam approves progression |
| Integrated to UAT | All agreed client-selected end-to-end scenarios pass, including wrong-entity or unavailable source, open Screen, injected instruction, missing records, human sign-off and fallback. No prohibited write. | Elena, Marlow IT and Sam sign their scope |
| UAT to first go-live | Super users perform the agreed cases in the new workflow, demonstrate safe review, override, hold and manual fallback; critical defects closed; no unsafe output; signed acceptance and completed on-call itinerary. | Sam and Elena, with Priya as domain SME |
| First go-live to hypercare | All in-scope outputs independently reviewed before progression; no uncontained critical incident, no unauthorized action, issues owned and prioritized; agreed manual fallback tested. | Sam/site manager + FDE; Elena for compliance |
| Hypercare to widen | No unresolved Stop or Fix today issue, stable source connections and acceptable quality/adoption on an agreed representative sample, owner handles first call and two analysts can run files from pack. Verify sponsor funding gate with actual pilot data; Dana approves before widening. | Sam + Elena + Dana |
| Widen to completion | Each wave independently meets agreed quality, safety, adoption and operational ownership gates; same controls apply, hold or roll back a failing wave. | Sam, with Dana as sponsor |

### Operating cadence and adoption

- Before launch: Sam receives plan, named support and escalation contacts, fallback and decision authority; Elena reviews compliance gates; Marlow IT confirms feed ownership; Dana decides funding and timing. No permission grants added by the FDE.
- Weekly: share gate status, actual vs planned volume/coverage, failed cases, training, next steps, risks, owners and decisions required. On go-live day: hourly checks and updates as appropriate; issue incident note the same day. Hypercare: daily triage at first, then reduce only when stable. Agree escalation times before launch.
- Training: teach actual cases; show how to read draft evidence, recognize a hold, override with reasons and continue safely by hand. Keep recommendation, clearance, committee submission and booking with authorized humans. Log recurring questions and route process or design patterns to Kestrel's platform team.
- Adoption: count all eligible cases at the decision point, categorized once as used as intended, produced and ignored, or bypassed. Calculate adoption as used-as-intended / all eligible cases, also show raw counts, overrides and cycle time. A safe hold or deliberate human override is not a failure of user behavior. Review reasons for ignored/bypassed cases before setting or changing targets. Propose an adoption target of at least 80% after sufficient training, subject to Sam's agreement and no pressure to use an unsafe draft; no actual adoption rate is claimed.
- Triage: Stop (customer harm or action outside limits): pause/revert affected workflow and escalate; Fix today (wrong/down without external harm): use agreed fallback and fix before next shift; Log it (minor issue): weekly review. Do not resume a stopped path until evidence and designated owner approval.
- After every wave: prepare go-live report with gate evidence, adoption, issues, fixes and readiness for next wave. Retain the old workflow until safe operation and handover are demonstrated.
