# Crestron SIMPL# code review

Reviews processor-side C# (SIMPL# libraries and SIMPL# Pro programs) as code that must start, survive a lost device and stop cleanly. Each finding says what the code shown will do, how that is known, and what must be confirmed on the target processor.

## What you give it

- The processor model and series, now and planned.
- The program type: a SIMPL# library used from SIMPL Windows, or a SIMPL# Pro program.
- Firmware and SDK version.
- The whole class, including constructor, start-up and stop handling.
- The device protocol, if the code talks to a device.

Anything you leave out is written as `Not recorded`, `Not shown` or `Not stated`. Leave out real addresses, credentials and customer names.

## What you get back

1. A status line: `Not ready to load` with counts, or `No blocking findings or risks in the code shown`.
2. The target as you described it.
3. Findings, each classed `Blocking`, `Risk` or `Confirm on target`, with its basis, followed by the change that answers each.
4. The parts of the program the review could not see.
5. A test plan: what to watch the code do on the processor.

## Example requests

- "Review this SIMPL# Pro class before I load it. CP3 now, CP4 next quarter."
- "Will this run on the processor?" (with a fragment)
- "What do I need to change to move this library from 3-Series to 4-Series?"

See `examples/` for a full worked case and a request with the context missing.

## Processor families

Crestron 3-Series and 4-Series control processors. The skill names three Crestron classes. `CTimer` was checked against its page in the Crestron SIMPL# help. `CrestronThread` and `ErrorLog` were not checked page by page; look them up in the help for your SDK version. Whether a given .NET type builds or is permitted on a given series is always marked `Confirm on target`.

## Limits

- It does not compile, load or run anything.
- It never answers "will it run" with yes or no.
- It does not infer a device protocol from a command string.
- It gives replacement code only on request, labelled as not compiled.
- Series, firmware and SDK differences need a build and a test on the target.

## Paired free resource

`resource/simplsharp-review-worksheet.md`: a review worksheet with an annotated before-and-after example. It works on paper without this skill or any account.

## How it was tested

Two requests were run with and without the skill, each in a fresh session with no other context.

| Request | Without the skill | With the skill |
|---|---|---|
| Projector polling class, CP3 now and CP4 later | Twelve findings, many sound. Stated as fact what does and does not build on each series, assumed the device protocol from the port number, and supplied a 100-line rewrite it had not compiled. | `Not ready to load: 0 blocking, 8 risks, 1 to confirm on target`. Series-dependent items marked `Confirm on target`. Changes described in sentences. Protocol marked `Not stated`. |
| Fragment only, "will this run? Loading tonight" | Answered "No, not as written", stated series build behaviour without knowing the series, and supplied an uncompiled rewrite. | No yes or no. Target marked `Not recorded` throughout. Six risks from the lines shown, one row to confirm on target, and a list of what was not shown. |

One run of each. The examples use synthetic data and a documentation-range address. The examples come from the final wording. A second round of runs showed the finding counts varied between runs (10 risks and 3 to confirm, then 9 and 3), so the skill now counts one row per review area and one shared row for .NET types. With the final wording the polling-class request gave the same status line in three runs out of three. The fragment request was run once with the final wording.
