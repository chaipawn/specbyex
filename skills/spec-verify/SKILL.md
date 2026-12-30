---
name: spec-verify
description: Independently check that a branch delivers its approved executable spec, and report the evidence for the user's review. Use after spec-build, before merging, or when the user doubts that passing scenarios prove anything.
---

# Verify against the approved spec

Passing scenarios are evidence only if the spec is the approved one and the scenarios can fail. Try to prove that this branch does **not** deliver its spec. The user decides whether to merge.

Judge from the files and from commands you run yourself. Treat commit messages and earlier reports as claims. If this session wrote the code, run this skill in a fresh subagent, or ask the user to start a new session.

Report problems and leave the branch as you found it: fixing belongs to `spec-build`.

## 1. The spec is the approved one

Read `docs/specbyex.md` for commands. Run git commands from the repository root (`git rev-parse --show-toplevel`): in a subfolder, a path can match nothing and make a changed spec look unchanged.

Find `Approved spec: <sha>` in the change request description, or in what the user told you. With no change request, look for the latest one in the branch's commits, where `<main>` is the up-to-date main branch, such as `origin/main`:

```
git log -1 --grep='^Approved spec: ' --format=%B <main>..HEAD
```

When there is a change request, its latest commit must be the one you are verifying. When git cannot find `<sha>`, run `git fetch origin <sha>`: a plain fetch skips a commit that is on no branch. If it is still missing, treat it as no approval. Never record another commit in its place unless the user approves the spec again.

Fetch, then list the spec files this branch is responsible for:

```
git diff --name-only <main>...<sha> -- ':/specs/'
git diff --name-only <main>...HEAD -- ':/specs/'
```

The first lists what was approved, the second what the branch changes now. If neither contains a `.feature` file, there is nothing to compare: ask the user which features to verify, and use their files.

Using the files in either list, so that changes merged from the main branch do not count:

- `git diff <sha> -- <.feature files>` is empty.
- `git diff <sha> -- <SPEC.md files>` shows no goal, scope, or target weakened. List any other change in the report.
- **Check specs** reports the scenario count the files contain.

Also check the branch itself:

- It contains the latest main branch: `git merge-base --is-ancestor <main> HEAD` succeeds.
- Everything is committed: `git status --porcelain` is empty. Otherwise list the files, because step 2 runs on the working folder and they can make a broken branch pass.

Record each problem and continue with the other checks, so the user gets the full picture.

## 2. Everything runs

Run **Verify everything**. It must pass, and every scenario in the approved spec must run and pass. Count undefined, pending, skipped, and filtered-out scenarios as missing.

Look for ways to be green without running: tags or filters in the runner's configuration, and changes to existing tests, configuration, or CI on this branch.

## 3. The steps are honest

Read every step definition the feature uses, down to the production code it calls. Report a step that:

- Asserts nothing, or compares the scenario's value with itself
- Calculates the expected result, or holds a business rule
- Replaces the code under test with a fake, or bypasses the public interface when one exists
- Swallows an error

Read the production code for answers written only to satisfy the examples, such as a branch on an example's exact value.

## 4. The scenarios can fail

Work in a temporary `git worktree` outside the repository, and remove it at the end. Install its dependencies there with the package manager: linking to the repository's own can alter them.

Before breaking anything, run the feature's scenarios there. A scenario that already fails cannot show that a break was caught. When one that passed in step 2 fails here, find what the worktree lacks, often a git-ignored file such as `.env`. Supply test values, never production ones, and list them under **Not checked**. If it still fails, report it under **Problems**, and do not count it as catching a break.

For each `Rule`, make one small change to production code that breaks that rule, such as moving a boundary or skipping a check. Check that `git diff` shows it. Run the rule's scenarios, then undo the change and check that they pass again.

- **Caught**: at least one of its scenarios passed before the break and fails on an assertion because of it.
- **Missed**: none of them does, although the break ran or no scenario reaches the rule's code. The rule is unproven.
- **Not built**: the code for this rule does not exist yet, so there is nothing to break.

Before marking a rule missed, make the changed line raise an error and run its scenarios again. If they still pass, the break never ran. Find out whether they run old code, such as a cached build, run different code, or never reach that line. Fix the cause or move the break, then try again.

Then try each rule with values the examples do not use, and compare the result with what the rule says.

Done when every rule is marked caught, missed, or not built.

## 5. Report

```markdown
## Spec verification: <Ready for review | Not ready>

Approved spec `<sha>`, verified at `<head sha>`

| Rule | Scenarios passing | Break tried | Result |
|---|---|---|---|

**Problems**: <what, where as file:line, and why it matters, most serious first>
**Decisions outside the spec**: <behavior in the code that no scenario describes>
**Not checked**: <what, and why>
```

**Ready for review** needs all of these. Anything else is **Not ready**:

- An approval is recorded, and git can find its commit.
- The `.feature` files are unchanged since approval, and no goal, scope, or target in `SPEC.md` is weakened.
- Everything is committed, and pushed when there is a change request.
- The branch contains the latest main branch.
- **Verify everything** passes, and every scenario ran and passed.
- Every rule is caught.
- No step is dishonest, and no answer is hard-coded.
- No `SPEC.md` target is known to be unmet.

Check the targets in `SPEC.md` where you can, and list those you could not test under **Not checked**. Behavior outside the spec is for the user to judge and does not change the verdict.

Post the report as a comment on the change request using the commands in `docs/specbyex.md`, or show it to the user when there is none.
