---
name: spec-plan
description: Plan how to build an approved executable spec, splitting it into tasks that each deliver named scenarios, and create the issues once the user approves. Use after a spec is approved and before building it, when the work needs more than one task.
---

# Plan an approved spec

Decide how to build the spec and in what order. The spec already says what to build, so the plan refers to its rules and scenarios by title and leaves their content in the `.feature` files.

This skill ends when the approved plan is recorded. Building belongs to `spec-build`.

## 1. Confirm the approval

Read `docs/specbyex.md` for this project's commands. Run git commands from the repository root (`git rev-parse --show-toplevel`): in a subfolder, a path can match nothing and make a changed spec look unchanged.

Find `Approved spec: <sha>` in the change request description, or in what the user told you, and check that `git diff <sha> -- ':/specs/**/*.feature'` is empty for this feature. When git cannot find `<sha>`, run `git fetch origin <sha>`: a plain fetch skips a commit that is on no branch. If it is still missing, treat it as no approval. Never record another commit in its place unless the user approves the spec again.

With no approval, or a changed spec, tell the user and stop.

## 2. Choose the approach

Read the spec, its `SPEC.md`, and the code it touches. Settle:

- The public interface the scenarios will drive
- Where the behavior lives, and which existing modules change
- Data that must be stored or migrated
- How `SPEC.md` targets will be met and checked

Prefer the simplest approach that fits the existing code. When a choice is costly to reverse and the code does not settle it, ask the user, one question at a time, with options and a recommendation.

Done when every scenario could be built without another design decision from the user.

## 3. Split into tasks

Each task is a **vertical slice**: it takes some scenarios from red to green through every layer they need, and leaves the project working.

- Every scenario belongs to exactly one task. Keep a `Rule` together unless it is too big for one task.
- Order by dependency, then put the riskiest or most valuable first.
- A task fits in one focused session and one reviewable commit.
- Do groundwork inside the first task that needs it. Make it a task of its own only when it is too big for that, and say how to check it.
- Give each `SPEC.md` target to a task, with its check.
- The last task adds the plan's lasting decisions to `SPEC.md`, so they outlive the issues.

Done when you have matched the scenario list from the `.feature` files against the tasks and nothing is missing or repeated.

## 4. Ask for approval, then stop

Show the user:

- **Approach**: a few sentences, with any lasting decision and its reason
- **Tasks**: a numbered list with title, scenarios, and what each depends on
- **Risks**, and assumptions the user has not confirmed

If the plan shows that the spec is missing a rule or contradicts itself, propose the change as Gherkin. It needs its own approval through `spec-write` before you continue.

Ask for approval and end your turn. Create nothing until the user approves in their own message.

## 5. Record the plan

Use the commands in `docs/specbyex.md`:

- **Three or more tasks**: a parent issue holding the plan, and one task issue under it per task, created in dependency order so each can link to the tasks it depends on.
- **One or two tasks**: a single issue with a checklist.
- **No git provider**: `specs/<feature>/PLAN.md`, with the approved commit and the tasks as a checklist, committed on the spec branch. The last task deletes it.

Parent issue:

```markdown
## Goal
<one or two sentences>

## Spec
<link to the feature folder at the approved commit, which outlives the branch, and to the change request>

## Approach
<approach, lasting decisions, risks>
```

Task:

```markdown
## Spec
<path of the feature folder>

## Depends on
<task issues that must be closed first; omit when there are none or the provider links them>

## Delivers
- Rule: <rule title>
  - <scenario title>

## Notes
<what the builder needs that the spec and code do not show; omit when empty>
```

Then add the line that closes the parent issue on merge to the change request description, keeping its `Approved spec` line.

Report the links in build order.
