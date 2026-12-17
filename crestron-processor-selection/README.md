# Crestron processor selection

Turns a room brief into a requirement-by-requirement comparison of candidate control processors. It is built around one rule: a port count recalled from memory is a guess, so every cell says where its answer came from.

## What you give it

- The devices to control, how each is controlled (RS-232, IR, relay, I/O, Cresnet, IP, wireless) and how many.
- The number of programs to run, the network rules, mounting and power.
- The candidate models, and any figures you have read from their spec sheets.

Anything you leave out is written as `Not given`. Use a room alias and leave out customer names and prices.

## What you get back

1. A status line: `Ready to order: <model>` or `Not ready to order`, with counts.
2. Your requirements, counted as connections.
3. A candidates table. Each cell is `Meets`, `Does not meet` or `Check spec sheet`, with its source.
4. The questions about the room that would change the answer.
5. Which model to check first and the exact spec sheet lines to confirm.

## Example requests

- "Two displays on RS-232, a DSP over IP, one IR cable box, two screen relays, a touch panel and a Cresnet sensor. Two programs. RMC4, MC4 or CP4?"
- "Does an RMC4 have enough ports for this device list?"
- "Which processor for a conference room?"

See `examples/` for a full worked case and a request with the context missing.

## Processor families

Crestron 3-Series and 4-Series control processors. The skill carries a short table of facts for the RMC4 and MC4 taken from Crestron product pages. For every other model and every port count it sends you to the dated spec sheet.

## Limits

- No prices, stock, lead times or licensing costs.
- It does not name a default model when the room is unknown.
- Port counts, program limits and network features need the current spec sheet for the exact model number.
- Whether a driver or module exists for your devices needs its own check.
- Nothing has been tested on a processor.

## Paired free resource

`resource/processor-selection-worksheet.md`: a one-page worksheet with a worked project brief. It works on paper without this skill or any account.

## How it was tested

Two requests were run with and without the skill, each in a fresh session with no other context.

| Request | Without the skill | With the skill |
|---|---|---|
| Training room, three candidates | Named a model from a table of port counts recalled from memory. Two of its statements about the RMC4 (one program only, no Cresnet) disagree with the Crestron spec page. | `Not ready to order: 21 to check on the spec sheet, 2 not given`. Seven requirements from the user, two not given. Every port count and program count marked `Check spec sheet`. Named the model to check first and the rows to confirm. |
| "Which processor for a conference room? Order is today." | Named a model as a safe default with port counts from memory. | Named no model. Listed the facts needed to fill the table. |

The examples use synthetic data and come from the final wording. A second round of runs showed the status-line count varied between runs (23 and 3, then 19 and 2), so the counting rules were tightened. With the final wording the training-room request gave the same status line in three runs out of three, and the conference-room request gave the same line as before in one run.
