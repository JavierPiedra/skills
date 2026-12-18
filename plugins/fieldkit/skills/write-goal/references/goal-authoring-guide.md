# Choosing a goal and its evidence

## When to use a goal

| The user needs | Suggest |
| --- | --- |
| A single answer or a short, linear action | An ordinary prompt |
| A decision about the target, outcome or constraint | A focused question or a plan |
| One verifiable objective that may take several attempts | A goal |
| A reusable procedure | A skill |
| Guidance that applies across repository tasks | Repository instructions |
| Work that must start or repeat on a schedule | A scheduled task |

Separate the subject of the work from the requested action. A goal to investigate a scheduled job does not authorize scheduling anything. If the user chose a goal, help them write it.

## Match the evidence to the request

| Result | Relevant evidence | Gap to watch for |
| --- | --- | --- |
| A behavior change | The starting state, user action, expected result and any prohibited effects | A build can succeed while the user action still fails. |
| A performance improvement | The agreed baseline, comparable conditions, metric and threshold | An invented target or a different workload can change the decision. |
| An artifact | The intended reader, required content, observable use or agreed rubric | File creation alone says little about usefulness. |
| Research | Sources, scope, supported findings, hypotheses and inaccessible evidence | A report of uncertainty can fulfill an investigation while leaving a request for an exact measurement open. |

For example, if the request requires an import to be atomic, a failure message proves only what the user saw. Include evidence that the failed import left no partial writes.

## When additional detail helps

- Include decisions or references needed to carry the work into another session. Reuse an existing progress record if it serves that purpose.
- Add a checkpoint where evidence changes what happens next. Describe experiment conditions when a fair comparison matters.
- Preserve actual budgets, approval steps and recovery requirements. Avoid default retry counts, logging rules or invented permissions.
- For missing access or data, name the affected check, the remaining independent work and the input needed to proceed.
- Let the executing session handle activation, progress and completion. Writing a budget into a goal does not configure a runtime control.
