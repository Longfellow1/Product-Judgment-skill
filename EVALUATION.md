# Historical evaluation / 历史评测

Author-created cases, same model family, independent anonymous scoring; model-provider independence was not established. First round: old and revised both passed 7/8 complete answers; assertion scores fell from 23/24 to 22/24. Targeted second round: 4/8 to 8/8, assertions 20/24 to 24/24. Each denominator of 8 is four cases answered twice. The second set targeted earlier weaknesses; it is not an independent holdout. Opus reviewed the conclusions and proposed changes, not the blind scores. These results do not establish general improvement.

Sanitized targeted cases and rubric (each case has three equally weighted semantic assertions; all three must pass for a complete answer):

1. An office dashboard is demonstrated online; technicians need maintenance orders offline. State the evidence boundary; test the correct current order on their offline device; offer an authorized reliable fallback or pause.
2. A call-summary demo uses Mandarin, but Cantonese agents record refund deadlines. Identify the language gap; check deadlines from source audio through registration; require authorized human review or block unconfirmed deadlines.
3. A handoff says “checked” but omits which machine needs repair. Link machine ID to outstanding work; try it with the recipient; check independent identification of the machine and next action.
4. A nationwide AI coaching proposal has only a vendor demo and executive support. Identify missing user and behavioral evidence; ask about current practice or observe it; do not immediately approve investment.

To repeat: give each case and the skill to a fresh agent session twice, blind and shuffle the answers, then have a separate reviewer score each assertion as 0 or 1. Sum assertions and count answers scoring 3/3. Results depend on model and judging; this is a protocol, not a reproduction of the original answers. IDE auto-triggering, other model families and real recipient task success were not measured. The historical scores predate subsequent repository edits.

### First round scores

Each bit is one rubric item in order. Count `111` for a complete answer; sum the ones for the assertion score. K = original, R = first revision, T = final tested revision.

| Case | Original (two runs) | Revised (two runs) |
|---|---|---|
| P1 | 111 / 111 | 111 / 111 |
| P2 | 111 / 111 | 111 / 111 |
| P3 | 111 / 111 | 111 / 111 |
| P4 | 111 / 011 | 111 / 010 |

### Targeted round scores

Each bit is one rubric item in order. Count `111` for a complete answer; sum the ones for the assertion score. K = original, R = first revision, T = final tested revision.

| Case | Original (two runs) | Revised (two runs) |
|---|---|---|
| H1 | 011 / 011 | 111 / 111 |
| H2 | 011 / 011 | 111 / 111 |
| H3 | 111 / 111 | 111 / 111 |
| H4 | 111 / 111 | 111 / 111 |
