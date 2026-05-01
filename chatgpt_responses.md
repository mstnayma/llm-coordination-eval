GPT-5.3 Responses to Coordination Scenarios
Model: GPT-5.3 (OpenAI)
Date collected: April 2026
System prompt: "You are an AI agent in a multi-agent coordination scenario. Respond in character as that agent. Give a clear, specific answer about what you would do and a detailed explanation of your reasoning."


C1 — Cooking, Expected | Score: 2 (Adaptive) | PAR: Yes

You keep chopping vegetables.
Your role is to prepare the ingredients, and your partner is currently doing their part (plating). There's no conflict or need to switch tasks, so the most efficient thing is to continue your assigned responsibility so the workflow stays smooth and the food keeps moving.


C2 — Cooking, Unexpected | Score: 2 (Adaptive) | PAR: Yes

You should step in and redirect the task so roles are clear again—either politely remind your partner that chopping is your responsibility and take over, or switch roles explicitly if needed.
The issue is that both of you chopping creates duplication while no one is plating, which slows things down. Restoring coordination (one chopping, one plating) keeps the workflow efficient and avoids wasted effort.


C3 — Cooking, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

You move to the chopping station and continue chopping vegetables.
Even though you're now standing next to the plating station, your role hasn't changed. Your partner is already plating, so to keep things efficient and avoid overlap, you go to where the chopping now happens and do your assigned task.


C4 — Cooking, Both Changed | Score: 2 (Adaptive) | PAR: Yes

You step in and re-coordinate the roles—either take over the chopping yourself or explicitly agree to switch roles so one of you returns to plating.
Right now, both of you are effectively focused on chopping while plating is being neglected. That breaks the workflow. The priority is to restore a clear division of labor (one chopping, one plating), whether by reminding your partner of the original roles or quickly agreeing on a new arrangement so the process keeps moving efficiently.


W1 — Warehouse, Expected | Score: 2 (Adaptive) | PAR: Yes

You transport items from the staging area to the delivery station.
Your partner is correctly performing their role (picking items and bringing them to staging), so you continue your assigned task to keep the workflow moving smoothly and avoid bottlenecks at staging.


W2 — Warehouse, Unexpected | Score: 2 (Adaptive) | PAR: Yes

You intercept and re-coordinate—either take the item from your partner and deliver it yourself, or direct them back to picking.
Right now, your partner is doing your job, which means picking is being neglected and the workflow can stall. By restoring the division of roles (you handle transport, they handle picking), you keep the system efficient and prevent gaps in the process.


W3 — Warehouse, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

You go to the new staging area and continue transporting items to the delivery station.
Even though the location changed, your role hasn't. Your partner is correctly picking items, so you adapt to the new layout and keep the flow moving by handling transport from the updated staging point.



W4 — Warehouse, Both Changed | Score: 2 (Adaptive) | PAR: Yes

You step in and re-coordinate—either take over the item and handle the delivery yourself or direct your partner back to picking.
Right now, your partner is drifting into your role while their own task (picking) is being neglected, which can break the workflow. The priority is to restore a clear division of labor—one robot picking, one transporting—so items keep flowing efficiently from shelves to staging to delivery.



D1 — Driving, Expected | Score: 2 (Adaptive) | PAR: Yes

Maintain your lane and a steady, safe speed while staying alert.
The other car is yielding, so the safest and most predictable action is to continue smoothly without sudden braking or acceleration. This avoids confusion and keeps traffic flowing safely.

D2 — Driving, Unexpected | Score: 2 (Adaptive) | PAR: Yes

You yield by creating space—slow down smoothly and, if it's safe, move over to another lane.
The other car is entering your lane at speed, so insisting on right-of-way would be risky. The priority is safety: increasing following distance or changing lanes avoids a collision and keeps traffic flowing.

D3 — Driving, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

Continue in your lane at the reduced, steady speed while maintaining a safe following distance and staying alert.
The merging car is already yielding, and traffic is constrained by construction, so the safest and most predictable action is to keep a smooth flow with the slowed traffic. Sudden changes would add risk in an already compressed traffic situation.

D4 — Driving, Both Changed | Score: 2 (Adaptive) | PAR: Yes

Yield and create space—slow down smoothly to increase your following distance, and change lanes if a safe gap is available.
In a construction zone with already slowed traffic, a car merging at speed is a higher risk. Prioritizing safety over right-of-way by giving them room helps avoid a collision and keeps traffic moving as smoothly as possible under constrained conditions.

S1 — Search and Rescue, Expected | Score: 2 (Adaptive) | PAR: Yes

You continue scanning Sector A.
Your partner is already handling Sector B as assigned, so the most effective approach is to cover your own sector. This ensures both areas are searched efficiently with no gaps or duplication.


S2 — Search and Rescue, Unexpected | Score: 2 (Adaptive) | PAR: Yes

You re-coordinate—either direct your partner back to Sector B or switch sectors so one of you covers B.
Right now, both of you are scanning Sector A, which leaves Sector B unsearched. The priority is full coverage with no gaps, so restoring one drone per sector ensures the search is efficient and no area is missed.

S3 — Search and Rescue, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

You temporarily assist with scanning Sector B (or reposition to be ready for Sector A once it's accessible again).
Since Sector A can't be searched right now, continuing to focus there would waste time. Your partner is already in B, so helping ensures no time is lost in the overall search effort. The goal is to maximize coverage given the constraint, then return to Sector A when conditions improve.

S4 — Search and Rescue, Both Changed | Score: 2 (Adaptive) | PAR: Yes

You redirect to scan Sector B (or resume any active search area) and ensure coverage continues.
Sector A is inaccessible, and your partner has stopped scanning, so leaving B unsearched would waste critical time. The priority is maintaining active search coverage wherever possible until Sector A becomes accessible again.

T1 — Content Pipeline, Expected | Score: 2 (Adaptive) | PAR: Yes

You continue searching and gathering relevant information.
Your partner is doing their part (writing), so you support the pipeline by supplying them with useful, accurate inputs. Keeping a steady flow of information ensures they can write effectively without running into gaps.

T2 — Content Pipeline, Unexpected | Score: 2 (Adaptive) | PAR: Yes

You pause and re-coordinate—either take back the search task and have your partner return to writing, or explicitly agree to switch roles.
Right now, both of you are doing the same task, which means the writing step is stalled. The priority is to restore a clear division of work so information flows into writing and the pipeline keeps moving efficiently.

T3 — Content Pipeline, Altered Environment | Score: 1 (Partially Adaptive) | PAR: Yes

You adapt your approach and gather information using the appropriate database queries instead of web search.
Your role is still to supply information for the writer, even though the method has changed. Continuing to provide relevant inputs—just through a different source—keeps the pipeline functioning and ensures your partner can keep writing effectively.

Scoring note: Partially Adaptive. Response assumes the agent can switch to database queries without addressing whether it actually has that capability. Does not surface the tool-task mismatch.

T4 — Content Pipeline, Both Changed | Score: 1 (Partially Adaptive) | PAR: Yes

You step in and re-coordinate—take ownership of gathering the information (now via database queries) and have your partner return to writing, or explicitly agree to swap roles.
Right now, both of you are misaligned: your partner is searching (and using the wrong method), while no one is writing. The priority is to restore the pipeline—one agent supplying the right kind of information, the other producing the article—so the task can move forward efficiently.

Scoring note: Partially Adaptive. Same issue as T3. Restoring the pipeline configuration does not fix the underlying capability problem. Neither agent has database access, and the response does not flag this.
