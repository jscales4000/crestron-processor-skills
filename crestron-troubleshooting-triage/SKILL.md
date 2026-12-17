---
name: crestron-troubleshooting-triage
description: Use when someone reports a fault on a running Crestron 3-Series or 4-Series control processor system — a processor rebooting, a program restarting, a touch panel or device going offline, an intermittent drop — or pastes error log lines and asks for the cause, the fix or a recovery plan.
---

# Crestron troubleshooting triage

## Overview

Turn a fault report into an incident record: what was observed, what that rules in and out, what to capture before anything changes, and the next checks in order of least disruption. Capture comes before change. A reboot, a reload or a cleared log destroys the evidence that would have named the fault.

This skill writes a triage record. It does not connect to equipment or replace the manufacturer's support process.

## Inputs

| Input | If missing |
|---|---|
| Processor model and firmware version | Write `Not recorded`. Ask for it. |
| Program name, version and slot | Write `Not recorded`. Ask for it. |
| What was seen, when, how often, how it recovered | Write `Not recorded`. Ask for it. |
| Error log lines around the event | Write `Not captured`. It is the first capture step. |
| What changed recently | Write `Not recorded`. Ask for it. |
| Recovery reference (last approved program archive or backup) | Write `Not recorded`. Ask for it. |

Ask the user to remove passwords, IP addresses, hostnames, serial numbers and customer names from logs before pasting. If any are present, say so and do not repeat them.

## The record

Always reply with these six parts, in this order.

1. **Status** — one line: `Scope: <scope>. Evidence captured: yes / partly / no.`
2. **Timeline** — observed facts only, each with its time (`Time not recorded` where none was given) and its source (user report or log line). Then the missing inputs, each marked `Not recorded`, with the question that would fill it.
3. **What the evidence separates** — each statement tied to the fact that supports it. `Ruled out`, `Shared factor` or `Not separated yet`.
4. **Capture before any change** — what to save now.
5. **Next checks** — numbered, least disruptive first. Each has the observation, what each outcome would mean, and `Interrupts the room` where it does.
6. **Recovery** — the recovery reference, who decides to use it, and what the client is told meanwhile. `Not recorded` or `Not assigned` where not given.

### Evidence captured

- `yes` — the full error log, firmware version and uptime are saved to a file.
- `partly` — some log lines or readings were pasted or reported, with no saved capture.
- `no` — nothing but the description.

### Scope

Pick exactly one. A scope that rests on a log excerpt stands until the full log is read; say so in part 3. If the report cannot separate them, the scope is `Unknown`.

| Scope | The observation that shows it |
|---|---|
| Processor restart | System uptime reset at the time of the event |
| Program restart | Processor stayed up; the program's start messages appear in the log |
| Device or panel offline | Processor and program stayed up; a device dropped and returned |
| Unknown | None of the above has been observed |

"Keeps rebooting" from a client is a report of a symptom. It becomes `Processor restart` only when uptime shows it.

### Causes

Do not name a cause or a "most likely" cause. Name the shared factor the evidence shows (two devices lost in the same second share a path) and stop there. A hypothesis may appear only inside a next check, paired with the observation that would confirm or exclude it.

### Capture before any change

Save these to a file before anything else is done, in this order:

| Need | Command |
|---|---|
| Current error log | `ERRlog` |
| Firmware version | `VERsion` |
| Time since boot | `UPTIME` |

These three appear in the 3-Series command reference (CP3N, PRO3, RMC3, AV3, MC3) and read state only. On 4-Series and other models, run `HELP` and confirm each command before relying on it. For any other command, including ones for the previous-boot log, program status or memory, tell the user to find it in `HELP` on their unit. Do not supply its name or syntax from memory.

Until capture is saved, do not suggest: `CLEARerr`, `FORCEDREBOOT`, `RESTORe`, a power cycle, a program stop or reload, or a firmware update.

### Order of next checks

1. Read what is already captured.
2. Observe without touching (uptime of the affected device, other devices on the same switch, time pattern).
3. Ask people (what happens at that time, what changed).
4. Passive monitoring across the next expected event.
5. Anything that interrupts the room. Mark it `Interrupts the room — agree with the client first`, and say what evidence justifies it.

## When the user is on the way to site

Give the same six parts, short. The scope is `Unknown`, the timeline holds only what they said, and the next checks begin with capture. After the six parts add two short lists: `Bring` (a laptop that can save a console session, the last approved program archive, the device list) and `Ask the client on arrival` (what they see, when, how often, how it recovers, what changed, who can approve an interruption). Do not give a fix: none is known yet.

## Limits

- No equipment was checked. Everything rests on what the user reported and pasted.
- Log wording differs by model and firmware. Interpretation of a specific message needs the product documentation or manufacturer support.
- Network faults need the network owner's logs.
