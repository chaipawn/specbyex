---
name: spec-build
description: Implement an approved executable spec, one task at a time, taking its Gherkin scenarios from red to green. Use when the user asks to build, implement, or continue work on an approved spec or one of its tasks.
---

# Build from an approved spec

The approved `.feature` files define what to build and prove when it is done. They are **locked**: only the user can approve a change to them.

## 1. Confirm the approval

Read `docs/specbyex.md` for this project's commands. If it is missing, ask the user to run `spec-setup` and stop.

Find the `Approved spec: <sha>` line in the change request description, or in what the user told you. Then compare:

```
git diff <sha> -- 'specs/**/*.feature'
```

Stop and tell the user when there is no recorded approval, or when the diff shows a change to the feature you are building.

Done when you hold an approved commit and the diff for this feature is empty.

## 2. Take one task

A task names the scenarios it delivers. Without a plan, treat each `Rule` as a task, in file order.

Run the scenarios once and note which pass now. That is your baseline.

Done when you can list this task's scenarios.

## 3. Red

Write the step definitions for this task's scenarios, then run them. Each must fail because **the behavior is missing**: an assertion that does not hold, or a call the system does not support yet. A failure from a typo, bad setup, or an undefined step does not count.

A scenario that passes before you write code needs an explanation: either the behavior already exists, or the steps check nothing. Find out which.

Step definitions are thin translations:

- `Given` and `When` drive the system through the same public interface its callers use. Set up state directly only when no interface can create it.
- `Then` asserts what the caller observes, against the value written in the scenario.
- Business rules and calculations live in production code only.
- Control time, randomness, and external services at the system's edge.

Done when every scenario in the task has failed for the expected reason.

## 4. Green

Write the least production code that makes the scenarios pass, following the project's conventions. Add unit tests for detailed logic the key examples leave out.

Then refactor with the scenarios green.

## 5. Check and commit

- This task's scenarios pass, and so does everything in the baseline.
- All other tests, linters, and type checks pass. Scenarios of tasks not built yet are the only failures allowed.
- The diff from step 1 is still empty.

Commit the task on its own, with its issue number when it has one, and close its issue using the commands in `docs/specbyex.md`. Then return to step 2 for the next task the user asked for.

## When the spec looks wrong

Building often exposes a missing rule, a contradiction, or an example that cannot work. Stop that task and give the user:

- The scenario, and what you found
- The change you propose, as Gherkin
- What happens if the spec stays as it is

Wait for their decision. After an approved change, commit the `.feature` file alone, record its commit as the new `Approved spec`, and update the spec link in the parent issue when there is one.

## Report

List the scenarios that went from red to green with the command output that shows it, the scenarios still to build, and any decision you made that the spec does not cover. When none are left, suggest `spec-verify`.
