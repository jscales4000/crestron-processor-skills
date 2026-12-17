# Crestron processor skills

Five self-contained skills for integrators working with Crestron 3-Series and 4-Series control processors. Each is a folder with a `SKILL.md` an AI assistant can load, a public `README.md`, worked examples and a free resource that works on paper.

Status: built and tested in fresh AI sessions. Not tested on hardware. This is an independent project, not affiliated with or endorsed by Crestron Electronics. Crestron product names are trademarks of their owner. The current Crestron documentation for your exact model wins over anything here.

## Which one do I use?

| You are… | Use | It gives you |
|---|---|---|
| Choosing or about to order a processor | `crestron-processor-selection` | A requirement-by-requirement comparison and the spec sheet lines to confirm |
| Finishing a first pass on a room and writing it up | `crestron-commissioning-handoff` | A handoff record that separates what was observed from what is assumed |
| Writing or reviewing SIMPL Windows logic | `crestron-simpl-signal-review` | A signal map, feedback classed as device or assumed, and naming fixes |
| Writing or reviewing processor-side C# | `crestron-simplsharp-code-review` | Findings classed by what is known, and a test plan for the processor |
| Facing a fault on a running system | `crestron-troubleshooting-triage` | An incident record: what to save first and what to check next |

## When two seem to fit

- **A panel shows the wrong state.** In a room you are handing over, use the commissioning handoff to record it. If you have the program open and want to find why, use the SIMPL signal review. If the room was accepted and has now started doing it, use troubleshooting triage.
- **Code or logic versus a live fault.** The two review skills look at what you paste. Troubleshooting triage looks at what the system did. Start with triage when something in service has failed, and bring its record to a review afterwards.
- **Moving a program to a new processor.** Selection answers whether the new model has the ports. The SIMPL# review answers what in the code must be confirmed on the new series.

## What all five have in common

- They work from what you report. None connects to equipment.
- Missing details are written as `Not recorded` or `Not given` and asked for. They are not filled in.
- They do not certify, accept, or declare anything ready on a deadline.
- They ask for a room alias and for passwords, addresses and customer names to be left out.
- Each names its limits and what needs the product documentation or a test on the equipment.

## Free resources

| Skill | Resource |
|---|---|
| Selection | `crestron-processor-selection/resource/processor-selection-worksheet.md` |
| Commissioning | The processor handoff kit (offline HTML worksheet and two one-page PDFs), held outside this repository |
| SIMPL review | `crestron-simpl-signal-review/resource/signal-review-checklist.md` |
| SIMPL# review | `crestron-simplsharp-code-review/resource/simplsharp-review-worksheet.md` |
| Troubleshooting | `crestron-troubleshooting-triage/resource/troubleshooting-decision-tree.md` |

## License

MIT. See `LICENSE`.
