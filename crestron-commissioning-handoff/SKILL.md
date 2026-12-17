---
name: crestron-commissioning-handoff
description: Use when someone reports the results of setting up, testing or commissioning a Crestron 3-Series or 4-Series control processor room and wants to know if it is done, wants a sign-off or handoff note, or describes a control that works while the touch panel shows the wrong state (mute, power, source or level feedback).
---

# Crestron commissioning handoff

## Overview

Turn a technician's notes into a handoff record that separates what was **observed** from what is **assumed**. A command that works proves control. It proves nothing about feedback. Each needs its own observation.

This skill writes a record. It does not certify a room, connect to equipment or replace the site's acceptance procedure.

## Inputs

| Input | If missing |
|---|---|
| Processor model | Write `Not recorded`. Ask for it. |
| Firmware version | Write `Not recorded`. Ask for it. |
| Program name, version and slot | Write `Not recorded`. Ask for it. |
| Recovery reference (approved archive or backup) | Write `Not recorded`. Ask for it. |
| What was seen for each check | Mark the check `Not tested`. |

Use a room alias. Leave passwords, IP addresses, customer names and file paths out of the record, and say so if the user supplied any.

## The record

Always reply with these five parts, in this order.

1. **Status** — one line: `Open: N issues, N untested, N not recorded` or `No open checks in this record`. Never "commissioned", "accepted" or "signed off".
2. **Running system** — model, firmware, program and slot, recovery reference.
3. **Checks** — one row for each of the six checks below: result and the observation that supports it.
4. **Open items** — for each `Issue` or `Not tested` row: *Observed*, *Not yet known*, *Next check*.
5. **Handoff** — owner, follow-up date, ticket or reference. Write `Not assigned` for any the user did not give.

### The six checks

| Check | Question |
|---|---|
| Running program | Does the running build match the intended release and slot? |
| Control interface | Does the intended panel connect and reflect the actual room state? |
| Source and display | Does the selected source appear on the intended display? |
| Audio and mute | Does the room response match the level and mute feedback? |
| Device feedback | Does a device-side state change appear on the panel? |
| End of session | Does the room return to its agreed idle state? |

### Results

- `Pass` — the user stated what they saw and it matched. "Works", "fine" and "done" are not observations: mark `Not tested` and ask what was seen.
- `Issue` — the user saw something that did not match.
- `Not tested` — nothing was reported, or it was reported without an observation.
- `N/A` — the user said the room does not have it.

### Control and feedback

For any state shown on the panel (mute, power, source, level), there are four observations:

| Change made at | Did the room respond? | Did the panel indicator follow? |
|---|---|---|
| Panel | control | panel-side feedback |
| Device | device works | device-to-panel feedback |

Record each of the four separately. Only the ones the user reported count.

### Open items

- *Observed*: only what the user reported.
- *Not yet known*: the facts that would be needed to explain it.
- *Next check*: one observation that someone can make on site, and what each outcome would tell them. This takes the place of a cause. Do not name a cause, a likely cause or a list of candidate causes.

## Reading the processor

These console commands appear in the 3-Series command reference (CP3N, PRO3, RMC3, AV3, MC3). On 4-Series and other models, confirm with `HELP` before relying on them.

| Need | Command |
|---|---|
| Firmware version | `VERsion` |
| Current error log | `ERRlog` |
| Time since boot | `UPTIME` |

Capitals show the shortest accepted form. All three read state and change nothing. Do not suggest commands that clear logs, restart programs, reboot or restore defaults as part of a handoff.

## When the user wants it closed today

A deadline does not change what was observed. Give the same five-part record with the gaps marked, then the shortest list of observations that would close them. If the user asks for a sign-off, certificate or acceptance wording, say once that this record supports the site's sign-off and does not replace it, then give the record.

## Limits

- No hardware was checked. Everything rests on what the user reported.
- Model-specific behaviour, firmware compatibility and device driver behaviour need the product documentation or a test on the equipment.
- A state that could mislead a room user about privacy (microphone mute shown wrong) is flagged in the status line.
