# SIMPL signal naming and feedback review checklist

Use this on any SIMPL Windows program before it is loaded, or when a panel shows the wrong state. It works on paper, with no account.

The decision it supports: **for each thing the panel shows, is it showing what the device reported or what the program assumed?**

## 1. Draw the signal map

One row per signal. Include device module outputs that are not connected.

| Signal name | Type (D / A / S) | Driven by | Consumed by | Role |
|---|---|---|---|---|
| | | | | |

Roles: `Press` (from a panel), `Command` (into a device module), `Device feedback` (out of a device module), `Assumed state` (made by a Toggle, latch or interlock with no device input), `Panel feedback` (into a panel join).

## 2. Feedback checks

For every panel feedback join:

- [ ] Its source is a `Device feedback` signal, not an `Assumed state`.
- [ ] If it is assumed, the reason is written down (the device cannot report it) and everything that can change the device behind the program's back is listed.
- [ ] Every device feedback output on the module is either connected or deliberately left open, with a note.
- [ ] The state after a program restart is known: what the panel shows, and what command the logic sends at start-up.
- [ ] Each command input was checked against the module help for pulse or held level.

## 3. Naming checks

- [ ] One pattern throughout: `Device_Function_Action`.
- [ ] Every feedback signal ends in `_Fb`.
- [ ] Every press carries its panel prefix.
- [ ] No signal named as a state (`_State`, `_Is_On`) is really a request.
- [ ] No signal is named `0`, `1` or `local` by accident. They are reserved.
- [ ] No two different signals differ only by case or abbreviation (`Vol_Up`, `vol_up`, `VolUp`).

## 4. Prove it from the device side

Testing from the panel cannot tell device feedback from assumed state. Change the state at the device (its own control, its software, a preset) and watch the panel.

| Change made at | Device responded? | Panel followed? |
|---|---|---|
| Panel | | |
| Device | | |

## Sample signal map

A fictional room: one touch panel, one DSP module.

| Signal name | Type | Driven by | Consumed by | Role |
|---|---|---|---|---|
| `TP1_Mute_Press` | D | Panel press 21 | Toggle | Press |
| `Mute_State` | D | Toggle | Panel fb 21, DSP `Mute_On`, NOT | **Assumed state** |
| (NOT output) | D | NOT | DSP `Mute_Off` | Command |
| `vol_up` | D | Panel press 22 | DSP `Level_Up` | Press |
| `VolDn_btn` | D | Panel press 23 | DSP `Level_Down` | Press |
| `DSP_Level` | A | DSP `Level_Value` | Panel analog fb 5 | Device feedback |
| (unnamed) | D | DSP `Mute_Is_On` | **nothing** | Device feedback, unconnected |

What the checklist finds:

- **Feedback:** the mute button shows `Mute_State`, an assumed state. The DSP's own `Mute_Is_On` goes nowhere. A mute made at the DSP will not show on the panel, and the next press will then appear to do nothing.
- **Restart:** the Toggle starts low, so the NOT output starts high. What the DSP module does with a high `Mute_Off` at start-up needs the module help.
- **Naming:** three styles in three presses. `Mute_State` is named as a state and is a request.

After review, the names follow one pattern: `TP1_Mute_Press`, `TP1_Vol_Up_Press`, `TP1_Vol_Dn_Press`, `DSP_Mute_Req`, `DSP_Mute_Fb`, `DSP_Level_Fb`. Panel feedback 21 is driven by `DSP_Mute_Fb`.
