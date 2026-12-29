# Contributing to specbyex

This repository contains agent skills, one folder each under `skills/`. `README.md` describes the workflow.

## Rules for skills

- **Portable**: assume nothing about the user's machine, workspace, language, or agent. Project choices come from `docs/specbyex.md` in the user's repository.
- **Self-contained**: a skill refers only to files in its own folder, because skills can be installed one at a time. Mention another skill by name only.
- **Provider-neutral**: say "change request" and "issue". Git provider commands live only in `skills/spec-setup/<provider>.md`.
- **Checkable steps**: end a step with a condition the agent can test.
- **Approval gates**: a skill that asks for approval ends its turn there.

`docs/specbyex.md` is the interface between the skills. When its template in `spec-setup` changes, check every skill that reads it.

## Testing a change

Run the changed skill in a throwaway repository outside any workspace with its own agent instructions. Include a case where the skill must refuse or report a problem, such as a spec changed after approval. Use a fake provider CLI rather than creating real issues.
