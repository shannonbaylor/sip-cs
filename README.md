# From Prototype to Pilot: A Sports Injury Platform

**A sports injury platform had a working app and warm relationships. It did not have a pilot. This engagement is the work in between.**

> **Note:** This is a case-study repo documenting a client engagement. No code, no client data, and no patient information appear here or in any linked material, at any stage. The client platform, its partner clubs and practices, and all people are unnamed.

---

## At a glance

| | |
|---|---|
| **Role** | Technical Product Manager, client engagement |
| **Scope** | 3 pilot tracks, 2 markets; flagship club pilot in gated launch phase |
| **Team** | Solo operator alongside a physician founder and a technical lead |
| **Working style** | AI-native: strategy, QA, prototyping, and systems design with Claude as the primary build engine |
| **Status** | Launch phase against a 20-gate checklist; hard deadline at a 75-team tournament |

---

## The problem

Most youth clubs run multi-site, year-round operations with no athletic trainer on staff. When a kid gets hurt at training, the club's duty to its families, a record of what happened and a parent who hears promptly, runs on memory and phone chains. Club leadership can learn about a concussion days later. The client platform fixes that: a coach scans a QR, documents the injury in about two minutes, the parent is notified immediately, and a referral path leads to a partner orthopedic practice. The business converts on one event: a referral request becoming a scheduled appointment.

When I engaged: a working prototype, no deployed pilot, no repeatable onboarding, no validated referral pathway, and a funnel that could not tell real users from internal testing.

## My role

Pilot strategy and execution across three tracks, the onboarding systems for clubs and practices, the measurement design, and stakeholder alignment. The founder owns product vision and partner relationships; the technical lead owns the app build and legal finalization. One operator producing the output of a small team is part of what this engagement demonstrates.

## Architecture

| Layer | Choice |
|---|---|
| Application platform | Base44 (AI-assisted full-stack generation) |
| Messaging | Twilio SMS (parent notification, staff alerts) |
| Prototyping and data | Supabase (Postgres, row-level security scoped per team) |
| CRM and lifecycle | HubSpot Starter + MailerLite + Make for the automation the tier lacks |
| Club data source | Club platform with no API; rosters move by CSV against a published spec |
| Print-to-digital | QR redirect layer on a client-controlled domain |
| Analytics | GA4 plus an instrumentation spec for the in-app funnel |

My layer is the data model, integration and measurement design, and architecture decisions, not hand-written implementation. Knowing where AI-assisted generation ends and deliberate systems design begins is the operating skill.

## Key decisions

**Reframing the flagship pilot from vitamin to pain pill.** Pre-discovery research connected three facts: the partner practice was already the club's sponsor, the club had no athletic trainer across a six-day-a-week operation, and the club's refund policy already required a doctor's note for injuries. Injury documentation was already a required event in their world. The pitch changed from adopting new behavior to removing friction from existing behavior, and that research pass is now a standard qualification stage in the reusable club template.

*The call: lead with what the club already does, not what the product can do.*

**Synthesizing a stakeholder conflict instead of arbitrating it.** The club champion had decided on roster-based entry. The founder proposed the opposite: anonymized sharing, roster deferred. The conflict dissolved once the fused issue was separated: the roster is not the privacy risk, the identified injury report is. So the coach picks the athlete from the roster, the parent contact auto-fills, and the report protects the athlete's identity. I built the synthesis hands-on as a sandboxed proof of concept: a four-table Postgres schema in Supabase with row-level security scoping every query to team and role, no clinical fields, and a demo where switching test users changes the roster live. First time on the platform; the build was the point. At the next session the champion made the roster-first argument himself with the founder in the room, and the prototype converted from persuasion tool to build spec at zero political cost. The displaced anonymized flow became guest mode for visiting tournament teams.

*The call: prepare for both outcomes, so resolution costs nothing regardless of who resolves it.*

**Auditing the pipe before trusting the metric.** The referral funnel showed zero conversions; the working theory was an unmonitored inbox. The forensic finding was worse: the platform's email integration could not deliver externally, and the configured address was a placeholder. The emails never arrived. Zero conversions was a broken pipe misread as a demand signal. The rebuild moved notification to SMS, now live: a referral fires a text that deep-links a named scheduling contact into a work queue with a status pipeline, click-to-call, and a north-star metric of median time to first contact. Marking a referral scheduled auto-texts the family a confirmation. The onboarding wraps the human layer around it: named contact plus backup, one-business-day response committed before go-live.

*The call: the zero in the funnel was a systems failure wearing a market-signal costume.*

**Fixing the measurement layer before running the pilots.** The founder defined the pilot around three questions: consistently introduced after real injuries, completed and followed, enough value to continue. The live funnel could answer none of them: inconsistency errors, unlinked assessments, no timestamps, no separation of real users from testing. The instrumentation spec is organized by question, and the hardest one, consistency, gets its denominator from outside the app: the club's doctor-note paper trail is an independent record of real injuries, so comparing it against in-app introductions measures what the app missed.

*The call: pilots that run on untrustworthy data are theater.*

**Diagnosing the wrong legal instrument.** The agreement on file was a HIPAA Business Associate Agreement from an earlier pilot, built for a covered-entity relationship and PHI. The new counterparty was a youth club sharing a roster, which is neither. I drafted the plain-English replacement, purpose-limited use, vendor flow-down, deletion at pilot end, and deliberately dropped a clause permitting de-identified data use for any lawful purpose, because it exceeded what the club promises its own families.

*The call: instrument fit is a product decision before it is a legal one.*

**Turning the pilot into an operating system.** A charter under the founder's five headings that doubles as the club-facing proposal. A playbook with a scripted champion walkthrough, first pass cold and timed, because the acceptance test should double as a usability test. A twenty-minute launch agenda inside a coaches meeting that already exists. A tracker where the logs are the metrics, and twenty launch gates. Then a pre-launch red team from four perspectives (coach, parent, lawyer, saboteur) surfaced ten unconsidered failure modes, now mitigated, including:

- an emergency-disambiguation rule, first words of every material: 911 first, document after
- segregation of training activity so launch-day practice cannot pollute pilot data
- a same-day correction procedure for a report reaching the wrong parent
- reply routing for the SMS channel, so no parent's response lands in a void
- the redirect layer that keeps fifty printed QR codes from dying with one URL change

*The call: a pilot is not a plan, it is an operating system: scripts, gates, owners, and the failure modes found before launch.*

## Where it stands

- Flagship club pilot in gated launch phase: agreement in legal review, roster spec delivered at the club's request, champion walkthrough scheduled
- Hard deadline: the club's late-August tournament, roughly 75 visiting teams
- SMS layer live: athlete confirmation texts active, staff alerts deep-linking into the referral work queue
- Pre-launch QA passed across roles on iOS and Android, including the share flow the first stage depends on
- Two more tracks active: a B2C channel on gym digital screens, and a second club-and-practice pairing in another region
- Club onboarding now a nine-stage gated template with this pilot as its worked example; the next club is a fill-in deployment
- The value question has dollar form from the founder's own economics: one converted referral roughly pays for a month of the practice-side subscription

Status-based on purpose. No invented metrics. Real numbers replace status language as pilot data lands.

## Why this is a case study, not a live repo

This is client work. The operating documents belong to the engagement, and my role is product and architecture rather than hand-written code. The write-up shows the reasoning. Nothing identifying the client's partners goes public beyond this.

---

*Shannon Baylor · [shannonbaylor.com](https://shannonbaylor.com) · [LinkedIn](https://www.linkedin.com/in/baylorshannon)*
