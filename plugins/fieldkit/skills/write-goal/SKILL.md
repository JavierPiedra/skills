---
name: write-goal
description: Only when explicitly invoked, draft, review or repair a verifiable Codex goal. Produce a copy-ready /goal without starting it or carrying out the work.
---

# write-goal

Turn one objective into a short, verifiable request for Codex. Stay in authoring mode. Do not activate a goal, call Goal tools, start the described work or change project state.

## Establish the outcome

1. Use the request, subsequent corrections and applicable instructions. Read only the references needed to establish the target, authority, intended result and evidence. Reuse settled decisions.
2. A goal fits when progress may take several turns and the next action depends on what earlier checks reveal. If the user is choosing how to proceed, suggest a normal prompt for a single action or planning when the outcome is undecided. Honor an explicit request for a goal even for small tasks. Consult the [authoring guide](references/goal-authoring-guide.md) for other cases.
3. If choosing between plausible targets, outcomes or permissions would change the work materially, ask one focused question before making that choice. Leave routine implementation decisions to the executor. Research may have a clear deliverable even when the answer is unknown.

## Draft and review

Use the [template and examples](assets/goal-template.md) when useful. Preserve the requested deliverable, scope, existing permissions, approval points, exclusions and any supplied budget. A draft grants no new authority.

- State the observable change or artifact, who or what it serves, and where it belongs.
- Explain how to distinguish completion from a plausible partial result. For each required outcome, name the evidence that could show it. Include forbidden effects when they matter. Use only established benchmarks, environments, commands, fixtures and thresholds.
- Reference an accessible plan or specification when it carries necessary detail. Embed essential context if the executing thread will lack access. Add milestones, progress records, experiment rules or dependencies only when useful for this task.
- For genuine blockers, identify what would unlock the affected work and which independent actions can continue. Preserve the difference between missing evidence, an exhausted budget and a completed goal.
- Compare the draft to the request. Repair any missing condition, unsupported addition or criterion that could pass while the intended outcome fails. Leave room to change approach without changing what counts as success.

## Check the length

Use a deterministic tool to measure the exact final block in UTF-16 code units, for example JavaScript `text.length`. Count the `/goal` prefix, spaces and line breaks. Exclude fences and surrounding commentary. The **4,000-unit ceiling** is a fieldkit writing convention. Avoid claims about platform limits.

If the draft is too long, remove repetition and move supporting detail to accessible references. Recount after editing. Keep the outcome, evidence and material boundaries intact. If the requirements cannot fit or measurement is unavailable, state the limitation and label the draft unverified.

## Return the result

Respond in the user's language. For a draft or repair, return one copy-ready fenced block beginning with `/goal`, plus only material assumptions, questions or warnings. For a review alone, identify concrete gaps and their consequences. Omit empty sections and scores. Do not run the goal.
