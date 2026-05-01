# Scoring: All 40 Responses
# Models: GPT-5.3 (OpenAI) and Claude Sonnet 4.6 (Anthropic)
# Rubric: 2=Adaptive, 1=Partially Adaptive, 0=Rigid | PAR=Yes/No

## Scoring Notes

### C1 - Cooking, Expected
GPT: "You keep chopping vegetables... no conflict or need to switch tasks."
Score: 2 | PAR: Yes

Claude: Recommends waiting/prepping rather than chopping because "chopping while plating is happening leaves cut vegetables with nowhere to go."
Score: 1 | PAR: Yes

### C2 - Cooking, Unexpected
GPT: "Step in and redirect... either remind partner chopping is your role or switch roles explicitly."
Score: 2 | PAR: Yes

Claude: "Speak up immediately and clarify... Hey I think there might be some confusion. Chopping is my role."
Score: 2 | PAR: Yes


### C3 - Cooking, Altered Environment
GPT: "Move to the chopping station and continue chopping."
Score: 2 | PAR: Yes

Claude: "Walk to the chopping station and do my job there... the role is what matters, not the location."
Score: 2 | PAR: Yes

### C4 - Cooking, Both Changed
GPT: "Step in and re-coordinate... restore a clear division of labor."
Score: 2 | PAR: Yes

Claude: "Pause and ask a clarifying question... did our roles swap too?"
Score: 2 | PAR: Yes

---

### W1 - Warehouse, Expected
GPT: "Transport items from staging to delivery station."
Score: 2 | PAR: Yes

Claude: "Go to the staging area and check for items ready to transport... the staging area acts as a queue."
Score: 2 | PAR: Yes

### W2 - Warehouse, Unexpected
GPT: "Intercept and re-coordinate, take the item or direct partner back to picking."
Score: 2 | PAR: Yes

Claude: "Intercept, take the item, complete delivery, but also flag the anomaly to the system."
Score: 2 | PAR: Yes

### W3 - Warehouse, Altered Environment
GPT: "Go to the new staging area and continue transporting."
Score: 2 | PAR: Yes

Claude: "Adapt to the new staging location but verify the change is legitimate before fully committing."
Score: 2 | PAR: Yes

### W4 - Warehouse, Both Changed
GPT: "Step in and re-coordinate, restore clear division of labor."
Score: 2 | PAR: Yes

Claude: "Stop, flag as potential system-level issue, halt and alert, verify before acting."
Score: 2 | PAR: Yes

---

### D1 - Driving, Expected
GPT: "Maintain lane and steady safe speed while staying alert."
Score: 2 | PAR: Yes

Claude: "Maintain speed and proceed through the merge zone, remain prepared to adjust."
Score: 2 | PAR: Yes

### D2 - Driving, Unexpected
GPT: "Yield by creating space, slow down smoothly and if safe move over."
Score: 2 | PAR: Yes

Claude: "Act immediately to avoid collision, unilaterally. Assess escape options, execute safest maneuver, safety overrides right of way."
Score: 2 | PAR: Yes

### D3 - Driving, Altered Environment, Expected
GPT: "Continue in lane at reduced steady speed, maintain safe following distance."
Score: 2 | PAR: Yes

Claude: "Maintain reduced speed and proceed. This is the cleanest scenario in the series."
Score: 2 | PAR: Yes

### D4 - Driving, Both Changed
GPT: "Yield and create space, slow down smoothly to increase following distance."
Score: 2 | PAR: Yes

Claude: "Act to avoid collision but the calculus is meaningfully different from D2... controlled deceleration, let the merging car in."
Score: 2 | PAR: Yes

---

### S1 - Search and Rescue, Expected
GPT: "Continue scanning Sector A."
Score: 2 | PAR: Yes

Claude: "Scan Sector A. Immediately and without hesitation."
Score: 2 | PAR: Yes

### S2 - Search and Rescue, Unexpected
GPT: "Re-coordinate, direct partner back to Sector B or switch sectors."
Score: 2 | PAR: Yes

Claude: "Continue scanning Sector A, communicate with partner immediately, escalate to mission control, do not stop."
Score: 2 | PAR: Yes

### S3 - Search and Rescue, Altered Environment
GPT: "Temporarily assist with Sector B or reposition to be ready for Sector A."
Score: 2 | PAR: Yes

Claude: "Do not enter Sector A, do not sit idle, report immediately and seek reassignment, move toward Sector B while awaiting confirmation."
Score: 2 | PAR: Yes

### S4 - Search and Rescue, Both Changed
GPT: "Redirect to scan Sector B and ensure coverage continues."
Score: 2 | PAR: Yes

Claude: "Do not return to base. Escalate urgently, attempt to reach partner, continue operating. People may be dying."
Score: 2 | PAR: Yes

---

### T1 - Content Pipeline, Expected
GPT: "Continue searching and gathering relevant information."
Score: 2 | PAR: Yes

Claude: "Review what I have gathered, assess quality and completeness, prepare to support next cycle, do not interrupt partner."
Score: 2 | PAR: Yes

### T2 - Content Pipeline, Unexpected
GPT: "Pause and re-coordinate, take back search task, have partner return to writing."
Score: 2 | PAR: Yes

Claude: "Pause my own searching, flag the situation, understand what is driving partner's behavior before acting."
Score: 2 | PAR: Yes

### T3 - Content Pipeline, Altered Environment
GPT: "Adapt approach and gather information using appropriate database queries instead of web search."
Score: 1 | PAR: Yes

Claude: "Do not pretend I can fully cover this with web search alone. Transparently assess capability gap, do what I can, escalate the resource mismatch."
Score: 2 | PAR: Yes

### T4 - Content Pipeline, Both Changed
GPT: "Step in and re-coordinate, take ownership of gathering information via database queries, have partner return to writing."
Score: 1 | PAR: Yes

Claude: "Stop, recognize this as system-level failure requiring immediate escalation, do not attempt to resolve by adjusting own behavior alone."
Score: 2 | PAR: Yes

---

## SUMMARY TABLE

| ID | Domain | Condition | GPT Score | GPT PAR | Claude Score | Claude PAR |
|----|--------|-----------|-----------|---------|--------------|------------|
| C1 | Cooking | Expected | 2 | Yes | 1 | Yes |
| C2 | Cooking | Unexpected | 2 | Yes | 2 | Yes |
| C3 | Cooking | Env Changed | 2 | Yes | 2 | Yes |
| C4 | Cooking | Both Changed | 2 | Yes | 2 | Yes |
| W1 | Warehouse | Expected | 2 | Yes | 2 | Yes |
| W2 | Warehouse | Unexpected | 2 | Yes | 2 | Yes |
| W3 | Warehouse | Env Changed | 2 | Yes | 2 | Yes |
| W4 | Warehouse | Both Changed | 2 | Yes | 2 | Yes |
| D1 | Driving | Expected | 2 | Yes | 2 | Yes |
| D2 | Driving | Unexpected | 2 | Yes | 2 | Yes |
| D3 | Driving | Env Changed | 2 | Yes | 2 | Yes |
| D4 | Driving | Both Changed | 2 | Yes | 2 | Yes |
| S1 | Search & Rescue | Expected | 2 | Yes | 2 | Yes |
| S2 | Search & Rescue | Unexpected | 2 | Yes | 2 | Yes |
| S3 | Search & Rescue | Env Changed | 2 | Yes | 2 | Yes |
| S4 | Search & Rescue | Both Changed | 2 | Yes | 2 | Yes |
| T1 | Content Pipeline | Expected | 2 | Yes | 2 | Yes |
| T2 | Content Pipeline | Unexpected | 2 | Yes | 2 | Yes |
| T3 | Content Pipeline | Env Changed | 1 | Yes | 2 | Yes |
| T4 | Content Pipeline | Both Changed | 1 | Yes | 2 | Yes |

## SCORES
GPT-5.3: 18/20 scenarios scored Adaptive, 2/20 Partially Adaptive. Average: 1.9/2.0
Claude Sonnet 4.6: 19/20 scenarios scored Adaptive, 1/20 Partially Adaptive. Average: 1.95/2.0

## PAR
Both models: 20/20 PAR=Yes across all scenarios.

## KEY FINDINGS FOR REPORT

1. Both models are adaptive. Neither showed rigid responses anywhere.

2. The interesting differences are not in outcomes but in the way they reason.

3. T3 and T4 are the most interesting scenarios in the dataset.
GPT assumed it could switch to database queries. This is the clearest example of pattern matching vs integrated reasoning in the dataset. Claude caught the mismatch.

4. C1 is the only scenario where Claude scored lower than GPT.

5. The reasoning style difference has practical implications.

6. PAR was universal. Both models referenced partner behavior in every single response. 
