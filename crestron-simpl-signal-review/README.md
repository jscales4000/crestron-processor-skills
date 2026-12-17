# Crestron SIMPL signal review

Reviews the signal names and feedback wiring in a SIMPL Windows or SIMPL+ program. It is built around one question for every panel feedback: is it showing what the device reported, or what the program assumed?

## What you give it

- The processor model.
- The signals: name, type, what drives each and what each feeds.
- The device module's outputs, including the ones left unconnected.
- When the wrong state appears, if you are chasing a fault.

Anything you leave out is written as `Not shown` or `Not recorded`. Leave out IP addresses, customer names and file paths.

## What you get back

1. A status line counting feedback findings, naming findings and things it could not review.
2. A signal map: each signal with its driver, its consumers and its role.
3. Each panel feedback classed as `Device` or `Assumed`, with the consequence.
4. Each name that breaks the pattern, with a suggested name.
5. The proposed changes, what to watch in SIMPL Debugger to confirm each, and anything that needs the module's help file.

## Example requests

- "Review the signal names and feedback in this part of my program." (with the joins and logic listed)
- "The mute feedback in my SIMPL program is wrong sometimes."
- "Is this toggle logic a sound way to drive the mute button?"

See `examples/` for a full worked case and a request with the context missing.

## Processor families

Crestron 3-Series and 4-Series control processors programmed in SIMPL Windows. The naming pattern follows the order Crestron's SIMPL release notes recommend, and the reserved names (`0`, `1`, `local`) come from the SIMPL Windows help.

## Limits

- It reviews only the signals you show. Logic elsewhere in the program can drive the same signals.
- With no signals it names no cause. It asks for the map and gives one Debugger observation to make.
- Whether a module input wants a pulse or a held level needs the module's help file.
- Nothing has been compiled, loaded or tested on a processor.

## Paired free resource

`resource/signal-review-checklist.md`: a naming and feedback checklist with a sample signal map. It works on paper without this skill or any account.

## How it was tested

Two requests were run with and without the skill, each in a fresh session with no other context.

| Request | Without the skill | With the skill |
|---|---|---|
| Mute toggle with the DSP's own feedback unconnected | Found the assumed feedback and the naming drift. Also asserted how the Toggle and module behave at restart and recommended specific rewiring without the module help. | Same core finding, as a signal map with roles. One feedback finding, four naming findings, one input (module help) marked not reviewable. Module behaviour marked `Needs module help`. |
| "Mute feedback is wrong sometimes", no signals, deadline | Opened with a "most likely" cause and a list of others before seeing any logic. | `0 findings, nothing reviewable yet`. Empty map to fill in and one Debugger observation. |

One run of each. The baseline on the worked case was already sound; the skill's gain there is the fixed shape and the marked unknowns. The examples use synthetic data and come from the final wording. A second round of runs showed the "not reviewable" count varied between runs (3, then 2), so the counting rule was tightened. With the final wording the mute-toggle request gave the same status line in three runs out of three, and the no-signals request gave the same line as before in one run.
