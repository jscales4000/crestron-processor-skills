---
name: crestron-processor-selection
description: Use when someone is choosing, comparing or about to order a Crestron 3-Series or 4-Series control processor for a room or system, asks which model fits a list of devices, or asks whether a given processor has enough ports, programs or network features for a job.
---

# Crestron processor selection

## Overview

Turn a room brief into a requirement-by-requirement comparison, so the order rests on the spec sheet and not on memory. A port count recalled from memory is a guess. Mark it as one.

This skill writes a comparison. It does not quote prices, check stock or replace the current Crestron spec sheet.

## Inputs

| Input | If missing |
|---|---|
| Devices to control and how each is controlled (RS-232, IR, relay, I/O, Cresnet, IP, wireless) | Write `Not given`. Ask for it. |
| Count of each | Write `Not given`. Ask for it. |
| Number of programs to run | Write `Not given`. Ask for it. |
| Network needs (isolated AV subnet, client LAN rules, PoE available) | Write `Not given`. Ask for it. |
| Mounting and power (rack, behind display, PoE or supply) | Write `Not given`. Ask for it. |
| Candidate models, or a budget limit | Ask which models are on the table. |
| Spare capacity wanted | Write `None stated`. |

Use a room alias. Leave customer names, addresses and quoted prices out of the comparison.

## The comparison

Always reply with these five parts, in this order.

1. **Status** — one line: `Ready to order: <model>` or `Not ready to order: N to check on the spec sheet, N not given`.
2. **Requirements** — one row for each control need, then always three more rows: number of programs, network needs, mounting and power. Each row: what, how many, where the number came from (`User` or `Not given`). Spare capacity is a line under the table, not a row.
3. **Candidates** — one column per model, one row per requirement. Each cell is exactly one of:
   - `Meets (user's spec figure)` — the user pasted or read out the figure.
   - `Meets (reference)` or `Does not meet (reference)` — the fact is in the reference table below.
   - `Check spec sheet` — everything else, including figures you believe you remember.
4. **Questions that change the answer** — every missing input, and facts about the room that would add or remove a requirement, each with why it matters.
5. **Recommendation** — the model to check first and the exact rows to confirm before ordering. Write `Ready to order` in the status line only when no cell for that model says `Check spec sheet` and no requirement says `Not given`.

### Counting the status line

- `N to check` is every `Check spec sheet` cell across all candidate columns. With no candidates it is 0.
- `N not given` is every requirement row marked `Not given`. When no devices were given at all, the requirements table has exactly five rows, each `Not given`: devices and control method, count of each, number of programs, network needs, mounting and power.
- A candidate cell on a `Not given` row is `Check spec sheet`.
- A row that needs a number of ports or a number of programs is `Check spec sheet` for every model: the reference table gives no counts, and the RMC4 program figure depends on a footnote. `Meets (reference)` is only for a need the table states outright, such as a Cresnet connection, an Ethernet connection, a built-in wireless gateway or PoE power.
- A count the user stated stays `User`, even when part 4 questions it.
- When there are no candidates or no requirements, the recommendation is `None yet`.

### Counting requirements

- Count connections, not devices. A projection screen may need one relay or two (up and down). Ask.
- Two-way control (feedback needed) and one-way control are different requirements. Record which.
- A requirement the user did not mention is `Not given`, not zero.

### Reference facts

These come from Crestron product pages. Anything not listed here is `Check spec sheet`.

| Model | Fact |
|---|---|
| RMC4 | Runs standalone, or as a controlled device in another 3-Series or 4-Series system's program (remote processing mode) with no program of its own. |
| RMC4 | Spec sheet lists support for up to 10 simultaneously running programs, with a licence footnote. Read the footnote. |
| RMC4 | Spec sheet lists a Cresnet network row and 100 Mbps Ethernet. |
| MC4 | Built-in infiNET EX wireless gateway. PoE powered. Onboard IR, COM, I/O, relay and Cresnet ports and gigabit Ethernet. Port counts: check spec sheet. |

Capabilities change with firmware and product revisions. The dated spec sheet for the exact model number wins over this table.

## When the user wants a model name today

A deadline does not make a port count known. Give the same five parts. If no devices were given, the status is `Not ready to order`, part 3 is the one sentence `No candidates yet`, and part 4 is the shortest list of facts that would fill the table. Do not name a "safe default" model: an unneeded model costs money and a short one costs a second order.

## Limits

- No price, stock, lead time or licensing cost.
- Port counts, memory, program limits and network features need the current spec sheet for the exact model number.
- Whether a device driver or module exists for the chosen processor needs its own check.
- Nothing has been tested on a processor.
