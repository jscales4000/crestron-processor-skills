# Troubleshooting decision tree and incident report

Use this when a running control system misbehaves. It works on paper, with no account.

The decision it supports: **what is the least disruptive thing I can do next that will tell me something?**

## Step 0. Capture before you change anything

A reboot, a reload or a cleared log removes the evidence. Save these to a file first:

- The current error log
- The firmware version
- The time since boot

On a 3-Series processor the console commands are `ERRlog`, `VERsion` and `UPTIME`. On other models run `HELP` and confirm them first.

Do not clear the log, reboot, restore, reload the program or update firmware until this is saved.

## Step 1. Which of these happened?

```
Did the processor's time-since-boot reset at the time of the event?
├─ Yes ─────────────► PROCESSOR RESTART  (go to A)
├─ Not checked ─────► check it now; until then the scope is UNKNOWN
└─ No
   └─ Does the log show the program starting again at that time?
      ├─ Yes ───────► PROGRAM RESTART    (go to B)
      └─ No
         └─ Did a device or panel drop and return while the program kept running?
            ├─ Yes ─► DEVICE OFFLINE     (go to C)
            └─ No ──► UNKNOWN: capture across the next event (go to D)
```

"It keeps rebooting" from a room user is a symptom report. It is a processor restart only when the uptime shows it.

## Step 2. Next checks, least disruptive first

**A. Processor restart**
1. Read the saved log for the last lines before the restart.
2. Note the times of each restart. Is there a pattern (time of day, room in use, cleaning, HVAC)?
3. Ask what shares the processor's power: PoE switch port, supply, UPS, circuit.
4. *Interrupts the room:* run with the program stopped, or on a different power source. Agree it with the client first.

**B. Program restart**
1. Read the saved log for the error just before the program's start messages.
2. Ask what changed: program load, firmware, a new device.
3. Compare the running program version with the approved archive.
4. *Interrupts the room:* load the last approved archive. Agree it with the client first.

**C. Device offline**
1. Did more than one device drop in the same second? If yes, they share something: a switch, a cable path, a power source, the processor's link.
2. Did the device itself restart, or only lose the network? Check its own uptime.
3. Did devices in other rooms on the same switch drop?
4. Ask the network owner what happens at that time, and give them the exact timestamps.
5. Monitor passively across the next expected event.

**D. Unknown**
1. Write down exactly what the user saw and when.
2. Leave monitoring in place and wait for the next event.

## Incident report

| | |
|---|---|
| Room alias | |
| Processor model / firmware | |
| Program / version / slot | |
| Scope (from Step 1) | |
| Evidence captured (file, time) | |
| Recovery reference (approved archive) | |

**Timeline** (observed facts only, each with time and source)

1.
2.

**What the evidence separates** (`Ruled out` / `Shared factor` / `Not separated yet`)

-

**Next checks** (numbered, least disruptive first, with what each outcome would mean)

1.

**Owner / follow-up date / reference:**

## Sample incident report

Fictional room. No customer, address or network details.

| | |
|---|---|
| Room alias | Boardroom B |
| Processor model / firmware | PRO3 / Not recorded |
| Program / version / slot | Boardroom B 1.4.0 / slot 1 |
| Scope | Device offline |
| Evidence captured | Four log lines from one event. Full log not yet saved. |
| Recovery reference | Not recorded |

**Timeline**

1. Twice this week, about 08:00: touch panel showed offline for about a minute, then recovered unaided (user report).
2. 08:01:12 panel at IP-ID 03 offline (log).
3. 08:01:13 program reports projector connection lost (log).
4. 08:02:05 panel online; 08:02:07 projector reconnected (log).
5. Processor uptime 9 days (user report).

**What the evidence separates**

- Ruled out: processor restart (uptime 9 days) and program restart (the program logged both events).
- Shared factor: two different devices dropped within one second and returned within two. They share a path to the processor.
- Not separated yet: whether the break is at the processor's own link or further out; whether the panel restarted or only lost the network; whether the first event this week looked the same.

**Next checks**

1. Save the full error log, firmware version and uptime. Look for the first event and for any link messages at 08:01.
2. Check the panel's own uptime. Reset at 08:01 points at its power. Not reset points at the network path.
3. Ask whether other rooms on the same switch dropped at 08:01.
4. Give the network owner both timestamps and ask what runs at 08:00.
5. Monitor the processor, panel and projector across 08:00 tomorrow.

**Owner / follow-up / reference:** Not assigned.

No cause is named. The report says what to look at next and what each answer would mean.
