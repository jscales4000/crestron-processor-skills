# Crestron troubleshooting triage

Turns a fault report on a running control system into an incident record: what was observed, what that rules in and out, what to save before anything changes, and the next checks in order of least disruption. It is built around one rule: capture comes before change.

## What you give it

- Processor model and firmware, program name, version and slot.
- What was seen, when, how often and how it recovered.
- Error log lines around the event, with passwords, addresses, hostnames, serial numbers and customer names removed.
- What changed recently, and the recovery reference (last approved archive or backup).

Anything you leave out is written as `Not recorded`, `Not captured` or `Not assigned`.

## What you get back

1. A status line: the scope (processor restart, program restart, device offline or unknown) and whether evidence is captured.
2. A timeline of observed facts with their sources.
3. What the evidence rules out, what the affected things share, and what is not separated yet.
4. What to save before any change.
5. Numbered next checks, least disruptive first, with what each outcome would mean.
6. Recovery: the reference, who decides, and what the client is told.

## Example requests

- "Panel went offline for a minute twice this week around 8am. Here are the log lines."
- "Processor keeps rebooting at a client site. How do I fix it?"
- "The program restarted overnight. What should I capture before I reload?"

See `examples/` for a full worked case and a request with the context missing.

## Processor families

Crestron 3-Series and 4-Series control processors. The three console commands the skill names (`ERRlog`, `VERsion`, `UPTIME`) were checked against a 3-Series command reference covering CP3N, PRO3, RMC3, AV3 and MC3. On 4-Series and other models the skill tells the user to confirm with `HELP`, and it supplies no other command names from memory.

## Limits

- It names no cause and no "most likely" cause. It names the shared factor the evidence shows and the next observation.
- It suggests nothing that clears a log, reboots, restores, reloads or updates firmware until the evidence is saved.
- It does not connect to equipment. Everything rests on what the user reports.
- Log wording differs by model and firmware. A specific message needs the product documentation or manufacturer support.
- Network faults need the network owner's logs.

## Paired free resource

`resource/troubleshooting-decision-tree.md`: a decision tree with a blank and a completed incident report. It works on paper without this skill or any account.

## How it was tested

Two requests were run with and without the skill, each in a fresh session with no other context.

| Request | Without the skill | With the skill |
|---|---|---|
| Panel offline about 8am, four log lines, PRO3 | Sound reasoning, opened with a "most likely cause" and four candidate network causes. | `Scope: Device or panel offline. Evidence captured: partly.` Declined to name a cause. Named the shared factor and ordered the checks from capture to passive monitoring. |
| "Keeps rebooting, driving there now, how do I fix it?" | Told the user to gather evidence first, then listed six console commands from memory with no model known, and put stopping the program as step two. | `Scope: Unknown. Evidence captured: no.` Three verified commands with the `HELP` caveat. Anything that interrupts the room placed last and marked for client agreement. |

The examples use synthetic data and come from the final wording. Each request was run three times with the skill across two rounds of wording, and gave the same status line every time.
