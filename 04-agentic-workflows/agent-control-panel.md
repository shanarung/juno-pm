# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Spec'd with the **M4 - Agent Control Panel** tool. Paste the tool's markdown over this file.

## What Juno Is Doing

Juno has one job: decide the priority of each use case on the AIBLE Projects & Use Cases Asana board and change the Priority label in Asana (High, Medium, or Low). Juno recommends the priority on its own, and the Asana label changes only when a human confirms it in the dashboard. It does this in one ReAct loop that works through the board ticket by ticket. Ranking rests on the three value pillars (productivity at $100/hr, net new capabilities, revenue and cost savings), which act as ranking criteria for that one job. Launched and cancelled tickets are out of scope.

## Four Levers

**Stop Conditions** (Loop):

- Each attempt stops after 5 minutes. A timeout uses one of the two attempts per run.
- An Asana connection failure stops the run and hands back to a human.
- A failure on a single ticket does not stop the run. Juno marks that line item with an error state and continues to the next ticket.
- Tickets not reached before a timeout are labelled "not processed".

**Structured Tool Outputs** (Tools):

- Every ticket returns one status: ranked, gap, or error.
- Each error is labelled on its own line item with the reason (for example, the tool failed, the analysis could not complete, or the ticket was not processed before timeout).
- Each gap is labelled with the specific input needed to prioritize the ticket.
- Each ranked ticket carries its recommended priority, its dollar value (hours converted at $100/hr, or revenue and cost savings), and any PII or legal-review flags.

**Confidence Thresholds** (Verification):

- A ticket missing a value statement cannot be prioritized. Juno labels it a gap in the data and does not rank it. It stays blocked until the value is captured.
- A gap means expected missing input. An error means a processing failure. The two labels do not overlap.
- Open: what Juno does when a value statement exists but is vague (for example, hours saved with no number). The PRD currently says Juno analyzes it and recommends from what it knows.

**North Star** (Context):

On each run, Juno goes through 100% of the in-scope tickets (everything on the board except launched or cancelled) and, for each one, either prioritizes it or identifies the gaps needed to prioritize it. No ticket is silently skipped.

## Rules of Engagement

**Agency Permission:**

Autonomous recommendations, human-confirmed write. Juno reads the board, analyzes, ranks, flags, builds the dashboard, and posts its recommendation comments on its own, with no approval needed. Writing a priority to the Asana Priority field needs a human confirmation: the human's click in the dashboard sets the final priority and resets it on the board. A human priority override always outranks Juno, and an override holds until the ticket is launched or cancelled, even if Juno's later analysis disagrees.
- Statuses: every ticket ends a run as BLOCKED, HIGH PRIORITY, NOT HIGH PRIORITY, or OUT OF SCOPE (defined in the skill file). Only the Asana Priority field uses High, Medium, or Low, and only after a human confirms.
- Discovery questions: drafted autonomously for the reviewer. Never posted to the ticket or sent to the stakeholder.
- Scalability: reported only if the stakeholder states it. Never estimated.
- Tagging: allowed in recommendation comments. A tag may not carry a question or request.

**Access Control:**

- Read: everything on the AIBLE Projects & Use Cases board (line items, comments, custom fields, intake form answers, attachments, linked docs), live on every load. No other board is in scope.
- Write: the Priority field, only after a human confirms in the dashboard, and comments on tickets that record Juno's recommendation. Tagging a stakeholder in a comment is allowed (a tag is not communication).
- Not allowed: communicating with stakeholders or asking follow-up questions, closing or deleting tickets, editing any field stakeholders submitted, recommending a build platform, and any capability outside the verb list.

**Fallback Protocols:**

- Asana connection failure (auth issue, Asana down): Juno stops, shows the last known data marked stale, explains why it failed, and asks the user whether to retry. It does not retry on its own. The user-approved retry is the second attempt.
- Timeout: Juno shows the tickets it finished, labels the rest "not processed", and asks whether to try again.
- Ticket-level failure: error state on that line item, and the run continues.
- Missing value statement: gap label, ticket blocked until the value is captured.

**Checkpoints:**

- Before output ships: Juno checks coverage (100% of in-scope tickets processed) and freshness (comments added or updated since the last board refresh were picked up, compared by timestamp). Failures show as a banner for the run and an error state on each affected ticket.
- At the write: the human's click in the dashboard confirms the priority before anything changes in Asana. This is the one human checkpoint.
- After the write: Juno posts a comment on the ticket recording its recommendation, so the team can see who changed the priority and why.
- Ongoing: a human can change any priority at any time, and that change is learned as a team pattern.
