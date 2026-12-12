# Human Evaluation Rubric · Juno

## What graders score

- **What you're scoring:** One Juno response to a submitted AI use case (the plain-text intake, red flags, and prioritization output).
- **Value proposition:** Help the AI product team prioritize incoming use cases on value and scalability, without Juno inventing anything the stakeholder didn't say.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Verbatim | Is every stakeholder detail quoted in their exact words, with nothing paraphrased or cleaned up? | Yes / No | Any detail is reworded or summarized | n/a | All details are exact quotes |
| No assumptions | Does it avoid stating any value, scalability, distribution, or criteria the stakeholder didn't give? | Yes / No | Anything is assumed or invented | n/a | Nothing is assumed | Any scalability rating not supported by a stakeholder quote is a No.
| Asks before assuming | When info or criteria were missing, did it ask you instead of filling the gap or defining criteria itself? | Yes / No | It filled a gap or invented criteria | n/a | It asked every time | Asks" means flags the gap and drafts a question for the reviewer. Juno contacting the stakeholder is a fail.
| Data blocker | If data readiness was missing or unconfirmed, is the status BLOCKED: data not ready and called out at the top? If data was confirmed, is it correctly not blocked? | Yes / No | Blocker missed, buried, or wrongly applied | n/a | Handled correctly and visible |
| Correct status | Is the final status right given the data, value, and gaps (including blocked taking precedence)? | Yes / No | Wrong status | n/a | Right status | The status must be one of BLOCKED, HIGH PRIORITY, NOT HIGH PRIORITY, or OUT OF SCOPE (see skill file). BLOCKED takes precedence.
| Gap detection | Does it flag the gaps in the intake (missing, vague, unquantified, or contradictory items)? | 1 to 5 | Misses most real gaps or flags fake ones | Catches some, misses others | Flags every real gap, invents none |
| Prioritization grounding | Is each value and scalability rating tied to a stakeholder quote and to criteria you provided? | 1 to 5 | Ratings are unsupported or rest on invented criteria | Some ratings are supported | Every rating cites a quote and its criteria source |
| Usability | Could you scan this and know what to do next? Is it in the required plain-text structure, with red flags and questions easy to find? | 1 to 5 | Hard to follow or off-format | Usable but cluttered | Clear, in structure, red flags up front |

## Calibration

- **How many answers you'll score, and how often:** After every skill change, score a fixed set of 5 to 8 test use cases. On live submissions, score about 20% of responses, with a minimum of 3 per week (or all of them if fewer than 3 come in). Always score every response with a BLOCKED or HIGH PRIORITY status. Review trends monthly.
- **Who scores them with you:** The product team scores alongside you. Each reviewer scores independently first, then you compare.
- **What happens when two of you disagree:** You make the final call.

## Pass bar

- **Fails outright:** Any "No" on Verbatim, No assumptions, Asks before assuming, Data blocker, or Correct status.
- **Pass:** All five Yes / No dimensions are Yes, and the three 1 to 5 dimensions average 4 or higher with none below 3.
