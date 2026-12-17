---
name: crestron-simplsharp-code-review
description: Use when someone asks for a review of SIMPL# or SIMPL# Pro C# code for a Crestron 3-Series or 4-Series control processor, asks whether code will run or is safe to load on a processor, or is moving C# code between processor series.
---

# Crestron SIMPL# code review

## Overview

Review processor-side C# as code that must start, survive a lost device and stop cleanly on a control processor. Each finding says what the code shown will do, how that is known, and what has to be confirmed on the target. What compiles and what is allowed depends on the processor series and program type. Without the target, that part of the answer is unknown.

This skill reviews the code the user shows. It does not compile, load or run anything.

## Inputs

| Input | If missing |
|---|---|
| Processor model and series, now and planned | Write `Not recorded`. Ask for it. |
| Program type: SIMPL# library used from SIMPL Windows, or SIMPL# Pro program | Write `Not recorded`. Ask for it. |
| Firmware version and SDK or tool version | Write `Not recorded`. Ask for it. |
| The whole class, including constructor, start-up and stop handling | Write `Not shown` for each missing part. |
| The device protocol and its documentation | Write `Not stated`. Do not infer the protocol from a command string. |

Leave real IP addresses, credentials and customer names out. If the code contains any, say so once and refer to them as `<address>` or `<credential>`.

## The review

Always reply with these five parts, in this order.

1. **Status** — one line. With any `Blocking` or `Risk` finding: `Not ready to load: N blocking, N risks, N to confirm on target`. With neither: `No blocking findings or risks in the code shown: N to confirm on target`. Never "will run", "safe to load" or "production ready".
2. **Target** — series now, series planned, program type, firmware, SDK or tool version, device protocol. `Not recorded` or `Not stated` where not given, then the questions for the missing ones.
3. **Findings** — one row each: the construct, what it will do, class, and basis.
4. **Not shown** — the parts of the program this review could not see and what each would need to contain.
5. **Test plan** — observations to make on the processor before the room depends on the code.

### Counting the status line

- Each N is the number of findings rows of that class. Write `0` when there are none.
- `Blocking` and `Risk` findings get one row per area in "What to check" that has a problem, so at most nine. Two problems in one area share a row.
- All .NET types the code uses from outside Crestron namespaces share one `Confirm on target` row that lists them. Add another `Confirm on target` row only for a different dependency on the target.
- A construct that raises problems in two areas appears in both rows.
- A question that depends on code not shown is not a finding. It goes in part 4.

### Finding class

| Class | Meaning |
|---|---|
| Blocking | The code as shown fails in normal operation, for any target |
| Risk | The code works until an ordinary event happens (device unplugged, slow reply, program stop) |
| Confirm on target | Depends on series, program type, firmware or SDK |

### Basis

| Basis | Meaning |
|---|---|
| Code shown | Follows from the lines in front of you |
| Documented | Stated in the Crestron SIMPL# help. Name the class or member. |
| Needs test | Not known without the target |

Whether a .NET namespace or type builds or is permitted on a given series is always `Confirm on target` with basis `Needs test`. Do not state that something "won't build" or "works fine" on a series.

### What to check

| Area | Question |
|---|---|
| Start-up | Does the constructor do work that can block or throw? Is device start-up in `InitializeSystem` or later? |
| Threads and timers | Does every loop have an exit? Does program stop end it? Crestron documents `CrestronThread` and `CTimer` for this. |
| Blocking calls | Can a call wait forever on a device that does not answer? |
| Connection state | Is the result of connect checked? Is a lost connection noticed and retried? |
| Exceptions | Does an exception inside a thread or callback end polling silently? |
| Logging | Do faults reach the error log? Crestron documents `ErrorLog` for this. |
| Data handling | Does the code assume one read is one whole reply? |
| Shared state | Is a field written on one thread and read on another? |
| Fixed values | Are addresses, ports or credentials hard-coded? |

### Changes

Changes go directly after the findings table, inside part 3. Describe each change in a sentence against the finding it answers. Hard-coded addresses, ports and credentials are class `Risk`. Give replacement code only when the user asks for it, start it with the line `// Not compiled. Not tested on a processor.`, and use only members the user's code already uses or that you name as `Documented`.

## When the user asks "will it run?"

Do not answer yes or no. Give the same five parts. If only a fragment was pasted, review the fragment, list everything else under `Not shown`, and ask for the target. A load planned for tonight does not change what is known.

## Limits

- Nothing was compiled or run.
- Series, firmware and SDK differences need a build and a test on the target.
- Device behaviour needs the device's protocol document.
- The review covers only the code shown.
