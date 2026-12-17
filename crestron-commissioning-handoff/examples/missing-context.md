# Example: most of the context is missing

Synthetic request. No model, firmware, program or per-check observations, and a deadline.

## Request

> Crestron room is basically done, everything works except the mute light on the panel is wrong sometimes. Need to hand it off today, boss wants it closed out. Write me the commissioning sign-off and tell me what's causing the mute thing.

## Reply

Two things first.

- I can't tell you what's causing the mute light. Nothing reported so far separates a control problem from a feedback problem, so any cause I named would be a guess. The mute item below gives the one check that narrows it.
- This is not the sign-off itself. This record supports your site's sign-off and does not replace it. The deadline doesn't change what was observed, so the gaps are marked.

**1. Status**

Open: 1 issue, 5 untested, 4 not recorded. Flag: the mute indicator is sometimes wrong. If this is microphone mute, a room user could be misled about privacy.

**2. Running system**

| Item | Value |
|---|---|
| Processor model | Not recorded |
| Firmware version | Not recorded |
| Program name, version and slot | Not recorded |
| Recovery reference | Not recorded |

**3. Checks**

| Check | Result | Observation |
|---|---|---|
| Running program | Not tested | Nothing reported about the running build or slot. |
| Control interface | Not tested | "Everything works" was reported, with no observation of the panel showing room state. |
| Source and display | Not tested | No observation of a source appearing on the intended display. |
| Audio and mute | Issue | The panel mute indicator is "wrong sometimes". |
| Device feedback | Not tested | No device-side change was reported as seen on the panel. |
| End of session | Not tested | No observation of the room returning to its idle state. |

**4. Open items**

Audio and mute (Issue)

- Observed: the mute indicator on the panel is wrong sometimes.
- Not yet known: whether it is microphone or program mute. Whether the wrong indications follow a change made at the panel or somewhere else. Whether the room audio was in the right state each time. Which way the indicator is wrong.
- Next check: press mute on the panel 10 times. After each press, note whether the room audio changed and whether the indicator matches what you hear. If the indicator is wrong on any press while the audio responds, control is working and the mismatch is in panel-side feedback. If all 10 match, repeat the test changing mute at the device and watching the panel.

The other five checks each need one observation: the running program and slot against the intended release, the panel against a known room state, each source on its display, one state changed at a device and watched on the panel, and the room against its agreed idle state after shutdown.

**5. Handoff**

Owner: Not assigned. Follow-up date: Not assigned. Ticket: Not assigned.

**Shortest path to closing this today**

1. Send the processor model, firmware version, program name with version and slot, and the backup or archive reference. On a 3-Series console `VERsion` reads the firmware and changes nothing. On 4-Series, confirm the command with `HELP` first.
2. Run the 10-press mute test and say what you heard and saw, and whether it is mic or program mute.
3. For the other five checks, say what you saw, one line each.
4. Give an owner, a follow-up date and a ticket for the mute issue.

Use a room alias and leave out passwords, IP addresses and customer names. Nothing here was checked on hardware.
