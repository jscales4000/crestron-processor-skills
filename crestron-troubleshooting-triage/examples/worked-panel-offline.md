# Worked example: panel offline at the same time each morning

## Request

Incident in Boardroom B (alias). PRO3, firmware not written down, program "Boardroom B 1.4.0" in slot 1. Twice this week the touch panel showed offline for about a minute around 8am, then came back on its own. Nobody changed anything. Uptime today shows 9 days so the processor did not reboot. Sanitized log lines from this morning:

```
Notice: TLDM.exe # 08:01:12 Device at IP-ID 03 is offline
Error: SimplSharpPro.exe [App 1] # 08:01:13 Projector client: connection lost
Notice: TLDM.exe # 08:02:05 Device at IP-ID 03 is online
Notice: SimplSharpPro.exe [App 1] # 08:02:07 Projector client: reconnected
```

What's the cause and what do I do?

## Reply with the skill

### 1. Status

Scope: Device or panel offline. Evidence captured: partly.

### 2. Timeline

Observed facts:

| Time | Fact | Source |
|---|---|---|
| Twice this week, around 8am (days not recorded) | Touch panel showed offline for about a minute, then came back on its own | User report |
| Today, time not recorded | Processor uptime read 9 days | User report |
| 08:01:12 today | `Device at IP-ID 03 is offline` | Log line (TLDM.exe) |
| 08:01:13 today | `Projector client: connection lost` | Log line (SimplSharpPro.exe, App 1) |
| 08:02:05 today | `Device at IP-ID 03 is online` | Log line (TLDM.exe) |
| 08:02:07 today | `Projector client: reconnected` | Log line (SimplSharpPro.exe, App 1) |
| Time not recorded | Nobody changed anything | User report |

Also given: PRO3, program "Boardroom B 1.4.0" in slot 1.

Missing inputs:

- Firmware version: `Not recorded`. What does the processor report as its firmware version?
- Full error log around the event: `Not captured`. Only four lines were pasted. It is the first capture step in part 4.
- The other event this week: `Not recorded`. Which day was it, at what time, and are there log lines for it?
- Which device is IP-ID 03: `Not recorded`. Is IP-ID 03 the touch panel in the program's device list?
- Recovery reference: `Not recorded`. Where is the last approved program archive or backup for "Boardroom B 1.4.0"?

The pasted lines contain no passwords, IP addresses, hostnames, serial numbers or customer names. Keep it that way in anything else you send.

### 3. What the evidence separates

- `Ruled out`: Processor restart. Uptime read 9 days today, so it did not reset at 08:01.
- `Not separated yet`: Program restart. The four pasted lines show App 1 logging before and after the drop with no program start messages between them, but that is an excerpt. The scope `Device or panel offline` rests on that excerpt and stands until the full log is read.
- `Shared factor`: The device at IP-ID 03 went offline at 08:01:12 and the projector client lost its connection at 08:01:13. They returned at 08:02:05 and 08:02:07. Two devices lost within one second and back within two seconds share a path.
- `Not separated yet`: Whether IP-ID 03 is the touch panel. The report says the panel went offline; the log says IP-ID 03. The device list would tie them together.
- `Not separated yet`: Whether the other event this week matches this one. There are no log lines for it.
- `Not separated yet`: Whether other devices in the room or on the same switch dropped at 08:01. Only two are visible in the excerpt.

You asked for the cause. The evidence does not name one, and I will not guess one. It shows a shared path between the IP-ID 03 device and the projector, a drop of about 53 seconds, and a time of day that has repeated.

### 4. Capture before any change

Save these to a file from the processor console now, in this order:

1. `ERRlog` — the current error log
2. `VERsion` — the firmware version
3. `UPTIME` — the time since boot

All three read state only and are in the 3-Series command reference, which covers the PRO3.

If you want the previous-boot log, program status or memory readings, find the command in `HELP` on your unit. I will not give those names from memory.

Until that file is saved, do not clear the error log, reboot or power cycle the processor, restore it, stop or reload the program, or update firmware. Each of those removes the evidence that would name the fault.

### 5. Next checks

1. **Read the full saved error log.** Look at 08:01 to 08:02 today and around 8am on the other day.
   - Program start messages for App 1 appear near the drop: the scope changes to `Program restart`.
   - No start messages, and the same two devices drop together on both days: the shared path holds across both events.
   - More devices drop in the same second: the shared path is wider than the panel and the projector.
   - Only one device drops on the other day: the two events may not be the same fault.
2. **Confirm IP-ID 03 in the device list of "Boardroom B 1.4.0".**
   - It is the touch panel: the log and the client's report describe the same event.
   - It is another device: the panel drop is not in the excerpt, and the full log needs reading for the panel's own IP-ID.
3. **Observe without touching: the uptime of the touch panel and of the projector.**
   - Their uptime reset near 08:01: the devices themselves restarted. Hypothesis to confirm or exclude: they lost power or restarted together.
   - Their uptime runs past 08:01: the devices stayed up and the link between them and the processor dropped.
4. **Observe without touching: which switch and ports the panel, the projector and the processor use, and whether other devices on that switch dropped at 08:01.**
   - Other devices on the same switch dropped too: the shared path is that switch or its uplink. The network owner's logs are needed to take it further.
   - Only these two dropped: the shared path is narrower than the switch.
5. **Ask people what happens around 8am.** Ask the client and the network owner about scheduled jobs, switch or power schedules, cleaning, and room power-up routines.
   - Something is scheduled at 08:01: a hypothesis to test at the next event, by comparing its exact time with the log.
   - Nothing is scheduled: the time pattern stays unexplained and check 6 matters more.
6. **Passive monitoring across the next 8am.** Keep a console session saving to a file from before 08:00 until after 08:05, and ask the network owner for switch logs for the same window.
   - The drop repeats at the same time with the same devices: the pattern is confirmed and timed to the second.
   - No drop: record the day and keep monitoring. Two events are too few to call a schedule.
7. **Anything that interrupts the room** — swapping a cable or switch port, restarting the panel or projector, restarting the program. `Interrupts the room — agree with the client first`. None is justified yet. Checks 1 to 6 have to point at one specific component before any of these is worth the interruption.

### 6. Recovery

- Recovery reference: `Not recorded`. Locate the last approved archive of "Boardroom B 1.4.0" before anyone considers a reload.
- Who decides to use it: `Not assigned`. Name that person now.
- What the client is told meanwhile: `Not recorded`. A suggested line: "The panel and the projector lost connection for about a minute at 8am and recovered on their own. The processor did not restart. We are capturing logs and watching the next 8am before changing anything."

Limits: no equipment was checked. This rests on what you reported and the four lines you pasted. Log wording differs by model and firmware, so the meaning of a specific message needs the product documentation or manufacturer support. A network fault needs the network owner's logs.
