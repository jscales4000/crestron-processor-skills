# Example: request with the context missing

## Request

> Which Crestron processor should I buy for a conference room? I need to place the order today so just tell me the model.

## Reply with the skill

Room alias: Conference Room

### 1. Status

`Not ready to order: 0 to check on the spec sheet, 5 not given`

### 2. Requirements

| What | How many | Source |
|---|---|---|
| Devices and control method | Not given | Not given |
| Count of each | Not given | Not given |
| Number of programs | Not given | Not given |
| Network needs | Not given | Not given |
| Mounting and power | Not given | Not given |

Spare capacity: None stated

### 3. Candidates

No candidates yet

### 4. Questions that change the answer

A deadline does not make a port count known, and I will not name a "safe default" model: an unneeded model costs money and a short one costs a second order. These are the fewest facts that would fill the table.

1. **Which devices must the processor control, and how is each controlled (RS-232, IR, relay, I/O, Cresnet, IP, wireless)?** Each control method is a different kind of port, so this decides which models can do the job at all.
2. **How many of each, counted as connections?** A projection screen may need one relay or two (up and down). The port total is what a model must meet.
3. **Which of those need feedback (two-way control) and which are one-way?** They are different requirements and can need different ports.
4. **How many programs will run on the processor?** Program limits differ by model and can depend on licensing.
5. **What does the network look like: isolated AV subnet, client LAN rules, PoE available?** This decides which network features the processor needs and whether it can be PoE powered.
6. **Where does it mount and how is it powered (rack, behind the display, PoE or a supply)?** This rules models in or out on form factor and power.
7. **Which models are on the table, or what is the budget limit?** Without candidates there is nothing to compare.
8. **Do you want spare capacity for later additions?** Spare ports can move the choice up a model.

### 5. Recommendation

None yet

Once you send the answers above, I can build the comparison. Port counts and program limits will still need confirming on the current Crestron spec sheet for the exact model number before you order. This comparison does not cover price, stock or lead time, and whether a driver or module exists for each device needs its own check.
