# AI PRD · Juno

Nov 21, 2026 · Revised Dec 11, 2026 · @Shana Rungsarangnont

## Problem & user

Juno replaces manual, one-by-one triage of AI use cases with a consistent, value-based ranking that the AI product team can accept or override.

**The problem.** Today a team member reviews each use case as it arrives and sets a priority by hand. This produces inconsistent rankings and takes a lot of triage time.

**The user.** The AI product team uses Juno day to day. The product owner sets the final priority. A human reviewer reads Juno's output and decides which discovery questions, if any, to take to the stakeholder.

**What Juno does.** The prototype prioritizes use cases on the AI product management board (Asana, AIBLE Projects & Use Cases) from the stakeholder's inputs, mainly their value statements. It builds a dashboard that ranks the use cases. A human sets the priority in the dashboard, and that choice resets the priority on the Asana board.

**Prioritization strategy.** Ranking rests on three value pillars, which must persist:

1. Productivity: hours saved are mapped to a set hourly rate of $100/hr.
2. Net new capabilities.
3. Revenue and cost savings.

Juno also recommends a higher priority when its analysis shows a use case has higher value or scales further. Scalability counts only when the stakeholder states it (other teams, other use cases, volume). If they state nothing, Juno records "Scalability: not provided" as a gap and never estimates it. Where the data has gaps, Juno does not skip the use case: it analyzes it and recommends from what it knows, except when the value statement is missing (see Gaps below).

**How the pillars rank.** Use cases rank in this order. First, by highest dollar savings: revenue and cost savings count as dollars, and productivity counts once hours are converted at $100/hr. Second, net new capabilities, which are flagged for human prioritization. Tickets that are launched or cancelled drop out and are not considered for prioritization.

**Gaps.** A ticket that is missing a value statement cannot be prioritized. Juno labels it BLOCKED (no value statement) instead of ranking it, and the ticket stays blocked from prioritization until the value is captured. Every other gap, including a missing data source and missing scalability, is labelled, called out in the ticket's discovery questions, and the ticket is still ranked from what is known.

**Statuses.** Every in-scope ticket ends a run with exactly one status. BLOCKED takes precedence. Launched and cancelled tickets are not in scope, so Juno skips them and gives them no status.

| Status | Meaning | Asana Priority |
| --- | --- | --- |
| BLOCKED (no value statement) | The stakeholder gave no value statement | None is recommended or written |
| HIGH PRIORITY | Value statement is quantified against a pillar (dollars or hours) | Recommend High |
| NOT HIGH PRIORITY | Value statement exists but gives no dollar or hour value, or ranks lower | Recommend Medium or Low, with the reason |

A missing data source never changes the status. It is shown as a flag on the ticket (for example, "HIGH PRIORITY, data source not named") and is the first discovery question. The skill file, control panel, and eval rubric use these same three names. Only the Asana Priority field uses High, Medium, or Low, and only after a human confirms.

**Discovery questions.** For each ticket with gaps, Juno drafts suggested discovery questions (for example: what the problem costs today, where the data lives and who owns it, which other teams have it, what success looks like, whether Security, Legal, or Finance must sign off). If no data source is named, the first question is always where the data lives and who owns it. They appear in the dashboard and in the output's QUESTIONS FOR YOU section, addressed to the human reviewer. Juno never posts them to the ticket and never sends them to a stakeholder.

**North star.** On each run, Juno goes through 100% of the in-scope tickets and, for each one, either prioritizes it or identifies the gaps needed to prioritize it.

**Blockers.** Use cases that expose PII, or that need legal review, are flagged. Juno reviews each use case and judges whether it could involve PII or have legal implications. A flagged use case is still ranked and recommended.

## The harness

Juno reads everything on one Asana board, ranks it daily, and changes the board only when a human confirms. Items marked *open* are not yet decided (details under Open questions).

| Surface | Specification |
| --- | --- |
| 01 Context | Everything on the AIBLE Projects & Use Cases board: line items, comments, custom fields, intake form answers, attachments, linked docs. Live on every load. |
| 02 Tools | Read the board, build the dashboard, draft discovery questions for the reviewer, write a human-confirmed priority back to Asana, post comments on tickets that record its recommendation. Tagging stakeholders is allowed in those comments (a tag is a notification, not a message, and may not carry a question or request). |
| 03 Loop | Scheduled run at 6 AM Pacific local time, Monday to Friday. Two attempts per full run; the second is a retry the user approves. Each attempt stops after 5 minutes. Stops and hands back to a human on an Asana connection failure or a timeout. |
| 04 Memory | Value pillars (team scope), human priority overrides, and the AI product team's prioritization patterns. Pillars and learned patterns never expire; overrides last until the ticket is launched or cancelled. |
| 05 Permissions | Priority write-back needs human confirmation. Read, draft, and comments and tags: automatic, no approval needed. Send: no verb exists, so it is blocked. |
| 06 Verification | Before output ships: 100% of tickets processed, excluding launched or cancelled ones, and comments since the last board refresh picked up. Failures show as a banner and a per-ticket error state. |

## 01 Context · Data Requirements

Juno sees everything on the AIBLE Projects & Use Cases Asana board, fresh on every load.

- **Required sources:** the Asana board AIBLE Projects & Use Cases only. Everything on it is readable to Juno: line items, comments, custom fields, intake form answers, attachments, and linked docs. The $100/hr rate for productivity value is a set input.
- **Deliberate exclusions:** every other source. The older intake tickets (Sep 29 to Oct 22) and the AIBLE Projects & Use Cases x WRITER Team board are out of scope because only the one board is named. Email and Slack are also out of scope for now (see Out of scope).
- **SLA of truth:** live on every load. A change in Asana appears in the dashboard the next time it loads.
- **When a source is unreachable:** Juno shows the last known data set, clearly marked stale, and tells the user why the connection failed (for example an auth issue or Asana being down). It does not retry on its own; it asks the user whether to try again.

## 02 Tools · System Capabilities

Juno can read the board, rank and flag use cases, show a dashboard, write a confirmed priority back to Asana, and comment on tickets.

- **The verb list:**

| Verb | What it does | Side-effect class | Status |
| --- | --- | --- | --- |
| read\_board | Reads all line items, comments, custom fields, form answers, attachments, and linked docs | read | Stated |
| analyze\_and\_rank | Scores each use case against the three value pillars, uses scalability only where the stakeholder states it, assigns a status, and recommends a priority | draft | Automatic |
| flag\_risk | Flags PII exposure and legal-review needs on a use case, and flags net new capability use cases for human prioritization | draft | Automatic |
| build\_dashboard | Shows the ranked use cases, statuses, flags, and any errors | draft | Automatic |
| draft\_discovery\_questions | Drafts suggested discovery questions for each ticket with gaps, addressed to the human reviewer | draft | Automatic. Output stays in the dashboard and output text; never posted or sent. |
| write\_priority | Writes the human-set priority (High, Medium, or Low) to the Asana Priority field | write | Stated: confirm |
| post\_comment | Writes a comment into an Asana ticket recording Juno's recommendation. After a human confirms a priority, also records who changed it and why | write | Automatic. Comments are visible and a human can edit or delete them. |
| tag\_stakeholder | Tags a stakeholder in a comment | write | Automatic. A tag is a notification, not a message. It may not carry a question or request. |

- **Deliberate omissions:** Juno does not communicate with stakeholders, so it has no tool to ask them follow-up questions or to send the discovery questions it drafts. It has no tool to close or delete tickets, or to edit fields that stakeholders submitted. It also does not recommend which platform (Writer, Claude, or Snowflake) a use case should be built on; that is out of scope for the product.

## 03 Loop · AI Costs & Latency

Juno runs on a schedule, gets two attempts per full run, and hands back to a human the moment it cannot reach Asana.

- **Trigger:** scheduled daily at 6 AM Pacific local time, Monday to Friday (PDT in summer, PST in winter). The dashboard's board data is live on every load, but a dashboard load does not re-run the analysis. A change made after the run, such as a new comment or an added value statement, is analyzed at the next scheduled run.
- **Turn ceiling:** two attempts per full run. If an Asana attempt fails, Juno does not retry on its own. It tells the user why it failed (for example an auth issue or Asana being down) and asks whether to try again. The second attempt is that user-approved retry. An attempt stops after 5 minutes, and a timeout uses one of the two attempts. Juno shows the tickets it finished, labels the rest "not processed", and asks whether to try again.
- **Escalation trigger:** an Asana connection failure or a timeout. Juno stops and hands back to a human.
- **Latency and cost target:** none for now. Thresholds will be set from the prototype's measured performance.

## 04 Memory · Data Requirements

Juno remembers the value pillars, human priority overrides, and how the team prioritizes, and a human override always outranks the model.

- **What persists, at what scope:**
  - The three value pillars. Only the AI product team can change them.
  - Human priority overrides.
  - The patterns in how the AI product team prioritizes. Juno analyzes these and keeps improving its suggestions for the final output. Juno learns from any change a human makes to a priority, and treats the final priority as the team's decision once the ticket moves through the workflow.
- **Expiry:** the value pillars and the learned prioritization patterns never expire. Human priority overrides last until the ticket reaches Done, meaning its status is launched or cancelled.
- **Write rules:** the human outranks the model. An override holds until the human changes it, even if the ticket's comments change and Juno's later analysis disagrees.

## 05 Permissions · AI Risks & Mitigations

Writing a priority back to Asana is the only action that needs a human confirmation. Everything else Juno does is read, draft, or a recoverable comment.

| Side-effect class | Tier |
| --- | --- |
| read | auto: everything on the board is readable to Juno |
| draft | auto: ranking, flags, dashboard, and discovery questions need no approval |
| write | Priority field: confirm, the human's click in the dashboard confirms the write-back. Comments and tags: auto. |
| send | blocked: Juno has no verb that sends a message to a stakeholder |

**Justification.** The priority write-back is tiered confirm because the human sets the final priority and that choice resets the priority on the Asana board. Blast radius: a wrong priority would send the team to the wrong work for a week, which is why it is the one confirmed write. Recoverability: comments and tags can be edited or deleted by a human, and an override is kept until the ticket is launched or cancelled. Drafts change nothing outside the dashboard. A tag may not contain a question or request, so it cannot be used to contact a stakeholder.

**Risk flags.** Use cases that expose PII are flagged, and use cases that need legal review are flagged. Juno decides by reviewing the use case itself and analyzing whether it could involve PII or have legal implications. A flagged use case is still ranked and recommended. Legal review is a visible flag only.

## 06 Verification · AI Testing & Measurement

Before the dashboard ships, Juno checks that it covered every ticket and picked up every new comment, and any failure is shown on screen. Every in-scope ticket shows a status (BLOCKED, HIGH PRIORITY, or NOT HIGH PRIORITY), plus any gap flags and an error state if processing failed.

- **The check before output ships:**
  1. Coverage: Juno ran through 100% of the use cases on the board, except those launched or cancelled, which are excluded from prioritization. No ticket is skipped. Every in-scope ticket is either prioritized or labelled with the gaps needed to prioritize it (the north star).
  2. Freshness: Juno took into account comments added or updated since the last time the board was refreshed, compared by timestamp.
- **Failure behaviour:** when a check fails, the dashboard says so explicitly in both places: a banner for the run as a whole, and an error state on each affected ticket, labelled with its error. Silently dropping a ticket or output is never the answer. Tickets not reached before a timeout are labelled "not processed". If the cause is an Asana connection failure, the dashboard shows the last known data marked stale, gives the reason, and asks the user whether to retry.

## Eval plan

The human eval rubric in `05-evals/human-rubric.md` scores one Juno response to a submitted use case on five Yes/No checks (Verbatim, No assumptions, Asks before assuming, Value blocker, Correct status) and three 1 to 5 scores (Gap detection, Prioritization grounding, Usability). Any "No" fails the response. To pass, the three scores must average 4 or higher with none below 3.

- **Calibration:** after every skill change, reviewers score a fixed set of 5 to 8 test cases. On live use they score about 20% of responses (minimum 3 a week, or all if fewer arrive) and always every BLOCKED or HIGH PRIORITY response. Trends are reviewed monthly. Reviewers score independently, then compare, and the page owner makes the final call.
- **Verification (06)** checks coverage and freshness of each run. The rubric checks the quality of each response.

## Success metrics

**Goal.** Each week, the AI product team works only on use cases the product owner has confirmed as High priority.

- **Baseline:** 50% of tickets worked each week are High priority today, without Juno.
- **Target:** at least 90% of tickets worked each week carry a human-confirmed High priority, checked at the start and end of every week. Review after 8 weeks of use.
- **Usage metric:** override rate, the share of Juno recommendations the product owner changes before confirming.
- **Pattern to watch first:** overrides clustering on one value pillar or one type of ticket, which would mean Juno and the team disagree on what counts as value.
- **Run health:** the north star above (100% of in-scope tickets processed each run).
- **Stop line:** if the override rate is above 30% for two weeks in a row, or a ticket that is not confirmed as High is moved forward, pause priority write-back and review the rubric.

## Out of scope

These are decisions on the record, not omissions.

- Recommending which platform (Writer, Claude, or Snowflake) a use case should be built on.
- Communicating with stakeholders, including asking them follow-up questions.
- Closing or deleting tickets.
- Editing fields, outside of priority, that stakeholders submitted.
- Sending the discovery questions Juno drafts. A human decides whether and how to send them.
- Reading email, Slack, or any board other than AIBLE Projects & Use Cases. A later version could add sources, but that needs a change to the read permissions first.
- Estimating scalability when the stakeholder gives none.
- Any capability not in the verb list.

The only action tiered `blocked` is sending a message to a stakeholder. No other exclusions are known yet.


**Other**

- [ ] Latency and cost thresholds are open until the prototype is measured.
