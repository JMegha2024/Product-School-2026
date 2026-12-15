## Sign-off review

**Not ready for sign-off yet.** “Awareness” is too vague unless you mean **pilot drivers notice and understand a route-change alert**—not market awareness. The three-account targeted tier fits that goal. But the channels, owners, budget, assets, and measurable launch thresholds are still placeholders.

One important boundary: Elena’s documented misery is losing her stops after an app crash. A route-change alert may help her notice a diversion, but **does not recover erased stops**. Keep the launch promise narrow.

## Rewritten launch plan

### Goal
In a four-week pilot across three accounts, test whether Elena-like drivers **notice a confirmed route-change alert and correctly understand what changed and what to do next**. This pilot tests alert awareness and comprehension—not route recovery, retention, or revenue impact.

### Audience
**Primary:** RouteLogic drivers in the three pilot accounts who use the app on active routes. Elena is the guiding persona: she wants to complete deliveries without losing track of stops.

**Secondary:** Account coordinators and CS contacts who onboard drivers, collect feedback, and route support issues.

### Launch tier and reach
**Tier: Targeted, account-based pilot.** This is the right size for learning, not broad awareness or a proven revenue bet. Revenue impact is unquantified; any retention benefit is a hypothesis to revisit after evidence from the pilot.

### Channels
- **Owned — use:** In-app alert and brief in-app explanation for enrolled drivers; CS-led account kickoff and driver demo. These reach the actual users in their work context.
- **Earned — do not use:** No press, analyst, or public advocacy outreach. It won’t help reach three pilot cohorts or answer the product question.
- **Paid — do not use:** No paid media. The pilot is account-limited, and broad acquisition would be wasteful and could overstate readiness.

### Enablement and assets
Before pilot start, prepare:
1. A short driver guide and demo showing a real-to-the-prototype route-change alert, its verified details, and the next step.
2. A CS/support FAQ and escalation path for missing, stale, duplicate, or delayed alerts.
3. Explicit limitation copy: **alerts do not restore stops erased after a crash**.
4. A pilot dashboard and feedback prompt, with account-level results and denominators.
5. An approved rollback plan and driver communication.

**Asset gap:** None of these materials has been supplied as approved or complete. Do not launch until the PM and CS Lead confirm readiness.

### Ownership, budget, and timeline
- **Accountable:** Product Manager—goal, scope, metrics, and go/no-go.
- **Build and telemetry:** Engineering lead—name to be confirmed before kickoff.
- **Driver-facing UI and demo:** Designer.
- **Account recruitment, onboarding, and weekly feedback:** CS Lead.
- **Budget:** No paid-media spend planned. Internal team time is the cost; no dollar budget was provided, so it needs confirmation by the budget owner before kickoff.
- **Pre-launch gate:** Confirm three accounts, eligible driver cohort, owners, baseline CSAT, instrumentation, privacy review, support path, and rollback.
- **Weeks 1–4:** Controlled pilot, weekly account check-ins, and guardrail review. If the pilot lacks enough events for a useful readout, extend it rather than call an underpowered result a success.

### Success measures
**Primary awareness signal:** Percentage of eligible pilot drivers who correctly identify that a route changed and find the verified route details in a stationary usability check. Set a target **before launch**; a proposed target is **at least 90%**.

**Supporting product signal:** Percentage of valid route-change events whose alert is viewed and whose verified details are opened. Report the count and rate by account; this indicates engagement, not comprehension by itself.

**Guardrails:**
- Driver CSAT for Core Dispatch stays **at or above 4.3/5**.
- At least **99% accuracy** on scripted alert-detail checks, with **zero invented route or stop details**.
- Proposed alert-render target: **within 5 seconds at p95 after the app receives the event**; Engineering must confirm feasibility before this becomes a committed target.
- No blocking alert interactions while a driver is marked as driving.

**Bad signals and action:**
- **Comprehension below 90%:** pause expansion; revise alert language or placement and retest.
- **CSAT below 4.3/5, fabricated route details, or a blocking driving prompt:** pause or roll back and investigate.
- **Too few eligible events:** extend the pilot; don’t interpret absence of evidence as success.

## Pressure-test summary

1. **Audience:** It follows only after “awareness” is narrowed to driver awareness and understanding of route-change alerts. Elena’s crash story motivates the broader problem but is not evidence that alerts restore her route.
2. **Tier:** Targeted pilot is appropriately sized. It cannot establish broad reach or revenue impact.
3. **Channels:** Owned, in-product, and CS-led channels fit these drivers. Earned and paid channels do not fit this pilot and should be explicitly excluded.
4. **Owners and gaps:** Role ownership is assigned above, but the engineering lead’s name, approved assets, account list, baseline, and budget approval are still missing. Resolve them before kickoff.
5. **Metrics:** Measure driver awareness and comprehension to match the goal; keep CSAT, accuracy, and driving safety as actionable guardrails. Route recovery and retention are separate outcomes—not launch claims.
