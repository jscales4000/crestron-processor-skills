# Example: request with the context missing

## Request

> Crestron processor keeps rebooting at a client site. Client is angry and I'm driving there now. How do I fix it?

## Reply with the skill

### 1. Status

Scope: Unknown. Evidence captured: no.

There is no fix to give yet: nothing observed so far says what is restarting. The first job on site is to save the evidence before anyone reboots, reloads or clears anything.

### 2. Timeline

- Time not recorded — "Processor keeps rebooting" at a client site (user report, relayed from the client).

Missing inputs:

- Processor model and firmware version: Not recorded. Which processor is it, and what firmware is it running?
- Program name, version and slot: Not recorded. Which program is loaded, which version, in which slot?
- What was seen, when, how often, how it recovered: Not recorded. What does the client actually see (panels go blank, audio drops, everything stops)? At what times, how often, and does it come back by itself?
- Error log lines around the event: Not captured. This is the first capture step on arrival.
- What changed recently: Not recorded. Was there any program load, firmware update, new device, network change or power work before this started?
- Recovery reference: Not recorded. Where is the last approved program archive or backup, and what date is it?

### 3. What the evidence separates

- Not separated yet: processor restart, program restart, or a device or panel going offline. The only fact is the client's "keeps rebooting", which is a report of a symptom. It becomes a processor restart only when uptime shows it.
- Ruled out: nothing.
- Shared factor: none shown. One report with no times or log lines gives nothing to compare.

### 4. Capture before any change

Save these to a file from a console session, in this order, before anything else is done:

| Need | Command |
|---|---|
| Current error log | `ERRlog` |
| Firmware version | `VERsion` |
| Time since boot | `UPTIME` |

These three are in the 3-Series command reference (CP3N, PRO3, RMC3, AV3, MC3) and read state only. The model is not recorded, so if it is a 4-Series or another model, run `HELP` first and confirm each command before relying on it. For anything else you want (previous-boot log, program status, memory), find the command in `HELP` on that unit.

Until the capture is saved: no clearing the error log, no forced reboot, no restore, no power cycle, no program stop or reload, no firmware update. If the client or site staff offer to power cycle it before you arrive, ask them to leave it.

Before you send me any log, remove passwords, IP addresses, hostnames, serial numbers and customer names.

### 5. Next checks

1. Capture, then read it. Save the three items above and read the uptime against the time of the last reported event.
   - Uptime shorter than the time since the last event: the processor itself restarted. Scope becomes Processor restart.
   - Uptime longer than that, with the program's start messages in the log: scope becomes Program restart.
   - Uptime longer, no program start messages, a device dropping and returning: scope becomes Device or panel offline.
   - None of these visible: scope stays Unknown.
2. Observe without touching. Note which panels and devices are affected and which are not, whether the others on the same switch are up, and whether the event times follow a pattern (same time of day, same activity).
   - All devices affected together points at something they share; one device alone points at that device or its path. Neither is confirmed until the log times agree.
3. Ask people. What happens in the room at those times, and what changed recently (see the list below).
   - A change that lines up with the first event is the thing to check next; no change means the time pattern carries more weight.
4. Passive monitoring. Leave a console session logging to file across the next expected event.
   - An event caught with log lines around it replaces the client's description with an observed fact and settles the scope.
5. Anything that restarts, reloads or swaps equipment. Interrupts the room — agree with the client first. Nothing justifies this yet; it needs a scope from checks 1–4 and a saved capture.

### 6. Recovery

- Recovery reference: Not recorded. Confirm the last approved program archive is with you and note its date.
- Who decides to use it: Not assigned. Agree this with the client contact on arrival.
- What the client is told meanwhile: the first step is to record what the system is doing, because restarting it now would erase the information that identifies the fault. No cause or fix time can be promised until that is read.

**Bring**

- A laptop that can save a console session
- The last approved program archive
- The device list

**Ask the client on arrival**

- What do you see when it happens?
- When does it happen?
- How often?
- How does it recover?
- What changed before it started?
- Who can approve an interruption to the room?

Limits: no equipment was checked; this rests only on what you told me. Log wording differs by model and firmware, so reading a specific message needs the product documentation or manufacturer support. Network faults need the network owner's logs.
