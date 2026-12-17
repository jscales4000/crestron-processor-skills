# Worked example: mute toggle with assumed feedback

## Request

> Can you review the signal names and feedback in this bit of my SIMPL Windows program? CP4, one touch panel, one DSP module.
>
> Touch panel joins:
> - press 21 -> TP1_Mute_Press
> - fb 21 <- Mute_State
> - press 22 -> vol_up
> - press 23 -> VolDn_btn
> - analog fb 5 <- DSP_Level
>
> Logic:
> - TP1_Mute_Press -> Toggle symbol -> Mute_State
> - Mute_State -> DSP module input "Mute_On"
> - NOT(Mute_State) -> DSP module input "Mute_Off"
> - vol_up -> DSP module "Level_Up", VolDn_btn -> DSP module "Level_Down"
>
> DSP module outputs:
> - "Mute_Is_On" -> (not connected)
> - "Level_Value" -> DSP_Level
>
> It all works when I test from the panel.

## Reply with the skill

### 1. Status

`1 feedback findings, 4 naming findings, 1 not reviewable`

Inputs: processor model CP4. Signals shown. Device module outputs shown. Module help: `Needs module help`. When the wrong state appears: `None reported`.

### 2. Signal map

| Name | Type | Driven by | Consumed by | Role |
|---|---|---|---|---|
| `TP1_Mute_Press` | Digital | Touch panel press 21 | Toggle symbol | Press |
| `Mute_State` | Digital | Toggle symbol | Touch panel fb 21; DSP module input `Mute_On`; NOT symbol | Assumed state; Command; Panel feedback |
| `(unnamed)` | Digital | NOT symbol, from `Mute_State` | DSP module input `Mute_Off` | Assumed state; Command |
| `vol_up` | Digital | Touch panel press 22 | DSP module input `Level_Up` | Press; Command |
| `VolDn_btn` | Digital | Touch panel press 23 | DSP module input `Level_Down` | Press; Command |
| `DSP_Level` | Analog | DSP module output `Level_Value` | Touch panel analog fb 5 | Device feedback; Panel feedback |
| `(unnamed)` | Digital | DSP module output `Mute_Is_On` | Nothing (not connected) | Device feedback |

### 3. Feedback findings

| Panel feedback join | Source | Class | Consequence |
|---|---|---|---|
| fb 21 (mute) | `Mute_State`, the Toggle symbol output | `Assumed` | The button shows what the program asked for, not what the DSP did. The DSP's mute can change without the program knowing: another control point, the DSP's own controls, a preset recall, a DSP restart, a program restart, or a lost command. After any of these the button can show the opposite of the real mute state, and the next press sends the command the Toggle expects, not the one the room needs. |
| analog fb 5 (level) | `DSP_Level`, from DSP module output `Level_Value` | `Device` | Shows the level the DSP reports. No finding. |

Unconnected device feedback outputs:

- `Mute_Is_On` is not connected. It is the device's report of mute, and it is the output that should drive fb 21. This and the fb 21 row above are one finding.

"It all works when I test from the panel" does not clear this. Testing from the panel cannot separate `Device` from `Assumed`: both look correct until the DSP changes from somewhere else.

### 4. Naming findings

Pattern: `Device_Function_Action`, with `_Fb` on every feedback signal, and the panel prefix on every press.

| Name | Problem | Suggested name |
|---|---|---|
| `Mute_State` | Named as a state, but it is a request made by the Toggle symbol, not device feedback. No device prefix. | `DSP_Mute_On` (it is the command into `Mute_On`) |
| `vol_up` | No panel prefix, lower case, no action. | `TP1_Vol_Up_Press` |
| `VolDn_btn` | No panel prefix, abbreviated, `_btn` instead of an action. Does not match `vol_up`. | `TP1_Vol_Down_Press` |
| `DSP_Level` | Device feedback without `_Fb`. | `DSP_Level_Fb` |

`TP1_Mute_Press` fits the pattern. The unnamed NOT output is not a naming finding; when you name it, `DSP_Mute_Off` fits.

### 5. Changes and tests

**Change 1. Drive the mute button from the device.**
Connect DSP module output `Mute_Is_On` to a new signal `DSP_Mute_Fb`. Move touch panel fb 21 from `Mute_State` to `DSP_Mute_Fb`.

- Confirms it: in SIMPL Debugger, watch `TP1_Mute_Press`, `Mute_State` and `DSP_Mute_Fb`. Change mute from the DSP side (its own controls or another control point) without touching the panel. `DSP_Mute_Fb` changes and fb 21 follows, while `Mute_State` does not move.
- Shows it failed: `DSP_Mute_Fb` stays where it was when the DSP's mute changes, or it only changes when `Mute_State` does. Then the module is not reporting mute on that output; check the module help for `Mute_Is_On`.

**Change 2. Stop the Toggle deciding the command on its own.**
After change 1 the button shows the truth, but `Mute_State` is still an assumed state. If the DSP is muted from elsewhere, the Toggle can be out of step, and the first press sends the command the DSP is already obeying, so the press appears to do nothing. Rewire so the command is chosen from `DSP_Mute_Fb`: `TP1_Mute_Press` while `DSP_Mute_Fb` is low drives `Mute_On`; `TP1_Mute_Press` while `DSP_Mute_Fb` is high drives `Mute_Off`. The choice must be made once per press, so that `DSP_Mute_Fb` changing while the button is still held does not fire the opposite command.

- Confirms it: mute the DSP from the device side, then press the panel button once. In Debugger, the signal into `Mute_Off` goes high, the signal into `Mute_On` stays low, and `DSP_Mute_Fb` goes low.
- Shows it failed: the signal into `Mute_On` goes high on that press, or both command signals go high during one held press, or `DSP_Mute_Fb` flips more than once per press.

**Change 3. Rename.**
Rename the four signals in part 4. `vol_up` and `VolDn_btn` keep their wiring.

- Confirms it: in Debugger, `TP1_Vol_Up_Press` and `TP1_Vol_Down_Press` go high on presses 22 and 23, and `DSP_Level_Fb` still moves fb 5.
- Shows it failed: a renamed signal never changes, which means one end kept the old name and the signal is now split in two.

**Needs module help**

- `Mute_On` and `Mute_Off`: pulse or held level. Today `Mute_State` holds one of them high the whole time, and the NOT output holds `Mute_Off` high from program start. Whether the module tolerates that is `Needs module help`.
- `Level_Up` and `Level_Down`: pulse or held level, and what a held press does.
- `Mute_Is_On`: when the module updates it (on every device report, or only after its own commands).

**Limits**

Only the signals shown are reviewed. Logic elsewhere in the program can drive the same signals.

**Questions**

1. Can you send the module help text for `Mute_On`, `Mute_Off`, `Level_Up`, `Level_Down` and `Mute_Is_On`?

Not compiled. Not tested on a processor.
