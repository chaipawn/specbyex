---
name: spec-setup
description: Prepare a repository for executable specs by choosing its Gherkin runner and git provider and recording both in docs/specbyex.md. Use once per repository before the other spec skills, or when its runner or git provider changes.
---

# Set up executable specs

Record this project's choices in `docs/specbyex.md`. The other spec skills read their commands from that file, which keeps them independent of any language or git provider.

## 1. Explore

Find out, without asking the user:

- Languages, package manager, test runner, and the existing commands for tests, linters, and type checks
- Any Gherkin runner or `.feature` files already in use
- `git remote -v`, and whether that provider's CLI is installed and can read this repository
- A template for change request descriptions, such as `pull_request_template.md` or a file in `merge_request_templates/`
- Whether `docs/specbyex.md`, `AGENTS.md`, or `CLAUDE.md` exists

## 2. Agree on the choices

Present what you found. Ask about one undecided choice at a time. Name the option you recommend in the question, so that "yes" accepts it: "Should we use A, rather than B or C?" Say what each option changes for the user, and explain a technical term the first time you use it. A choice the repository already settles needs no question.

**Gherkin runner.** Keep the one in use. Otherwise recommend one that fits the existing tests and supports the `Rule` keyword:

| Project | Runner | Spec check |
|---|---|---|
| JavaScript, TypeScript | `@cucumber/cucumber` | `cucumber-js --dry-run` |
| Python with pytest | `pytest-bdd` | parse with `gherkin-official`, which it installs |
| Other | Look up the maintained runner for the language | Its dry-run mode, or a Gherkin parser |

**Git provider.** Take it from the remote. With no remote, record `none`: the skills then work with local branches and files.

Done when the user has confirmed the runner, the provider, and the files you will add or change.

## 3. Install and configure

- Add the runner as a development dependency with the project's package manager.
- Configure it to read `specs/**/*.feature`, and choose where step definitions live, following the project's test layout.
- Keep the setup small and use only the runner's documented features. If it cannot run a single file or scenario that way, record the closest documented command instead.
- Make every `.feature` file run without being registered by hand, so an approved spec cannot be skipped. With `pytest-bdd`, use one test module that calls `scenarios(".")`, and keep shared step definitions in `conftest.py` or modules it loads.

## 4. Prove the commands

The spec check validates `.feature` files **before step definitions exist**, and prints how many scenarios it found. The count matters: Gherkin reads a misspelled keyword such as `Scenaro:` as description text, so a broken file can pass with scenarios missing.

Try the commands on temporary files and delete them afterwards:

- [ ] A valid file with 2 scenarios and no step definitions: the spec check reports 2 scenarios
- [ ] The same file with one `Scenario:` misspelled: the spec check reports a different count, or fails
- [ ] The valid file again, still with no step definitions: **Run scenarios** and **Verify everything** both fail because of the missing steps

Write a small script only when the runner has no command that does this.

## 5. Write `docs/specbyex.md`

```markdown
# Executable specs

Settings for the specbyex skills.

## Commands

- **Check specs**: `<command>`: <how to read its result>
- **Run scenarios**: `<command for all>`, `<command for one file or scenario>`
- **Verify everything**: `<command that runs scenarios, all other tests, linters, and type checks, and fails when any of them fails>`

## Layout

- Specs: `specs/<feature>/`
- Step definitions: `<path>`

## Workflow

- One branch and one change request per change. Branch name: `feat/<name>`.
- The change request opens as a draft holding only the spec. Its description records `Approved spec: <sha>`.
- Change request template: `<path, or none>`
- After approval, the plan goes in a parent issue, with one task issue per task.
- A change too big for one review is split into smaller specs.

## Git provider

<provider operations>
```

In **Verify everything**, include only the linters and type checks the project already has.

Suggest the **Workflow** defaults and adjust them to the project's conventions, except where a convention needs something that does not exist yet: the branch is created before any issue. With no git provider, say that the spec is reviewed on the branch, an empty commit records `Approved spec: <sha>`, and the plan goes in `specs/<feature>/PLAN.md`.

For **Git provider**:

- **GitHub**: copy the operations from [github.md](github.md).
- **Another provider**: write the same operations using its CLI, checking each command against the CLI's `--help`.
- **None**: write `None. Work on local branches and report file paths.`

Then add this to `AGENTS.md`, or to `CLAUDE.md` when that is the only one present. Create `AGENTS.md` when neither exists:

```markdown
## Executable specs

Behavior is specified in `specs/**/*.feature`. Approved `.feature` files are locked: changing one needs the user's approval. Commands and workflow are in `docs/specbyex.md`, which takes priority over other instructions about specs, plans, branches, and change requests.
```

## 6. Report

Run every command under **Commands** once. Tell the user the result of each, the files you added or changed, and anything you could not check. Leave the changes uncommitted for the user to review.

Suggest `spec-retro` in one line, for what this session taught.
