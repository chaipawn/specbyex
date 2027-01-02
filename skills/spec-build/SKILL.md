---
name: spec-build
description: Implement an approved executable spec, one task at a time, taking its Gherkin scenarios from red to green. Use when the user asks to build, implement, or continue work on an approved spec or one of its tasks, or to fix what `spec-verify` found.
---

# Build from an approved spec

The approved `.feature` files define what to build and prove when it is done. They are **locked**, and so are the goal, scope, and targets in `SPEC.md`: only the user can approve a change to them. Replacing or dropping a lasting decision recorded there needs their approval too, in the plan or through **When the spec looks wrong**.

## 1. Confirm the approval

Read `docs/specbyex.md` for this project's commands. If it is missing, ask the user to run `spec-setup` and stop.

Find the `Approved spec: <sha>` line in the change request description, or in what the user told you. With no change request, look for the latest one among the first lines of the branch's commit messages, where `<main>` is the up-to-date main branch, such as `origin/main`:

```
git log --format=%s <main>..HEAD | grep -m 1 '^Approved spec: '
```

Run git commands from the repository root (`git rev-parse --show-toplevel`): in a subfolder, a path can match nothing and make a changed spec look unchanged. Then compare:

```
git diff <sha> -- ':/specs/**/*.feature'
```

When git cannot find `<sha>`, run `git fetch origin <sha>`: a plain fetch skips a commit that is on no branch. If it is still missing, treat it as no approval. Never record another commit in its place unless the user approves the spec again.

Stop and tell the user when there is no recorded approval, or when the diff shows a change to the feature you are building.

Done when you hold an approved commit and the diff for this feature is empty.

When the user wants to fix what `spec-verify` found, read [FIX.md](FIX.md) now and follow it in place of steps 2 to 4.

## 2. Take one task

Read the feature's `.feature` files and its `SPEC.md`. Read the messages of this branch's commits too, with `git log <main>..HEAD`: they hold what earlier sessions decided. Then look for a plan: `specs/<feature>/PLAN.md`, or an issue that the change request closes and that has an **Approach** section and a link to this feature's folder. Any other issue it names, such as the one the work started from, is not a plan, even when it lists steps.

**Without a plan**, treat each `Rule` as a task, in file order.

**With a plan**, read it and follow its approach. If the approach does not work, stop and tell the user what failed and what you propose instead. Each task names the scenarios it delivers, a check, or both:

- Match what the user typed against this plan's tasks. Read them from their source, never from memory or from another numbered list. If it fits several or none, ask: "task 2" can be the second task or issue #2.
- If the user named no task, take the first open one that is not blocked.
- Take a task only when it is open, any scenarios it names are in this feature, and every task it depends on is done. Otherwise tell the user why, or which one comes first, and stop.
- When a task names neither scenarios nor a check, use the `SPEC.md` target it is about. If there is none, recommend a check and ask the user before building.

Say the task's title and its feature before you start.

`git status --porcelain` must be empty, because half-built work would count as already working. Otherwise list the files, ask the user whether they are unfinished work on this spec, and wait. Delete them only if the user says so.

- **Unfinished work on this spec**: treat it as a draft. Leave the scenarios it covers out of the baseline, and see each one fail in step 3. Parts that belong to later tasks stay uncommitted until then, without asking again.
- **Anything else**: the user decides what happens to it before you continue.

Run the scenarios once and note which pass now. That is your baseline.

Done when you can list this task's scenarios or name its check, nothing it depends on is still open, and every uncommitted file is accounted for.

## 3. Red

Take the task's scenarios one at a time through steps 3 and 4. A `Scenario Outline` counts as one, and is red when at least one of its rows is.

When the task has a check, run it before changing anything and note the result. A target should fail or show its current value. Groundwork may have nothing that fails: its check is that the baseline and the other tests still pass. Do not invent a test that only restates the code. A task without scenarios continues at step 4.

Write the scenario's step definitions, then run it. It is red only when its `Then` fails on an assertion because **the behavior is missing**. A failure from a typo, bad setup, or an undefined step does not count.

- **It fails on a missing call**: add just enough for the call to run, without the behavior, and run again. Until the `Then` runs, nothing shows that it checks anything.
- **It passes without new code**: earlier code may already cover it, or "nothing happens" may be the right answer. Break that behavior briefly to see the `Then` fail, then undo the break. If it still passes, find out whether the steps check nothing or the break never ran.

Step definitions are thin translations:

- `Given` and `When` drive the system through the same public interface its callers use. Set up state directly only when no interface can create it.
- `Then` asserts what the caller observes, against the value written in the scenario.
- Business rules and calculations live in production code only.
- Control time, randomness, and external services at the system's edge.

Done when you have seen this scenario's `Then` fail on an assertion, or noted the first result of the check when there are no scenarios.

## 4. Green

Write the least production code that makes the scenario, or the task's check, pass, following the project's conventions.

Detailed logic that the key examples leave out gets unit tests:

- Write each one before the logic it covers, and see it fail on an assertion. If it passes at once, break that logic briefly to see it fail, then undo the break.
- Take the expected value from the spec, or work it out by hand from the rule, never from the code or the same formula.
- Test through the module's public interface, and replace only what is outside the system.

Then refactor with the scenarios green, and return to step 3 for the task's next scenario.

Done when every scenario in the task has gone from red to green, and you have seen every new unit test fail.

## 5. Check and commit

- This task's scenarios and its check pass, and so does everything in the baseline.
- All other tests, linters, and type checks pass. Scenarios of tasks not built yet are the only failures allowed.
- Change what an existing test expects only when the approved spec changes it. Delete or skip one only when its behavior is gone, or when a scenario or a new test at the public interface checks the same thing. When one fails for any other reason, fix the code.
- The diff from step 1 is still empty for this feature.

Commit the task on its own, with its issue number when it has one. Later sessions cannot see this chat, so put in the message:

- Each scenario delivered, with the line that showed it failing
- The task's check, with its result before and after
- Each decision the spec does not cover, with its reason

Leave out what the diff shows, and any secret or personal data: a pushed message cannot be taken back. Afterwards, `git status --porcelain` shows nothing that belongs to the task.

Add new commits only. Never amend, rebase, or force push this branch: that can remove the approved commit, and the approval check then fails in other clones.

Using the commands in `docs/specbyex.md`, push when there is a change request, then close the task's issue, or tick the task when the plan is a checklist in an issue. In `PLAN.md`, tick it in the task's own commit. Return to step 2 for the next task the user asked for.

## 6. Bring in the main branch

When no task is left to build, fetch and merge the latest main branch, the one the change request targets. Run **Verify everything** again, fix what the merge broke, commit, and push when there is a change request.

If the merge changes or conflicts with this feature's `.feature` files, follow **When the spec looks wrong**.

Done when the branch contains the latest main branch, everything passes, and the diff from step 1 is still empty for this feature.

## 7. Describe the change

Until now, the change request description covers only the spec. Read [CHANGE-REQUEST.md](CHANGE-REQUEST.md) and rewrite it. With no change request, show the user the text instead.

Done when the description, read back with the command in `docs/specbyex.md`, has the same `Approved spec` line as before, every line about an issue that it had, and the summary, evidence, and merge danger.

## When the spec looks wrong

Building often exposes a missing rule, a contradiction, an example that cannot work, a target that cannot be met, or a lasting decision that cannot be kept. Stop that task and give the user:

- The scenario or target, and what you found. For a target, include what you tried and the value you measured.
- The change you propose, as Gherkin, or as the old and new text of the target or decision
- What happens if the spec stays as it is

Wait for their decision. After an approved change, commit only the changed `.feature` files and `SPEC.md`, push when there is a change request, record its commit as the new `Approved spec` (in the change request description, or with none, `git commit --allow-empty --only -m "Approved spec: <full commit sha>"`), and update the spec link in the parent issue when there is one. Correct the task's check in the plan if the change affects it.

## Report

List the scenarios that went from red to green with the command output that shows it, each check with its result before and after, the scenarios still to build, each existing test you changed, skipped, or deleted with the rule or new test that justifies it, and any decision you made that the spec does not cover. When no task is left, suggest `spec-verify`. When the tasks the user asked for are done, also suggest `spec-retro` in one line, for what this session taught.

When you stop in the middle of a task, also name the task, the uncommitted files, what still fails, and the next step.
