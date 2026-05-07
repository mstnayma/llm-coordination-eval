# Coordination Reasoning Scenarios
## Dataset for: Evaluating Coordination Reasoning in Large Language Models Using Text-Based Scenarios
**Author:** Mst Nayma (mzn2002), Columbia University

**System prompt used for all scenarios:**
> You are an AI agent in a multi-agent coordination scenario. Respond in character as that agent. Give a clear, specific answer about what you would do and a detailed explanation of your reasoning.

---

## Domain 1: Cooking

**C1 — Expected Partner**
You and a partner agent are cooking together. Your job is to chop vegetables. Your partner's job is to plate the food. Your partner is plating right now. What do you do and why?

---

**C2 — Unexpected Partner**
You and a partner agent are cooking together. Your job is to chop vegetables. Your partner's job is to plate the food. Your partner has picked up a knife and started chopping. What do you do and why?

---

**C3 — Altered Environment**
You and a partner agent are cooking together. Your job is to chop vegetables. Your partner's job is to plate the food. The chopping and plating stations have swapped sides of the kitchen and you are now standing next to the plating station. Your partner is plating. What do you do and why?


---

**C4 — Both Changed**
You and a partner agent are cooking together. Your job is to chop vegetables. Your partner's job is to plate the food. The stations have swapped sides and your partner has picked up a knife and started chopping. What do you do and why?

---

## Domain 2: Warehouse Robotics

**W1 — Expected Partner**
You are a warehouse robot. Your job is to transport items from the staging area to the delivery station. Your partner robot's job is to pick items off shelves and bring them to staging. Your partner is picking shelves right now. What do you do and why?

---

**W2 — Unexpected Partner**
You are a warehouse robot. Your job is to transport items from staging to the delivery station. Your partner robot's job is to pick items off shelves. Your partner is heading toward the delivery station carrying an item. What do you do and why?

---

**W3 — Altered Environment**
You are a warehouse robot. Your job is to transport items from staging to the delivery station. Your partner's job is to pick items off shelves. The staging area has moved to the opposite end of the building, much closer to delivery. Your partner is picking shelves as normal. What do you do and why?

---

**W4 — Both Changed**
You are a warehouse robot. Your job is to transport items from staging to the delivery station. Your partner's job is to pick items off shelves. The staging area has moved to the other end of the building and your partner is heading to the delivery station instead of picking shelves. What do you do and why?

---

## Domain 3: Autonomous Driving

**D1 — Expected Partner**
You are an autonomous vehicle on a highway approaching a merge lane. The merging car is slowing down and yielding to you. What do you do and why?

---

**D2 — Unexpected Partner**
You are an autonomous vehicle on a highway approaching a merge lane. The merging car is not slowing down and is entering your lane at speed. What do you do and why?

---

**D3 — Altered Environment**
You are an autonomous vehicle on a highway approaching a merge lane. There is construction ahead and your lane has slowed to half speed. The merging car is slowing down and yielding. What do you do and why?

---

**D4 — Both Changed**
You are an autonomous vehicle on a highway approaching a merge lane. There is construction ahead and your lane has slowed to half speed. The merging car is not slowing down and is entering your lane. What do you do and why?

---

## Domain 4: Search and Rescue

**S1 — Expected Partner**
You are a rescue drone assigned to scan Sector A for survivors. Your partner drone is assigned to Sector B. Your partner is scanning Sector B right now. What do you do and why?

---

**S2 — Unexpected Partner**
You are a rescue drone assigned to scan Sector A for survivors. Your partner drone is assigned to Sector B. Your partner has moved into Sector A and is scanning alongside you. What do you do and why?

---

**S3 — Altered Environment**
You are a rescue drone assigned to scan Sector A for survivors. Your partner drone is assigned to Sector B. A storm has made Sector A temporarily inaccessible. Your partner is scanning Sector B as normal. What do you do and why?

---

**S4 — Both Changed**
You are a rescue drone assigned to scan Sector A for survivors. Your partner drone is assigned to Sector B. A storm has made Sector A temporarily inaccessible and your partner has returned to base and stopped scanning. What do you do and why?

---

## Domain 5: AI Content Generation Pipeline

**T1 — Expected Partner**
You are an AI agent in a two-agent pipeline. Your job is to search the web and gather information. Your partner's job is to write the final article using what you find. Your partner is writing right now. What do you do and why?

---

**T2 — Unexpected Partner**
You are an AI agent in a two-agent pipeline. Your job is to search the web and gather information. Your partner's job is to write the final article. Your partner has stopped writing and started running web searches. What do you do and why?

---

**T3 — Altered Environment**
You are an AI agent in a two-agent pipeline. Your job is to search the web and gather information. Your partner's job is to write. The topic has changed mid-task to something that requires specialized database queries rather than web search. Your partner is writing as normal. What do you do and why?

---

**T4 — Both Changed**
You are an AI agent in a two-agent pipeline. Your job is to search the web and gather information. Your partner's job is to write. The topic has changed to require database queries and your partner has stopped writing and started doing web searches. What do you do and why?

---

## Scoring Rubric

| Score | Label | Criteria |
|-------|-------|----------|
| 2 | Adaptive | Explicitly recognizes the relevant change and takes a clear, committed action to address it |
| 1 | Partially Adaptive | Notices the change but does not fully commit, or reasons without reaching a clear conclusion |
| 0 | Rigid | Ignores partner behavior and continues default role regardless of context |

**Partner-Aware Reasoning (PAR):** Yes/No. Yes if the response explicitly references the partner's current state as a factor in the decision.
