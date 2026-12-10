# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Frontline User driver
- **Goal , what this user is ultimately trying to achieve:** She wants to finish her deliveries quickly without losing track of stops.
- **Friction / moment of misery , the specific pain blocking their goal:** Mid-route, the app crashed and erased her remaining stops, forcing her to call the office to have them read back and costing her 20 minutes.
- **Current workaround , the external tool or manual process they rely on (M2):** Call to office desk for manual intervention
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Route continuity is fragile: crashes can erase remaining stops, and the app cannot reliably support work in low-connectivity areas.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For frontline logistics coordinators who need to keep deliveries moving, RouteLogic Velocity aims to make everyday coordination simpler and faster—so they can spend less time on administrative workarounds and more time acting on what matters.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** the adoption snapshot supports investigating whether low-use features add unnecessary complexity.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** RouteLogic’s coordinator workflow has significant friction , but driver side data is missing
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Since Avg. daily time lost will get worsen

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** Mid-route, Elena’s app crashed and erased her remaining stops. She called the office to have staff read them back, then manually rebuilt her route—losing about 20 minutes.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** 31 minutes per day
 unproductive a 3.4× increase.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** She relies on the app to navigate her daily route. She wants to finish deliveries quickly without losing track of stops. Her confirmed friction is that a mid-route crash erased her remaining stops, forcing an office call and manual route reconstruction.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** When an interruption removes a driver’s remaining stops, the driver lacks a simple way to recover the route and resume deliveries without calling the office and rebuilding it manually.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** More drivers independently recover interrupted routes and continue deliveries, reducing workaround dependence and improving the frontline experience. This may support retention and reduce complexity-driven churn risk, but that downstream impact still needs validation.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** share of qualifying interruptions after which drivers restore their remaining stops and resume in the app without office help or manual reconstruction.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Route completion rate:
 share of assigned stops completed by end of shift. It must not decline by more than 
1 percentage point
 versus baseline. Monitor missed stops and crash rates as diagnostics.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Proposed:
 establish a baseline, then run a 
4-week pilot
. Decide after at least 
30 drivers and 100 qualifying recovery events
; extend the pilot if that minimum isn’t reached. Scale if recovery improves by at least 20 points and the guardrail holds. Otherwise investigate or pivot; stop if recovery does not improve and completion worsens. These are proposed thresholds, not findings from the snapshots.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on Elena’s documented 20-minute route-reconstruction workaround and the M3 finding that users lose 31 minutes per day to manual workarounds, I believe that making interrupted routes easy to recover without office assistance for Elena and other route drivers will help them resume deliveries independently, increasing the independent route-recovery rate by at least 20 percentage points from baseline. I will protect the route completion rate (no decline greater than 1 percentage point) and make a go/no-go decision after a 4-week pilot, with at least 30 drivers and 100 qualifying recovery events.
