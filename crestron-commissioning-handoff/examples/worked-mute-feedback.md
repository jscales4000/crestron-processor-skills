# Worked example: mute control works, mute feedback does not

Synthetic data. This is the completed sheet from the processor handoff kit.

## Request

> Just finished a first pass on Training room A. CP4, program "Room A 2.3.1" in slot 1, didn't write down firmware. Running build matched the release record. Panel connected and showed the active input. Laptop showed up on the front display. Mute from the panel silenced the room and the icon updated. Mute from the DSP front panel also silenced the room but the touch panel icon stayed unmuted. Room was occupied after that so I couldn't check shutdown. Can I call this commissioned and what do I tell the next tech?

## Reply

Not yet. One check failed, one was never run, and two details are missing. This record supports your site's sign-off but does not replace it.

**1. Status**

Open: 1 issue, 1 untested, 2 not recorded. Privacy flag: the panel mute indicator did not match the room's mute state after a change made at the DSP.

**2. Running system**

| Item | Value |
|---|---|
| Room | Training room A |
| Processor | CP4 |
| Firmware | Not recorded |
| Program and slot | Room A 2.3.1, slot 1 |
| Recovery reference | Not recorded |

**3. Checks**

| Check | Result | Observation |
|---|---|---|
| Running program | Pass | Running build matched the release record. |
| Control interface | Pass | Panel connected and showed the active input. |
| Source and display | Pass | Laptop appeared on the front display. |
| Audio and mute | Pass (panel mute only) | Mute from the panel silenced the room and the icon updated. Level feedback was not reported. |
| Device feedback | Issue | Mute from the DSP front panel silenced the room. The panel icon stayed unmuted. |
| End of session | Not tested | Room was occupied. |

**4. Open items**

Device feedback (Issue)

- Observed: mute at the DSP front panel silenced the room. The touch panel icon stayed unmuted.
- Not yet known: whether this mute covers microphones, program audio or both. Whether an unmute at the DSP also fails to reach the panel. Whether any other DSP-side change reaches the panel.
- Next check: mute from the touch panel so the icon shows muted, then unmute at the DSP front panel and watch the icon. If the icon stays muted while the room is live, feedback is missing in both directions and the panel can show "muted" in a live room. If the icon changes to unmuted, the miss is limited to the mute direction.

End of session (Not tested)

- Observed: nothing. The room was occupied.
- Not yet known: the agreed idle state for this room, and whether shutdown reaches it.
- Next check: with the room free, run shutdown from the panel and compare the display, audio and panel page with the agreed idle state. Record anything that stayed on or showed the wrong state.

**5. Handoff**

Owner: Not assigned. Follow-up date: Not assigned. Ticket: Not assigned.

To close the record: record the firmware version (`VERsion` reads it on 3-Series and changes nothing; on the CP4, confirm with `HELP` first), record the recovery reference, run the two checks above, and assign an owner. Until the mute item is closed, do not trust the panel mute icon after a change made at the DSP.

Everything here rests on what you reported. No hardware was checked.
