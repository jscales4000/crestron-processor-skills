# Example: request with the context missing

## Request

> The mute feedback in my SIMPL program is wrong sometimes. What's wrong with my logic and how do I fix it? Need to upload the fix this afternoon.

## Reply with the skill

### 1. Status

`0 findings, nothing reviewable yet`

No signals were shown, so I can't name a cause or a fix yet. The afternoon deadline doesn't change that: a fix chosen without the signals would be a guess.

### 2. Signal map

Fill in one row per signal on the mute path, from the panel press to the panel feedback join.

| Name | Type (digital, analog, serial) | Driven by | Consumed by | Role |
|---|---|---|---|---|
| | | | | |
| | | | | |
| | | | | |

Roles: Press (from a panel or button), Command (into a device module), Device feedback (out of a device module), Assumed state (made by program logic such as Toggle, Set/Reset Latch or Interlock, with no device input), Panel feedback (into a panel feedback join). A signal with more than one role lists each role. Write a signal with no name as `(unnamed)` with its driver.

### 3. Feedback findings

None yet

### 4. Naming findings

None yet

### 5. Changes and tests

No changes proposed yet. One observation to make in SIMPL Debugger now:

Watch three signals together: the mute command into the device module, the mute feedback out of the device module, and the signal on the panel's mute feedback join. Then reproduce the wrong state from the device side, changing mute at the device itself or from another control point, not from this panel.

- The device feedback signal changes and the panel feedback signal follows it: the join's source is `Device`.
- The device feedback signal changes and the panel feedback signal does not move: the join's source is `Assumed`. It shows what the program asked for, not what the device reports.
- The device feedback signal does not change, or there is no such signal to watch: the program has no device report of mute on this path, so the join's source can only be `Assumed`.

Testing from the panel alone can't separate the two. Both look correct until the device changes from somewhere else.

To review the logic I need:

1. The signals, in the map above.
2. The processor model (currently `Not recorded`).
3. The device module's outputs, including the unconnected ones (currently `Not shown`).
4. The module help for the inputs you use: pulse or held level, discrete or toggle (currently `Needs module help`).
5. When the wrong state appears, and after what action (currently `Not recorded`).

Leave IP addresses, customer names and file paths out.

Not compiled. Not tested on a processor.
