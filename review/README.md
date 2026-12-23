# Owner test and access check evidence

Supporting evidence for Module 6 (Hand it over) and for the access controls in Module 3 (Design the system) of the [final presentation](../final-presentation.html). The owner test was a simulated roleplay. Nobody at Marlow has accepted the desk.

| File | What it is |
|---|---|
| `Tested_Owner_Prompt_Truncated.txt` | **The prompt actually tested**, exactly as the owner agent received it. It ends at "Actual on-call and Kestrel". |
| `Marlow_Owner_Test_Prompt.txt` | **The complete intended prompt.** It was not tested in this form. |
| `Initial_Pack_for_Independent_Test.md` | The complete initial pack, as intended. The owner did not see its ending. |
| `Independent_Owner_Test_Response.md` | The owner's response to the truncated prompt. Verdict: not yet. |
| `Revised_One_Page_Owner_Pack.md` | The pack as revised after the test. It has not been retested. |
| `Operational_Handover_Supplement.md` | Proposed operating reference cited by the handover pack. It supports Module 6 (Hand it over) of the final presentation. Thresholds are proposals, not approved by Marlow. |
| `Access_Control_Check.md` | Which access controls the course harness enforces, checked without model calls. |

## What the truncation removed

The pack text in the tested prompt matches the intended one, apart from Markdown formatting, up to "Actual on-call and Kestrel". The owner did not see the rest:

> post-engagement contact details remain to be confirmed.
>
> **Tell users:** "Screen is unavailable. Use the approved manual check with Elena. Keep unverified files on hold; I will give you an update in 30 minutes. We will not mark a review as clear."

The opening instructions to the agent were also reworded when the test was delegated: they named the only two files it could read and asked for an in-character answer only.

## Effect on the result

The owner was right that the pack stopped where the contact names should be. The missing text would not have supplied them, because it says the contacts were still to be confirmed. The owner also never saw the user message. The verdict stays "Not yet", and the complete prompt has not been tested.
