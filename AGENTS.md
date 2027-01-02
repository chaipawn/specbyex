# Contributing to specbyex

This repository contains agent skills, one folder each under `skills/`. `README.md` describes the workflow.

## Rules for skills

- **Portable**: assume nothing about the user's machine, workspace, language, or agent. Project choices come from `docs/specbyex.md` in the user's repository.
- **Self-contained**: a skill refers only to files in its own folder, because skills can be installed one at a time. Mention another skill by name only.
- **Short main file**: `SKILL.md` holds what every run needs. What only some runs need goes in a file in the same folder, and the step that needs it says when to read it.
- **Provider-neutral**: say "change request" and "issue". Git provider commands live only in `skills/spec-setup/<provider>.md`.
- **Checkable steps**: end a step with a condition the agent can test.
- **Approval gates**: a skill that asks for approval ends its turn there.

`docs/specbyex.md` is the interface between the skills. When its template in `spec-setup` changes, check every skill that reads it.

The approval check is repeated in step 1 of `spec-plan`, `spec-build`, and `spec-verify`. When one changes, check the others.

The definition of a lasting decision is repeated in step 4 of `spec-write` and step 2 of `spec-plan`. When one changes, check the other.

`spec-build` recognizes a plan's issue by the **Approach** section and the link to the feature folder in the template of `spec-plan` step 5. Keep them when that template changes.

## Testing a change

Run the changed skill in a throwaway repository outside any workspace with its own agent instructions. Include a case where the skill must refuse or report a problem, such as a spec changed after approval. Use a fake provider CLI rather than creating real issues.
