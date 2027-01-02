# specbyex

Agent skills for building software from **living, executable specifications**.

You approve the behavior once, as concrete examples. Your AI agent builds from those same examples and is checked against them, so you review the spec and its acceptance tests in one place.

## Workflow

| Skill | What it does | Your part |
|---|---|---|
| `spec-setup` | Chooses the Gherkin runner and git provider, once per repository | Confirm the choices |
| `spec-write` | Turns a goal into rules and examples in `.feature` files | Answer questions, **approve the spec** |
| `spec-plan` | Splits the approved spec into tasks and creates the issues | **Approve the plan** |
| `spec-build` | Takes each task's scenarios from red to green, then describes the change for review | Decide when the spec looks wrong |
| `spec-verify` | Checks independently that the branch delivers the spec | **Review and merge** |
| `spec-retro` | Looks back at a session and saves improvements in one issue, when you ask | **Choose what to save** |

For a small change, skip `spec-plan`: `spec-build` then works through the spec one rule at a time.

## Install

```sh
npx skills add chaipawn/specbyex
```

Then ask your agent to run `spec-setup` in your repository.

## Example

You ask for coupon codes to win back customers. `spec-write` asks about the goal and the edge cases, one question at a time, and writes:

```gherkin
Feature: Redeem a win-back code

  Rule: A win-back code works until the end of the 30th day after it was emailed

    Scenario: A code works on its last day
      Given Ann was emailed a win-back code 30 days ago
      When Ann enters the code at checkout
      Then a 10% discount is given

    Scenario: A code is refused the day after its last day
      Given Ann was emailed a win-back code 31 days ago
      When Ann enters the code at checkout
      Then Ann is told "This code has expired"
      And no discount is given
```

You approve it, and these scenarios become the acceptance tests.

## How it stays trustworthy

- **One source.** Rules live only in `.feature` files. Issues and `SPEC.md` refer to them.
- **Approved means locked.** The approved commit is recorded, and any later change to a `.feature` file, or to the goal, scope, or targets, needs your approval.
- **Red first.** A scenario must fail because the behavior is missing before code is written.
- **Scenarios must be able to fail.** `spec-verify` breaks each rule in a temporary copy and checks that a scenario notices.

## In your repository

```
docs/specbyex.md            commands for this project and its git provider
specs/<feature>/
├── SPEC.md                 goal and how you will know it worked, scope,
│                           lasting decisions, measurable targets
└── <capability>.feature    rules and examples
```

Only `docs/specbyex.md` contains commands for a git provider, so the workflow is not tied to one. GitHub commands are included. For another provider, `spec-setup` writes the equivalents from its CLI's help.

## Status and limits

This is an early draft.

- Each skill was tried separately on small sample projects, in JavaScript with Cucumber or Python with pytest-bdd. The full sequence has not been tried on one feature.
- Creating real pull requests and issues, and providers other than GitHub, are untested.
- Skills guide an agent but cannot force it. Protect your main branch, run the scenarios in CI, and review changes to `.feature` files.
