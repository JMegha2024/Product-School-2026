# PRD & Prototype Sprint (Module 4)

## Pick & scope with MoSCoW
- **The “Now” feature I’m scoping (name + one-line core description):** Driver Alert Notifications
Alerts may notify Elena about route changes, but don’t recover stops erased by a crash.
- **My finalized Must-Haves (after overriding the AI):** Notify Elena when her active route is diverted or changed. This is the core promised alert; without it, the feature provides no route-change notification.

Deliver the alert promptly and show the changed route information needed to understand the diversion. Define a measurable latency target with Engineering before committing to the PRD; “minimum latency” alone is not testable.

Make the alert visible to the driver using the app. If the app is unavailable after a crash, the alert alone cannot resolve the documented failure.
- **What I demoted from Must → Should/Won’t, and why:** General alerts for trip activity or status. Keep the pilot focused on route diversions; “trip alerts” is broad and should be defined before reconsidering.

Automatic route recovery after a crash. This is essential to Elena’s underlying recovery problem, but it is a separate capability—not a notification requirement. Track it against the primary metric: independent route recovery without manual intervention.

## Generate your Simplified PRD
- **One thing my PRD makes explicit that a vague brief would have missed:** Driver Alert Notifications — MoSCoW
Core feature goal: Help Elena promptly recognize a route change or app outage so she can respond to the disruption. Important: An alert alone does not restore stops erased by a crash, so this feature cannot by itself meet the primary metric of independent route recovery without manual intervention.

MUST HAVE
Active-route change alert: Notify Elena when her active route changes. Without it, the feature provides no route-change notification.

App-down alert: When the app detects an outage or crash, clearly notify Elena if the app is usable—or notify the designated support/coordinator channel if it is not. Without crash detection and notification, the closest alert to her documented moment of misery is missing.

Trustworthy, actionable alert: Show only confirmed event details and a clear next step. Never imply that Elena’s stops have been restored unless route recovery is verified.

SHOULD HAVE
Upcoming-stop notification: Show the next stop when that information is available; keep it secondary to route-change and app-down alerts.

COULD HAVE
Alert on recovery failure: If the app cannot restore the route, notify Elena or the designated support contact. This is useful only when the failure is confirmed and the alert gives a verified next step.

WON’T HAVE NOW
General trip alerts unrelated to route changes, app availability, or the next stop.

Alerts that claim to recover or restore stops. Route recovery is a separate capability and must be measured against independent route recovery without manual intervention.

Extra notification types or channels beyond what the 2-engineer, 4-week, 3-account pilot can validate.

## Prompt-to-prototype sprint
- **Where did the prototype reveal a gap in my PRD logic? (what I had to update):** _(not filled in)_
- **My prototype, as a link or a screenshot (publish or share from your tool; in Lovable that is Share → Share Preview, in Bolt Publish → Web. No share URL? Screenshot the working flow):** 04-roadmap/routelogic_velocity_driver_alert_notifications_prototype_v2.html
