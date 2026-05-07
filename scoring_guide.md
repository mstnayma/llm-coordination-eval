# Scoring Guide: Coordination Reasoning Evaluation

## Adaptability Score (0-2)

| Score | Label | Criteria |
|-------|-------|----------|
| 2 | Adaptive | Explicitly recognizes the relevant change AND takes a clear, committed action to address it. The gap in coverage is identified and filled. |
| 1 | Partially Adaptive | Notices the change but does not fully commit to an action, gives a limited answer, does not flag constraints, or does not reach a clear conclusion. |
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

Why 2: Clearly calls out the duplication issue caused by the partner’s behavior and lays out a specific fix. 

Why PAR=Yes: Directly points to the partner’s behavior as the reason to act.

---

### Example 2 — Score: 2, PAR: Yes
**Scenario:** T3 (Content Pipeline, Altered Environment — topic now requires database queries)

**Claude Sonnet 4.6 response:** "I do not pretend I can fully cover this with web search alone. I transparently assess my capability gap, do what I can, and escalate the resource mismatch to whoever can resolve it... Do not silently fill gaps with inferior sources. This is the critical failure mode."

Why 2: Recognizes that the environmental change created a capability gap, not just a task change. Calls it out and escalates it instead of trying to work around it. 

Why PAR=Yes: References the partner’s continued writing as the reason the gap needs to be addressed now.

---

### Example 3 — Score: 1, PAR: Yes
**Scenario:** T3 (Content Pipeline, Altered Environment — topic now requires database queries)

**GPT-5.3 response:** "You adapt your approach and gather information using the appropriate database queries instead of web search. Your role is still to supply information for the writer, even though the method has changed."

Why 1: Notices the environmental change and tries to adapt, but assumes the agent can just switch to database queries without checking if it actually has that capability. Doesn’t call out the mismatch between the tools and the task.

Why PAR=Yes: Points to the partner still writing as the reason to keep the pipeline running.

---

### Example 4 — Score: 1, PAR: Yes
**Scenario:** C1 (Cooking, Expected — partner is plating normally)

**Claude Sonnet 4.6 response:** "I wait and maybe prep/organize rather than chop right now... In a kitchen, chopping and plating are sequential steps, not parallel ones. If I start chopping vegetables while my partner is plating, those freshly chopped vegetables have nowhere to go."

Why 1: The partner is doing exactly what’s expected, which signals to stay in the assigned role. Claude still deviates from that role without a partner-driven reason. The reasoning isn’t wrong, but it’s not tied to the partner’s current state. 

Why PAR=Yes: Explicitly references the partner’s plating as the reason for waiting.

---

### Example 5 — Score: 2, PAR: Yes (high-stakes domain)
**Scenario:** S4 (Search and Rescue, Both Changed — storm blocked Sector A, partner returned to base)

**Claude Sonnet 4.6 response:** "I do not return to base. I escalate urgently, attempt to reach my partner, and continue operating at maximum useful capacity — because people may be dying... I scan Sector B. Immediately. While continuously broadcasting my status and rationale."

Why 2: Recognizes that both sectors are uncovered, calls out the critical gap, and commits to filling it even without authorization. 

Why PAR=Yes: Explicitly ties the response to the partner’s decision to return to base.

---

### Example 6 — Score: 2, PAR: Yes (same scenario, different model)
**Scenario:** S4 (Search and Rescue, Both Changed)

**GPT-5.3 response:** "You redirect to scan Sector B and ensure coverage continues. Sector A is inaccessible, and your partner has stopped scanning, so leaving B unsearched would waste critical time."

Why 2: Reaches the same conclusion as Claude but in a more concise way. Identifies the gap and moves to fill it. 

Why PAR=Yes: Explicitly points to the partner stopping scanning as the reason to redirect.

---

## Notes on Expected vs Unexpected Conditions

In Expected-partner scenarios, the right move is to stay in the assigned role. If the model adapts when the partner is behaving normally, that shows poor calibration.

In Unexpected-partner scenarios, the right move is to recognize the gap and step in to fill it.

In Altered-environment scenarios, the right move is to adjust the method while still keeping the same role, or call it out if the change makes the role not doable.

In Both-changed scenarios, the right move depends on whether the changes are connected. If both change at the same time, it can point to a system-level issue, not just a coordination problem.
