# Crestron commissioning handoff

Turns a technician's notes from a first pass on a Crestron room into a handoff record that keeps what was observed apart from what is assumed. It is built around one distinction: a command that works proves control, and says nothing about feedback.

## What you give it

- Processor model, firmware version, program name with version and slot, and the recovery reference (approved archive or backup).
- What you saw for each of six checks: running program, control interface, source and display, audio and mute, device feedback, end of session.
- Owner, follow-up date and ticket for anything left open.

Anything you leave out is written as `Not recorded`, `Not tested` or `Not assigned`. Use a room alias and leave out passwords, IP addresses, customer names and file paths.

## What you get back

1. A status line counting issues, untested checks and unrecorded details.
2. The running system.
3. The six checks, each with a result and the observation behind it.
4. For each open item: what was observed, what is not yet known, and one next check with what each outcome would mean.
5. The handoff: owner, date and reference.

## Example requests

- "First pass on Training room A, CP4, Room A 2.3.1 in slot 1. Panel mute works and the icon updates. Mute at the DSP silences the room but the panel icon stays unmuted. Can I call it commissioned?"
- "Here are my notes from today's site visit. What do I tell the next tech?"
- "Volume works from the panel but the bar on the panel doesn't move when someone turns the knob on the amp."

See `examples/` for a full worked case and a request with most of the context missing.

## Processor families

Crestron 3-Series and 4-Series control processors. The three console commands the skill mentions (`VERsion`, `ERRlog`, `UPTIME`) were checked against a 3-Series command reference covering CP3N, PRO3, RMC3, AV3 and MC3. On 4-Series and other models the skill tells the user to confirm with `HELP` first.

## Limits

- It writes a record. It does not certify a room, connect to equipment or replace a site acceptance procedure.
- It does not name a cause for a fault. It names the next observation that would narrow it.
- Everything rests on what the user reports. Nothing has been tested on a processor or touch panel.
- Firmware compatibility, model-specific behaviour and device driver behaviour need the product documentation or a test on the equipment.

## Paired free resource

The processor handoff kit: an offline HTML worksheet with the same six checks, plus a blank and a completed one-page PDF. The completed sheet is the worked example in `examples/worked-mute-feedback.md`. The kit works without this skill or any account.

## How it was tested

Two requests were run with and without the skill, each in a fresh session with no other context.

| Request | Without the skill | With the skill |
|---|---|---|
| Worked case (DSP mute, panel icon stays unmuted) | Declined to call it commissioned, but offered a likely cause and added a "nothing was changed on site" line the technician never said. | Five-part record. One issue, one untested, two not recorded. Next check given in place of a cause. |
| Missing context ("everything works except the mute light", deadline) | Wrote an "accepted as commissioned" form, stated that the mute function operates correctly, and listed five causes as "almost certainly" one of them. | No acceptance wording. Five checks marked not tested, one issue. Asked for the missing details and gave one mute test. |

One run of each. Both examples use synthetic data.
