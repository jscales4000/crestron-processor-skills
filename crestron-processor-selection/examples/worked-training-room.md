# Worked example: training room

## Request

> Planning a training room. Two displays on RS-232, a DSP controlled over IP, one cable box on IR, two relays for the projection screens, one 10 inch touch panel on Ethernet, and a Cresnet occupancy sensor. I want to run the room program plus a second small monitoring program. Budget is tight. RMC4, MC4 or CP4 — which one do I order?

## Reply with the skill

### 1. Status

Not ready to order: 21 to check on the spec sheet, 2 not given

### 2. Requirements

| # | What | How many | Source |
|---|---|---|---|
| 1 | Displays, RS-232 (one-way or two-way not stated) | 2 | User |
| 2 | DSP, IP control | 1 | User |
| 3 | Cable box, IR | 1 | User |
| 4 | Projection screens, relay | 2 | User |
| 5 | 10 inch touch panel, Ethernet | 1 | User |
| 6 | Occupancy sensor, Cresnet | 1 | User |
| 7 | Number of programs (room program plus a small monitoring program) | 2 | User |
| 8 | Network needs (isolated AV subnet, client LAN rules, PoE available) | Not given | Not given |
| 9 | Mounting and power (rack, behind display, PoE or supply) | Not given | Not given |

Spare capacity: None stated.

### 3. Candidates

| # | Requirement | RMC4 | MC4 | CP4 |
|---|---|---|---|---|
| 1 | 2 x RS-232 | Check spec sheet | Check spec sheet | Check spec sheet |
| 2 | DSP over IP (Ethernet connection) | Meets (reference) | Meets (reference) | Check spec sheet |
| 3 | 1 x IR | Check spec sheet | Check spec sheet | Check spec sheet |
| 4 | 2 x relay | Check spec sheet | Check spec sheet | Check spec sheet |
| 5 | Touch panel on Ethernet (Ethernet connection) | Meets (reference) | Meets (reference) | Check spec sheet |
| 6 | Cresnet occupancy sensor (Cresnet connection) | Meets (reference) | Meets (reference) | Check spec sheet |
| 7 | 2 programs | Check spec sheet | Check spec sheet | Check spec sheet |
| 8 | Network needs | Check spec sheet | Check spec sheet | Check spec sheet |
| 9 | Mounting and power | Check spec sheet | Check spec sheet | Check spec sheet |

`Check spec sheet` cells: RMC4 6, MC4 6, CP4 9. Total 21.

Notes on the cells:

- Rows 1, 3, 4 and 7 need a number of ports or programs. My reference gives no port counts for any model, so they are `Check spec sheet` everywhere.
- Row 7, RMC4: the spec sheet lists support for up to 10 simultaneously running programs, with a licence footnote. Read the footnote before you count on two programs.
- CP4 is not in my reference at all, so every CP4 cell is `Check spec sheet`.

### 4. Questions that change the answer

1. **Network needs (not given).** Is the AV gear on an isolated subnet or on the client LAN, and are there client LAN rules? Is a PoE switch port available? This decides whether the processor's Ethernet fits the network, and whether a PoE-powered model can be powered at all.
2. **Mounting and power (not given).** Rack, behind a display or elsewhere? PoE or a power supply? This can rule a model in or out on form factor and power alone.
3. **Projection screens: how many relays in total?** You gave two relays, and I kept that count. A screen may need one relay or two (up and down). If each screen needs two, row 4 becomes four relays.
4. **Displays: one-way or two-way RS-232?** Do you need feedback (power state, input) from the displays? Two-way and one-way control are different requirements and the port must support the one you need.
5. **Cable box IR: one-way only?** Confirms that a single IR output is the whole requirement.
6. **Is the RMC4 standalone here?** It can run standalone or as a controlled device in another 3-Series or 4-Series system's program, with no program of its own. Your two programs need it running standalone.
7. **Anything wireless in the room?** A wireless device would add a requirement. The MC4 has a built-in infiNET EX wireless gateway; that only matters if you need it.
8. **Any I/O (contact closures, sensing inputs)?** Not mentioned, so not counted. Not mentioned is not zero.
9. **Spare capacity wanted?** None stated. Any spare port you want raises the counts in rows 1, 3 and 4.
10. **Budget limit?** I do not quote prices. A figure from you would only be used to drop a candidate you rule out.

### 5. Recommendation

Check the **MC4** first. It ties with the RMC4 for the fewest open cells (6), and my reference states outright that it has onboard IR, COM, I/O, relay and Cresnet ports and gigabit Ethernet, so only the counts are open. For the RMC4 the reference does not confirm that those port types exist at all.

Confirm these rows on the current MC4 spec sheet before ordering:

- Row 1: at least 2 COM ports, and two-way RS-232 if you need display feedback.
- Row 3: at least 1 IR port.
- Row 4: at least 2 relays, or 4 if each screen needs up and down.
- Row 7: 2 simultaneously running programs.
- Row 8: network needs, once you give them. The MC4 is PoE powered, so a PoE source must be available.
- Row 9: mounting and power, once you give them.

If the MC4 falls short on any row, run the same rows on the RMC4 spec sheet (including the program licence footnote), then all nine rows on the CP4.

Limits: no price, stock, lead time or licensing cost here. The dated spec sheet for the exact model number wins over anything above. Whether a driver or module exists for each device on the chosen processor needs its own check. Nothing has been tested on a processor.
