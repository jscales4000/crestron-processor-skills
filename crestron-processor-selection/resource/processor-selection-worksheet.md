# Processor selection worksheet

Fill this in before you order a control processor. It works on paper, with no account and no software.

The decision it supports: **which model do I check first, and which lines of its spec sheet must I read before ordering?**

## 1. The room

| | |
|---|---|
| Room alias | |
| Mounting (rack, behind display, credenza) | |
| Power available (PoE port, outlet) | |
| Network rule (shared client LAN, isolated AV network) | |
| Programs to run | |
| Spare capacity wanted | |

## 2. What must be controlled

Count connections, not devices. Write `Not known` instead of leaving a line blank.

| Control type | Devices | Connections needed | Two-way feedback needed? |
|---|---|---|---|
| RS-232 / COM | | | |
| IR or one-way serial | | | |
| Relay | | | |
| Digital input / I/O | | | |
| Cresnet | | | |
| Ethernet (IP-controlled devices, touch panels) | | | |
| Wireless (infiNET EX or other) | | | |

Questions that often change the count:

- Does each screen or lift need one relay, or separate up and down?
- Does any serial device need feedback? One-way ports cannot give it.
- Will a second panel, sensor or display be added within a year?

## 3. Candidates

One column per model. Fill each cell from the dated spec sheet for the exact model number. Write the figure and tick it, or write `Short`.

| Requirement | Needed | Model A: | Model B: | Model C: |
|---|---|---|---|---|
| COM ports | | | | |
| IR / serial ports | | | | |
| Relays | | | | |
| I/O ports | | | | |
| Cresnet | | | | |
| Programs | | | | |
| Network features | | | | |
| Power | | | | |
| Mounting | | | | |

Spec sheet date and revision read: ______________________

## 4. Decision

- Lowest-cost model with no `Short` cell: ______________________
- Lines still to confirm before ordering: ______________________
- Confirmed by / date: ______________________

A model is ready to order when every cell in its column was read from the spec sheet, not remembered.

## Worked brief

**Training room A** (fictional). Two displays on RS-232, one DSP over IP, one cable box on IR, two projection screens on relays, one touch panel on Ethernet, one Cresnet occupancy sensor. Two programs. Tight budget. Candidates: RMC4, MC4, CP4.

| Control type | Devices | Connections needed | Two-way? |
|---|---|---|---|
| RS-232 / COM | 2 displays | 2 | Yes |
| IR | 1 cable box | 1 | No |
| Relay | 2 screens | 2 or 4 — **not known** until the screen controller type is checked | No |
| Cresnet | 1 sensor | 1 | Yes |
| Ethernet | DSP, touch panel | 2 | Yes |
| Programs | room, monitoring | 2 | — |

What the worksheet showed before any spec sheet was opened:

- The relay count is the open question. Two relays and four relays may point at different models.
- The second program needs the program-limit line and its licence footnote read for each candidate.
- With both COM connections used by the displays, a third serial device later would exceed a two-port model. The integrator wrote `None` against spare capacity knowingly.

The model was chosen only after the three spec sheets were read into section 3. The worksheet records which lines were read and when.
