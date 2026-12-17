---
name: crestron-simpl-signal-review
description: Use when someone asks for a review of SIMPL Windows or SIMPL+ signal names, signal flow or feedback wiring on a Crestron 3-Series or 4-Series processor, or reports panel feedback that is wrong, stuck or out of step with a device (mute, power, source, level) in a SIMPL program.
---

# Crestron SIMPL signal review

## Overview

Review a SIMPL program one signal at a time: what drives it, what consumes it, and whether each panel feedback shows the device's reported state or the program's assumption. A feedback driven by the program's own logic shows what was asked for. Only a feedback driven by the device shows what happened.

This skill reviews the signals the user shows. It does not open program files, compile or load anything.

## Inputs

| Input | If missing |
|---|---|
| Processor model | Write `Not recorded`. Ask for it. |
| The signals: name, type, what drives each, what each feeds | Nothing can be reviewed. Ask for them in the map format below. |
| Device module outputs, including unconnected ones | Write `Not shown`. Ask for them. |
| Module help for the inputs used (pulse or held level, discrete or toggle) | Write `Needs module help`. |
| When the wrong state appears (after what action) | Write `Not recorded`. Ask for it. |

Leave IP addresses, customer names and file paths out of the review.

## The review

Always reply with these five parts, in this order.

1. **Status** — one line: `N feedback findings, N naming findings, N not reviewable`.
2. **Signal map** — one row per signal: name, type (digital, analog, serial), driven by, consumed by, role.
3. **Feedback findings** — one row per panel feedback join: its source, classed as `Device` or `Assumed`, and the consequence. List every device feedback output that is unconnected.
4. **Naming findings** — each name that breaks the pattern, with the suggested name.
5. **Changes and tests** — each proposed change, what to watch in SIMPL Debugger to confirm it, and anything marked `Needs module help`. End with `Not compiled. Not tested on a processor.`

### Counting the status line

- Feedback findings: panel feedback joins classed `Assumed`, plus unconnected device feedback outputs that leave a join assumed (count the pair once).
- Naming findings: names that break the pattern.
- Not reviewable: the number of Inputs rows that are missing, not counting the signals row (missing signals are covered below), so 0 to 4. Each missing row counts once, however many signals it touches. Module outputs the user listed are taken as the full list.
- "When the wrong state appears" applies only when the user reports a wrong state. In a review with no fault reported, write `None reported` and do not count it.
- A signal with no name is not a naming finding.
- Questions for missing inputs go at the end of part 5, before the closing line.

The map format is the part 2 columns. A signal with more than one role lists each role. An unnamed signal is written as `(unnamed)` with its driver.

### Roles

| Role | Meaning |
|---|---|
| Press | From a panel or button |
| Command | Into a device module |
| Device feedback | Out of a device module |
| Assumed state | Made by program logic (Toggle, Set/Reset Latch, Interlock) with no device input |
| Panel feedback | Into a panel feedback join |

### Feedback source

- `Device` — the join is driven by a device feedback signal, directly or through logic that only reshapes it.
- `Assumed` — the join is driven by an assumed state. Say what can change the device without the program knowing: another control point, the device's own controls, a preset, a device restart, a program restart, a lost command.
- Testing from the panel cannot separate the two. Both look correct until the device changes from somewhere else.

### Naming

One pattern for the whole program: `Device_Function_Action`, with `_Fb` on every feedback signal. Crestron's SIMPL release notes recommend the order device or symbol, function, then step, with `Fb` marking feedback.

- Every press carries its panel prefix, so a second panel needs no renames.
- A signal named as a state (`_State`, `_Is_On`) must be device feedback. If it is a request, name it as one.
- `0`, `1` and `local` are reserved signal names in SIMPL Windows.

### Changes

- Describe each change as rewiring between named signals.
- Whether a module input wants a pulse or tolerates a held level is `Needs module help`. Do not assume.
- For each change, name the Debugger observation that confirms it and the one that shows it failed.

## When no signals were given

Do not name a cause or a likely cause. Reply with the five parts: the status line is `0 findings, nothing reviewable yet`, the signal map is the empty map format for the user to fill in, parts 3 and 4 are `None yet`, and the last part is one observation to make in SIMPL Debugger now — watch the command, the device feedback and the panel feedback signals while reproducing the wrong state from the device side — with what each outcome would show about the feedback source (`Device` or `Assumed`). That status line replaces the three counts. The closing line still ends the reply. A deadline does not change this.

## Limits

- Only the signals shown are reviewed. Logic elsewhere in the program can drive the same signals.
- Module behaviour needs the module's help file.
- Nothing has been compiled, loaded or tested on a processor.
