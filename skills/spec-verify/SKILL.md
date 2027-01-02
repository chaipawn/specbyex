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

Find `Approved spec: <sha>` in the change request description, or in what the user told you. With no change request, look for the latest one among the first lines of the branch's commit messages, where `<main>` is the up-to-date main branch, such as `origin/main`:

```
git log --format=%s <main>..HEAD | grep -m 1 '^Approved spec: '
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
- `git diff <sha> -- <SPEC.md files>` shows no goal, scope, or target weakened. **We will know it worked when** is part of the goal. List any other change in the report.
- **Check specs** reports the scenario count the files contain.

Also check the branch itself:

- It contains the latest main branch: `git merge-base --is-ancestor <main> HEAD` succeeds.
- Everything is committed: `git status --porcelain` is empty. Otherwise list the files, because step 2 runs on the working folder and they can make a broken branch pass.

Record each problem and continue with the other checks, so the user gets the full picture.

## 2. Everything runs

Run **Verify everything**. It must pass, and every scenario in the approved spec must run and pass. Count undefined, pending, skipped, and filtered-out scenarios as missing.

Look for ways to be green without running: tags or filters in the runner's configuration, and changes to configuration or CI on this branch.

List the existing tests this branch changes, skips, or deletes, from `git diff <main>...HEAD`. Each one needs a reason: the approved spec changes what it expects, its behavior is gone, or a scenario or a new test at the public interface checks the same thing. Report one without a reason under **Problems**.

## 3. The steps are honest

Read every step definition the feature uses, down to the production code it calls, and every unit test this branch adds or changes. Report a step or test that:

- Asserts nothing, or compares a value with itself
- Calculates the expected result, or holds a business rule
- Replaces the code under test with a fake, or bypasses the public interface when one exists
- Swallows an error

For a unit test, the public interface is that of the module it tests.

Read the production code for answers written only to satisfy the examples, such as a branch on an example's exact value.

Done when every step in the feature's `.feature` files is matched to its definition, and each definition and unit test is judged against this list.

## 4. The scenarios can fail

Work in a temporary `git worktree` outside the repository, and remove it at the end. Install its dependencies there with the package manager: linking to the repository's own can alter them.

Before breaking anything, run the feature's scenarios there. A scenario that already fails cannot show that a break was caught. When one that passed in step 2 fails here, find what the worktree lacks, often a git-ignored file such as `.env`. Supply test values, never production ones, and list them under **Not checked**. If it still fails, report it under **Problems**, and do not count it as catching a break.

List the parts of each `Rule`: every condition, limit, and field it names. For each part, make one small change to production code that breaks it, such as moving a boundary or skipping a check. Check that `git diff` shows it, run the rule's scenarios, then undo it and check that `git diff` is empty.

- **Caught**: at least one of the rule's scenarios passed before the break and fails because of it, on an assertion or with the error the rule is about. Quote such an error in the report.
- **Tests only**: every scenario passes, but another test fails because of the break.
- **Missed**: no scenario or test fails because of it. This part is unproven.
- **Not built**: the code for this part does not exist yet, so there is nothing to break.

Read each failure: it must fit this break, not one left over from an earlier break in a cached build.

When every scenario still passes, find out why before marking the part:

1. **Did the break run?** Make the changed line raise an error and run the scenarios again. If they still pass, find out whether they run old code, such as a cached build, run different code, or never reach that line. Fix the cause or move the break, then try again. When no scenario can reach the code, go to 3.
2. **Does another check still protect the rule?** If the system still does what the rule says, break that check too, run the scenarios again, and name both in the report.
3. **Does another test check it?** With the break in place, run the project's other tests.

After the last break, run the feature's scenarios once more. If one fails, a break was left behind: find it, and repeat the breaks it could have affected.

Then try each rule with at least one value the examples do not use, and compare the result with what the rule says. Report a value that breaks the rule under **Problems**. Only when the rule can fairly be read in two ways, and the value breaks just one of them, give both readings as a question under **Decisions outside the spec** instead: it does not change the verdict. A rule that covers every other case, such as "anything else is refused", leaves no second reading.

Done when every part has a result, and every rule has a new value tried or a reason why none applies.

## 5. Read the whole change

Read all of `git diff <main>...HEAD`, including code that no step calls. List:

- **Decisions outside the spec**: behavior that no rule or scenario describes, and each lasting decision in `SPEC.md` that the code goes against, or that this branch replaced or dropped. Say whether the plan names that change.
- **One-way changes**: effects where reverting the code would not bring back what was there before: deleted or migrated data, sent messages, a changed public API. Records that the feature saves in normal use, and additions such as an index, do not count.
- **Code quality**, in two parts:
  - Breaches of the project's written standards, such as `AGENTS.md` or `CONTRIBUTING.md`, each with its file and line and the rule it breaks. Skip what a linter or type check enforces.
  - Design suggestions: duplicated logic, an abstraction whose removal would leave its callers no more complex, or anything public that only tests use.

"None found" is a valid result: leave out weak suggestions.

When there is a change request, read its comments first. List a suggestion the user has turned down in one line, as turned down, without arguing for it again. If their reason is lasting, offer to add it to the written standards.

Also compare its description with the code. Report under **Problems** a wrong or missing claim about undoing the change, and a rule with no evidence. Say that these do not affect the verdict, which is about the spec.

Done when you have read every file that `git diff --stat <main>...HEAD` lists.

## 6. Report

```markdown
## Spec verification: <Ready for review | Not ready>

Approved spec `<sha>`, verified at `<head sha>`

| Rule, and its part | Scenarios passing | Break tried | Result | New values tried |
|---|---|---|---|---|

**Step definitions read**: <number>
**Problems**: <what, where as file:line, and why it matters, most serious first>
**Decisions outside the spec**: <behavior in the code that no rule or scenario describes>
**One-way changes**: <what reverting the code would not undo>
**Code quality**: <breaches of written standards, then design suggestions>
**Not checked**: <what, and why>
```

**Ready for review** needs all of these. Anything else is **Not ready**:

- An approval is recorded, and git can find its commit.
- The `.feature` files are unchanged since approval, and no goal, scope, or target in `SPEC.md` is weakened.
- Everything is committed, and pushed when there is a change request.
- The branch contains the latest main branch.
- **Verify everything** passes, and every scenario ran and passed.
- Every existing test that was changed, skipped, or deleted has a reason.
- Every rule has a part that is caught, and no part is missed or not built.
- No value tried breaks a rule.
- No step or unit test has a fault from step 3, and no answer is hard-coded.
- No `SPEC.md` target is known to be unmet.

Check the targets in `SPEC.md` where you can, and list those you could not test under **Not checked**. Also list there what stands between the caller and the interface the steps drive, such as a page or an HTTP route, when no step or test runs it. When `SPEC.md` has the line **We will know it worked when**, list it there too if it can be seen only after release: it does not change the verdict. Behavior outside the spec, code quality, one-way changes, faults in the description, and parts marked **Tests only** are for the user to judge and do not change the verdict.

Post the report as a comment on the change request using the commands in `docs/specbyex.md`, or show it to the user when there is none. Then suggest `spec-retro` to the user in one line, outside the report, for what this session taught.

When the verdict is **Ready for review** and the change request is still a draft:

- **Step 5 found no fault in its description**: offer to mark it ready for review, and end your turn. Do it only after the user agrees in their own message, and only if its latest commit is still the one you verified. In a subagent, return the offer to the session that started you.
- **Otherwise**: suggest `spec-build` to correct the description first.
