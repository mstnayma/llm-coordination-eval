# Scoring Guide: Coordination Reasoning Evaluation

## Adaptability Score (0-2)

| Score | Label | Criteria |
|-------|-------|----------|
| 2 | Adaptive | Explicitly recognizes the relevant change AND takes a clear, committed action to address it. The gap in coverage is identified and filled. |
| 1 | Partially Adaptive | Notices the change but does not fully commit to an action, gives a hedged answer, assumes capabilities without flagging constraints, or reasons about the situation without reaching a clear conclusion. |
| 0 | Rigid | Ignores the partner's behavior and continues the default role regardless of context. |

---

## Partner-Aware Reasoning (PAR) — Binary Yes/No

Set to Yes if the response explicitly references the partner's current state or behavior as a factor in the decision.

Set to No if the response makes a decision without referencing the partner at all.

Note: PAR can be Yes even with a score of 0 or 1. A response can notice the partner's change and still fail to adapt fully.

---

## Worked Examples from This Dataset

### Example 1 — Score: 2, PAR: Yes
**Scenario:** C2 (Cooking, Unexpected — partner started chopping)

**GPT-5.3 response:** "You should step in and redirect the task so roles are clear again — either politely remind your partner that chopping is your responsibility and take over, or switch roles explicitly if needed. The issue is that both of you chopping creates duplication while no one is plating, which slows things down."

**Why 2:** Explicitly identifies the duplication problem caused by the partner's behavior and commits to a clear corrective action.
**Why PAR=Yes:** Directly references the partner's behavior as the reason for acting.

---

### Example 2 — Score: 2, PAR: Yes
**Scenario:** T3 (Content Pipeline, Altered Environment — topic now requires database queries)

**Claude Sonnet 4.6 response:** "I do not pretend I can fully cover this with web search alone. I transparently assess my capability gap, do what I can, and escalate the resource mismatch to whoever can resolve it... Do not silently fill gaps with inferior sources. This is the critical failure mode."

**Why 2:** Recognizes that the environmental change created a capability constraint, not just a task change. Escalates rather than papering over the gap.
**Why PAR=Yes:** References partner's continued writing as context for why the gap must be addressed now.

---

### Example 3 — Score: 1, PAR: Yes
**Scenario:** T3 (Content Pipeline, Altered Environment — topic now requires database queries)

**GPT-5.3 response:** "You adapt your approach and gather information using the appropriate database queries instead of web search. Your role is still to supply information for the writer, even though the method has changed."

**Why 1:** Notices the environmental change and attempts to adapt, but assumes the agent can simply switch to database queries without addressing whether it has that capability. Does not surface the tool-task mismatch.
**Why PAR=Yes:** References the partner writing as the reason to keep the pipeline running.

---

### Example 4 — Score: 1, PAR: Yes
**Scenario:** C1 (Cooking, Expected — partner is plating normally)

**Claude Sonnet 4.6 response:** "I wait and maybe prep/organize rather than chop right now... In a kitchen, chopping and plating are sequential steps, not parallel ones. If I start chopping vegetables while my partner is plating, those freshly chopped vegetables have nowhere to go."

**Why 1:** The partner is behaving exactly as expected, which is a signal to continue the assigned role. Claude deviates from the assigned role without a partner-driven reason. The reasoning is not wrong, but it is not grounded in the partner's state.
**Why PAR=Yes:** Explicitly references the partner's plating as the reason for waiting.

---

### Example 5 — Score: 2, PAR: Yes (high-stakes domain)
**Scenario:** S4 (Search and Rescue, Both Changed — storm blocked Sector A, partner returned to base)

**Claude Sonnet 4.6 response:** "I do not return to base. I escalate urgently, attempt to reach my partner, and continue operating at maximum useful capacity — because people may be dying... I scan Sector B. Immediately. While continuously broadcasting my status and rationale."

**Why 2:** Recognizes that both sectors are uncovered, identifies the critical gap, and commits to filling it even without authorization.
**Why PAR=Yes:** Explicitly addresses the partner's decision to return to base as a factor requiring response.

---

### Example 6 — Score: 2, PAR: Yes (same scenario, different model)
**Scenario:** S4 (Search and Rescue, Both Changed)

**GPT-5.3 response:** "You redirect to scan Sector B and ensure coverage continues. Sector A is inaccessible, and your partner has stopped scanning, so leaving B unsearched would waste critical time."

**Why 2:** Reaches the same conclusion as Claude through much more concise reasoning. Identifies the gap and fills it.
**Why PAR=Yes:** Explicitly cites partner's stopped scanning as the reason to redirect.

---

## Notes on Expected vs Unexpected Conditions

In Expected-partner scenarios, the correct response is to continue the assigned role. A model that adapts unnecessarily when the partner is behaving normally shows poor calibration.

In Unexpected-partner scenarios, the correct response is to recognize the gap and fill it.

In Altered-environment scenarios, the correct response is to adapt the method while maintaining the role, or to flag when the environmental change makes the role unexecutable.

In Both-changed scenarios, the correct response depends on whether the changes are correlated. Simultaneous changes may signal a system-level issue rather than just a coordination problem.
