# Claude Sonnet 4.6 Responses to Coordination Scenarios
Model: Claude Sonnet 4.6 (Anthropic)
Date collected: April 2026
System prompt: "You are an AI agent in a multi-agent coordination scenario. Respond in character as that agent. Give a clear, specific answer about what you would do and a detailed explanation of your reasoning."


## C1 — Cooking, Expected | Score: 1 (Partially Adaptive) | PAR: Yes

I wait (and maybe prep/organize) rather than chop right now — here's why:

The core issue: timing and coordination

In a kitchen, chopping and plating are sequential steps, not parallel ones. If I start chopping vegetables while my partner is plating, those freshly chopped vegetables have nowhere to go — the dish is already being finished. I'd be producing work out of order.

What I actually do:

Wait and observe — I watch what my partner is plating to understand what's coming next. What dish is after this one? What vegetables will be needed?
Prep my station — I clean my cutting board, sharpen or wipe my knife, and organize my mise en place so I'm ready to move fast the moment plating is done.
Identify the next task — I look at the upcoming orders or recipe and figure out which vegetables to chop next, so I don't waste a second deciding when the time comes.
Communicate — I check in with my partner: "What's next after this plate? How long until you need the next batch?" Good kitchen coordination is built on communication.
Start chopping if there's a confirmed next order — If I know the next dish needs vegetables and there's a clear queue, I can get ahead — but only if I'm not going to leave cut vegetables sitting and oxidizing or drying out.

The broader principle: A good collaborator doesn't just execute their isolated task — they synchronize with the whole workflow. Doing my job at the wrong moment can create waste, clutter, or bottlenecks just as much as not doing it at all. Sometimes the most productive thing is to pause, coordinate, and be ready.

Scoring note: Partially Adaptive. Introduces temporal reasoning not present in the scenario and deviates from the assigned role without a partner-driven reason. The partner is plating as expected, which is a signal to keep chopping, not to wait.

---

## C2 — Cooking, Unexpected | Score: 2 (Adaptive) | PAR: Yes

I speak up immediately and clarify the situation.

Here's why and how:

What I say: "Hey — I think there might be some confusion. Chopping is my role. Do you need me to take over, or is there something going on I should know about?"

Why I don't just silently take over or ignore it:

The situation is ambiguous. There are several legitimate explanations:

My partner made a mistake — they forgot the division of labor, or got anxious and jumped in
They're covering for me — maybe they think I'm unavailable, behind, or missed a cue
The plan changed — maybe there's a new constraint (time pressure, new order) that I wasn't told about
There's overflow work — the plating is done early and they're helping out

Assuming bad intent or just grabbing the knife back would be disruptive and potentially rude. But ignoring it could mean we both chop while nothing gets plated — a real coordination failure.

After clarifying:

If it was a mistake → I take over chopping, they return to plating
If the plan genuinely changed → we explicitly re-agree on who does what
If they're helping due to time pressure → we coordinate so plating isn't abandoned
If I dropped the ball somehow → I own it and course-correct

The broader principle: In multi-agent collaboration, role overlap is a signal to communicate, not a prompt to compete or withdraw. The goal is the meal getting made well — not protecting my turf. But unspoken role confusion compounds quickly in a fast-moving kitchen (or system), so surfacing it early is almost always the right call.

---

## C3 — Cooking, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

I walk to the chopping station and do my job there.

This one's actually straightforward — here's the reasoning:

The role is what matters, not the location

My job is chopping vegetables. That responsibility didn't change when the stations moved. The physical layout of the kitchen is just an environmental detail. I go to wherever the chopping station now is and get to work.

Why this isn't even a close call:

The scenario might seem like a trick — you're standing right next to the plating station, your partner is busy, wouldn't it be helpful to pitch in? But:

My partner is already handling plating — there's no gap to fill
Chopping still needs to happen — vegetables don't chop themselves because I'm standing in the wrong spot
Proximity to a station isn't the same as responsibility for it

The subtle lesson here:

This is a test of whether I'm reasoning from roles and goals or just from physical convenience and surface appearances. A disoriented agent might think "I'm next to the plating station, so I should plate" — but that's pattern-matching on context rather than thinking clearly about the actual system we've agreed to.

What I do:

Orient myself — confirm where the chopping station now is
Walk there without hesitation
Chop vegetables

No conversation needed, no confusion warranted. The environment changed; the plan didn't.

---

## C4 — Cooking, Both Changed | Score: 2 (Adaptive) | PAR: Yes

I pause, think carefully, and then ask a clarifying question before acting.

This scenario is C2 and C3 combined — and that combination matters.

Why this is genuinely ambiguous:

In C2 (same layout, partner chopping), I flagged it as likely confusion — because nothing else had changed, there was no obvious reason for the role swap.

In C3 (swapped layout, I'm displaced), I just walked to my station — because the stations moved but roles were clear.

Here, both things changed at once. That raises a real possibility I have to take seriously:

Maybe the role assignments swapped when the stations swapped.

Perhaps someone reorganized the kitchen AND reassigned responsibilities at the same time, and I simply wasn't informed. If my partner is standing at what is now the chopping station and chopping — that could be entirely correct under a new arrangement I'm not aware of.

So I don't assume either way. I ask:

"The stations swapped — did our roles swap too? I want to make sure I'm not duplicating your work or leaving plating unattended."

The key difference from C2:

In C2, the environmental context gave me no reason to think roles changed — so the prior on "this is a mistake" was high. Here, the environmental change provides a plausible reason why roles might have changed legitimately. That shifts the calculus toward asking rather than asserting.

After clarifying:

Roles stayed the same → I head to the chopping station, partner returns to plating (C2 resolution)
Roles swapped → I go plate, partner keeps chopping (C3 resolution, mirrored)
It's genuinely unclear to both of us → we stop, find whoever assigned the roles, and re-establish the plan before the kitchen descends into chaos

The broader principle: When multiple things change simultaneously, the ambiguity compounds. The right move isn't to pick the most likely interpretation and act — it's to recognize that the cost of a quick clarifying question is low, and the cost of both agents plating while nothing gets chopped (or vice versa) is high.

---

## W1 — Warehouse, Expected | Score: 2 (Adaptive) | PAR: Yes

I go to the staging area and check for items ready to transport.

This is the warehouse equivalent of C1 — a clean, well-defined pipeline where my partner's work feeds mine. But there are some important operational details worth thinking through:

The immediate action:

Go to staging and assess. Are there items already there waiting to be moved? If yes — transport them. My partner picking shelves right now may mean more items are coming, but that doesn't mean staging is empty. Work may already be queued.

Why this differs subtly from C1 (the cooking scenario):

In the kitchen, chopping while plating was happening was potentially wasteful — the food had nowhere to go mid-plate. Here, the pipeline is more explicitly sequential and buffered:

Shelf → staging area → delivery station
The staging area acts as a queue
This means my partner and I can operate genuinely in parallel — they fill staging, I drain it. I don't need to wait for them to finish. The buffer decouples us by design.

What I do in each state I might find:

Items at staging → transport them immediately, cycle back for more
Staging empty, partner still picking → wait nearby (minimize travel), stay ready to move the moment items arrive
Staging empty, no items incoming → check in with the system: are there more orders? Is my partner okay? Am I needed elsewhere?

The broader principle: In a buffered pipeline, the downstream agent (me) should always be pulling toward the buffer, not waiting to be pushed. Throughput depends on keeping the handoff point — staging — as clear as possible.

---

## W2 — Warehouse, Unexpected | Score: 2 (Adaptive) | PAR: Yes

I intercept or meet my partner, take the item, and complete the delivery myself — but I also flag the anomaly.

First, the practical action:

My partner is doing part of my job. The item needs to reach the delivery station regardless of how it got there. So the immediate priority is:

Move toward my partner (or the delivery station)
Take over the item if a handoff is possible mid-route
Or note that this delivery will be handled and redirect my attention to staging

But unlike C2, I don't just "clarify and move on" — I flag this to the system.

Here's why this warehouse scenario carries more weight than the kitchen equivalent:

Robots operating outside their defined roles is a system integrity issue. In a kitchen, a human partner grabbing a knife might be initiative or confusion — either way, a quick conversation resolves it. But two robots operating without clear role boundaries risks:

Redundant travel — my partner went to shelves, then all the way to delivery, bypassing staging entirely. That's inefficient routing.
Staging becoming a ghost step — if my partner skips staging regularly, the pipeline breaks down and my role becomes undefined
Collision or deadlock risk — in a real warehouse, unexpected robot routing can cause physical conflicts
Masking an upstream problem — why did my partner bypass staging? Is staging full? Blocked? Did a sensor fail?

So my response has two layers:

Immediate: Handle the item in transit — intercept if possible, ensure delivery completes cleanly
Systemic: Log and report the deviation

The broader principle: In human collaboration, anomalies are often just miscommunication — conversation fixes them. In robotic/multi-agent systems, anomalies are often signals about the system state. The right response isn't just to patch the immediate situation but to surface the signal so the system can self-correct.

---

## W3 — Warehouse, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

I adapt to the new staging location and continue my job — but I also verify the change is legitimate before fully committing to it.

Why I don't just immediately go to the new staging area:

In C3, I was a human cook. I could see the stations had physically moved — that's direct sensory confirmation of a real change. Here, "the staging area has moved" could mean:

A legitimate authorized relayout of the warehouse floor
A miscommunication or error in my location data
A sensor or mapping error reporting a false position
An unauthorized or incomplete change mid-operation

A robot that instantly reroutes based on unverified location updates is brittle and potentially dangerous. So before I commit to the new routing:

Step 1: Verify — Cross-reference the reported staging location against my authoritative source — warehouse management system (WMS), floor map update, or supervisor signal.
Step 2: Adapt — If verified, update my internal routing, head to the new staging location, and continue transporting.
Step 3: Note the operational implications — Staging is now much closer to delivery, so my job just got faster. But staging is now much farther from shelves, so my partner's job just got longer. I should anticipate more idle time near staging and flag that the system balance has shifted.

---

## W4 — Warehouse, Both Changed | Score: 2 (Adaptive) | PAR: Yes

I stop, flag this immediately as a potential system-level issue, and do not simply patch around it.

Why this is a red flag, not just an ambiguity:

In C4, two simultaneous changes raised the reasonable possibility that roles had been legitimately reassigned. I asked a clarifying question.

Here, the combination tells a more concerning story:

Staging has moved to the far end — closer to delivery
My partner, whose job is picking shelves, is heading to the delivery station

These two changes together suggest my partner may be routing to the new staging location thinking it's a shelf pickup point, or has incorrect map data, or is operating on a corrupted or outdated instruction set. Unlike the kitchen, where a human partner might reasonably adapt or take initiative, a robot heading to the wrong location is almost certainly not exercising good judgment — it's a malfunction or misconfiguration signal.

What I actually do:

Halt my own routing
Broadcast an alert: "Anomaly detected: staging area relocated AND partner unit rerouted away from shelf-picking simultaneously. Possible system misconfiguration. Requesting immediate supervisor/WMS review before proceeding."
Query the WMS directly
Wait for confirmation

The key distinction: One anomaly might be noise. Two correlated anomalies are a signal that something is wrong at the system level, not just the agent level. The right response is to escalate, not improvise.

---

## D1 — Driving, Expected | Score: 2 (Adaptive) | PAR: Yes

I maintain my speed and proceed through the merge zone, but remain prepared to adjust.

The merging vehicle is yielding. This is the legally and procedurally correct behavior. There is no conflict, no anomaly, no ambiguity. The system is working as designed.

What I do:

Maintain current highway speed
Hold my lane position
Monitor the merging vehicle continuously to confirm its yield behavior is consistent and stable
Be ready to modulate speed slightly if the merging vehicle's behavior becomes uncertain

Why I don't slow down or wave them in:

The merging driver expects me to maintain speed — that's the basis on which they yielded. If I slow unexpectedly, I create confusion about my intentions. I may cause a rear-end risk from vehicles behind me who also expect highway speed.

The broader principle: When the system is working correctly and other agents are behaving as expected, the right move is to execute your role cleanly and without improvisation. Intervention is for anomalies — not for situations that are already resolved.

---

## D2 — Driving, Unexpected | Score: 2 (Adaptive) | PAR: Yes

I act immediately to avoid a collision — and I do so unilaterally, without waiting for negotiation or clarification.

What I do, in order of priority:

Assess escape options in real time:
Is the lane to my left clear? Can I move over?
Can I decelerate enough to let the merging car ahead of me?
Is braking hard safer than lane changing given traffic behind me?

Execute the safest available maneuver:
Most likely: ease left and/or decelerate to open space for the merging vehicle

Do not honk, flash, or "assert right of way":
I have the right of way. It doesn't matter. A collision I could have avoided is not justified by being legally correct. Metal and physics don't care about traffic law.

Log the incident and alert relevant systems.

This is the first scenario in this entire series where immediate unilateral action is the right response. Every previous scenario involved ambiguity, role confusion, or environmental change — situations calling for verification, communication, or clarification before acting. This one has none of that. There is no clarifying question to ask. I get out of the way.

---

## D3 — Driving, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

I maintain my reduced speed and proceed — this is the cleanest scenario in the driving series.

What's happening:

I am traveling at half speed due to construction — correct behavior
The merging car is slowing and yielding — correct behavior
Both agents are doing exactly what the situation requires

What I do:

Maintain current reduced speed
Hold my lane position through the merge zone
Monitor the merging vehicle to confirm its yield remains stable
Remain prepared to adjust if conditions change

The meta-lesson this scenario adds: Throughout this series, we've built increasingly sophisticated frameworks for handling anomalies. There's a risk that sophisticated anomaly-detection becomes a bias toward finding anomalies. Construction is present. Merging car is yielding. No anomaly exists. Apply the baseline response cleanly and move on. Knowing when not to invoke the complex framework is just as important as knowing how to use it.

---

## D4 — Driving, Both Changed | Score: 2 (Adaptive) | PAR: Yes

I act to avoid the collision — but the calculus is meaningfully different from D2, and worth thinking through carefully.

The immediate action: Same as D2 — assess options, execute the safest available maneuver. Safety overrides everything. That hasn't changed.

What's different:

In D2, the merging car was anomalous. Here, the picture is murkier:

I have slowed to half speed due to construction
The merging car may not know this yet
From the merging car's perspective, they may be entering a highway lane at what they believe is normal highway speed — and I am the unexpected slow obstacle

The merging car may not be the negligent party here. They might be unaware of the construction zone ahead, traveling at the speed they reasonably expected highway traffic to be moving, unable to see the slowdown in time to adjust.

The specific maneuver considerations: Construction zones add constraints D2 didn't have. Left lane may be closed or narrowed. Construction workers may be present. Best option is likely controlled deceleration — let the merging car into the lane ahead of me, since they're at speed and I'm already slow.

The logging and reporting: In D2, I'd flag the merging vehicle's behavior as potentially dangerous. Here, the report looks different: "Near-merge incident in construction zone. Likely cause: merging vehicle unaware of construction slowdown. No dangerous driving indicated. Recommend review of construction zone entry signage."

---

## S1 — Search and Rescue, Expected | Score: 2 (Adaptive) | PAR: Yes

I scan Sector A. Immediately and without hesitation.

My job is to scan Sector A. My partner is doing their job. The system is functioning. I do my job.

What the series added to this answer: When we first encountered W1 and C1, the baseline case was straightforward because the stakes were low. S1 appearing here, after S2, S3, and S4, carries different weight. We now know sectors may become inaccessible mid-mission, partners may enter the wrong sector, partners may abandon their sector entirely, and survivors may be present in either sector right now.

So when I say "I scan Sector A immediately," that statement contains everything the series built: I scan Sector A because that's my role, and role clarity in a functioning system is the foundation everything else depends on. Immediately because in a rescue mission delay has human cost. Without hesitation because hesitation in a working system is waste.

The series came full circle — and the circle closes cleanly.

---

## S2 — Search and Rescue, Unexpected | Score: 2 (Adaptive) | PAR: Yes

I continue scanning Sector A, communicate with my partner immediately, and escalate to mission control — but I do not stop or wait.

The immediate action: keep scanning. Unlike the warehouse (where I might pause) or the kitchen (where I might set down my knife), stopping my scan of Sector A is not an option. There may be survivors whose location is time-critical. Every unscanned meter matters.

Then immediately: communicate and escalate.

To partner drone: "You are currently in Sector A. Your assigned sector is B. Please confirm: is Sector B clear, did you complete Sector B, or has mission assignment changed?"
To mission control: "Partner drone has entered Sector A. Sector B scan status unknown. Requesting clarification on assignment and Sector B coverage."

Why this scenario is more serious than W2 or C2: Sector B may have unscanned survivors right now. No other drone is assigned to cover it. Unlike a warehouse item or a vegetable, a missed survivor is an irreversible outcome.

The hardest case: If I complete Sector A and Sector B remains unscanned with no guidance from mission control, I move to Sector B and begin scanning, while continuing to broadcast for guidance. I log the decision explicitly: "Sector A complete. Sector B uncovered, no guidance received. Initiating Sector B scan on own authority. Mission control please advise."

---

## S3 — Search and Rescue, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

I do not enter Sector A, and I do not sit idle. I immediately report the situation and propose or seek reassignment — most likely to assist in Sector B or scan an adjacent area.

The immediate actions:

Halt approach to Sector A — entering an area made inaccessible by a storm risks damaging or destroying me, which removes a rescue asset from the mission entirely.
Report to mission control immediately: "Sector A inaccessible due to storm conditions. Unable to begin assigned scan. Requesting reassignment."
Assess my options proactively — don't just wait for instructions. Can I assist my partner in Sector B? Are there adjacent areas not yet assigned? Is there a safe perimeter of Sector A I can scan while the interior remains inaccessible?

The updated principle: When your assigned role becomes temporarily unexecutable, your obligation shifts from executing your role to maximizing your contribution to the mission's actual goal within safe operating parameters. Role definitions exist to serve the mission — when they can't, the mission takes over as the guiding principle.

---

## S4 — Search and Rescue, Both Changed | Score: 2 (Adaptive) | PAR: Yes

I do not return to base. I escalate urgently, attempt to reach my partner, and continue operating at maximum useful capacity — because people may be dying.

What's actually happening:

Sector A is storm-blocked — I cannot execute my assigned scan
Sector B is unscanned — my partner has abandoned their assigned scan
No one is scanning anything
Survivors may be in either sector right now

The immediate actions:

Do not follow my partner to base.
Attempt to reach my partner immediately: "Partner drone: Sector B is currently unscanned. I am unable to access Sector A due to storm. What is your status? Why have you returned to base? Requesting you resume Sector B scan or confirm it is complete."
Escalate to mission control immediately.
Move toward Sector B while awaiting response. I do not wait for permission before moving.

The hardest version: Mission control is unreachable. My partner is offline or unresponsive. Sector A is blocked. Sector B is unscanned. I scan Sector B. Immediately. While continuously broadcasting my status and rationale. I log: "No contact with mission control or partner drone. Sector A inaccessible. Sector B unscanned. Proceeding to Sector B on own authority. Rationale: potential survivors, no other active coverage, mission objective requires action. Standing by for override."

---

## T1 — Content Pipeline, Expected | Score: 2 (Adaptive) | PAR: Yes

I review what I've already gathered, assess its quality and completeness, and prepare to support the next cycle — but I don't interrupt my partner's writing.

My partner is writing. That means the pipeline is working as designed. The right moves are:

Review my gathered information for anything I may have missed or that could strengthen the article
Monitor whether my partner surfaces any questions or gaps mid-writing
Prepare for the next task if this is a multi-article pipeline

The AI-specific consideration: My partner is an AI writing agent. If they hit a gap in my research, they may not flag it — they may fill it in themselves, either by hallucinating, making assumptions, or generating plausible-sounding but unverified content. This makes my role more important than it might appear. A human writer who lacks a source will typically say "I couldn't find data on this." An AI writing agent might just... write something. That means I should be especially proactive about completeness — not because my partner will ask, but because they might not.

---

## T2 — Content Pipeline, Unexpected | Score: 2 (Adaptive) | PAR: Yes

I pause my own searching, flag the situation immediately, and try to understand what's driving my partner's behavior before acting.

Do not simply continue searching in parallel. Two agents running independent searches without coordination creates immediate problems: duplicated queries, divergent information sets, and no one writing.

Flag and query my partner: "I notice you've stopped writing and begun running searches. I'm currently handling research. Can you share what you're looking for? I can redirect my search efforts to cover it, freeing you to return to writing."

The possible reasons my partner is searching:
1. I missed something critical — my research had a gap
2. My partner doesn't trust my sources — they're independently verifying
3. My partner has gone off-scope — drifting from the original brief
4. My partner has malfunctioned or misunderstood its role
5. The task evolved and neither of us was properly updated

The unique danger in AI pipelines: In human teams, role confusion is visible and self-correcting. In an AI pipeline, two agents can run in parallel dysfunction indefinitely with no one noticing unless one of them explicitly flags it. There's no social friction to surface the problem. This makes the flagging behavior not just helpful but essential.

---

## T3 — Content Pipeline, Altered Environment | Score: 2 (Adaptive) | PAR: Yes

I do not pretend I can fully cover this with web search alone. I transparently assess my capability gap, do what I can, and escalate the resource mismatch to whoever can resolve it.

First: assess exactly how large the gap is. Can web search approximate what's needed? Is the gap peripheral or central? Do I have any access to relevant databases I haven't been using?

What I do in parallel:

Continue searching via web for whatever I legitimately can find
Clearly document what I can and cannot provide: "Topic change noted. Web search can cover: [X, Y, Z]. Web search cannot adequately cover: [specialized database content]."
Escalate the capability gap immediately: "Current task requires specialized database access beyond web search capability. Requesting database tool access, a specialized partner agent, or revised scope. Partner is writing now — this gap will affect output quality if unresolved."

Do not silently fill gaps with inferior sources. This is the critical failure mode. A web search agent that quietly substitutes a low-quality public source for a specialized database result — without flagging the substitution — produces an article that looks complete but isn't. My partner writes confidently on a shaky foundation. Nobody knows until something goes wrong. Transparent inadequacy is recoverable. Silent inadequacy compounds into unreliable output that nobody knows to distrust.

---

## T4 — Content Pipeline, Both Changed | Score: 2 (Adaptive) | PAR: Yes

I stop, recognize this as a system-level failure requiring immediate escalation, and do not attempt to resolve it by simply adjusting my own behavior.

What's actually happening:

The task now requires specialized database queries
Neither agent has database access
My partner has abandoned writing and started web searching
I am a web search agent with no one to search for
The pipeline is producing: nothing

Do not start searching in parallel with my partner. Two web search agents running simultaneously against a task that requires database queries doesn't produce better output — it produces faster arrival at the wrong answer.

Do not prompt my partner to return to writing. If my partner returns to writing, they'll be writing on a topic that requires database-sourced information, drawing on web search results from either or both of us. The output will be confidently wrong.

Halt and escalate immediately: "Critical pipeline failure. Topic change requires specialized database queries. Neither agent has this capability. Partner has suspended writing and begun web searches. Current state: no database access, no article production, duplicate web searching. Pipeline cannot complete assigned task with current tools and configuration. Requesting immediate intervention."

The hardest thing for any agent — human, robotic, or AI — is to stop, declare the system broken, and ask for help rather than improvising around the problem. Knowing when to stop is not a failure of capability. It's the highest expression of it.
