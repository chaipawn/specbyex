---
name: spec-write
description: Turn a goal into an executable specification, written as Gherkin .feature files the user approves before any code exists. Use when starting a feature, changing existing behavior, or capturing a behavior bug as a scenario.
---

# Write an executable spec

Produce a spec that is the single source for requirements, acceptance tests, and documentation. The user approves its examples; later work is built from and verified against those same examples.

This skill ends at the user's approval. Its output is spec files only: production code and step definitions come later.

## 1. Read what exists

- `docs/specbyex.md`: project settings. If it is missing, continue, and in step 6 hand over local files instead of a change request.
- `specs/`: existing features, their wording, and rules this change may alter or contradict.
- The project's glossary, and the code and tests around the behavior.

Done when you can name every existing scenario this change affects, or state that there are none.

## 2. Agree on the goal

Establish who benefits, what outcome they want, and how they will know it worked. When the request is a solution ("add an export button"), ask what it is for, and offer a simpler way to reach the goal if you see one.

If the request holds several goals that could ship separately, propose the split and specify the first one only.

Done when the user has confirmed a one- or two-sentence goal.

## 3. Discover rules through examples

Interview the user **one question at a time**. Put a concrete example in each question, and word it so that "yes" accepts your recommendation. Give the reason, say what each answer changes for the user, and explain a technical term the first time you use it:

> The clinic reschedules an appointment, and the patient cancels it 2 hours before it starts. Should the cancellation be free?
> I recommend yes: the clinic caused the change, and charging for it would cost trust. If not, the patient pays the $20 late fee.

Look up facts in the code or docs yourself. Bring the user decisions only.

For each rule, probe:

- **Boundaries**: just below, at, and just above each limit
- **Absence**: empty, missing, zero, first time
- **Conflict**: two rules that apply at once
- **Actors**: who is allowed, and what everyone else sees
- **Failure**: what the user observes when it goes wrong
- **Time**: expiry, ordering, repetition

Skip a probe that cannot apply. When the user says to decide for them, decide, and list the choice as an assumption in step 6.

Done when every rule has an example on each side of its boundary, and every open question is answered or placed out of scope by the user.

## 4. Write the files

Read [GHERKIN.md](GHERKIN.md) first.

Work on a branch. Write:

- `specs/<feature>/<capability>.feature`: the rules and their examples.
- `specs/<feature>/SPEC.md`: goal, out of scope, lasting decisions, and measurable non-functional targets. It links to the `.feature` files and leaves the rules to them.

When behavior changes, edit the existing scenarios in place so the diff shows old against new.

Done when every rule and example agreed in step 3 appears exactly once.

## 5. Check the spec

- Run **Check specs** from `docs/specbyex.md`, or any Gherkin parser when that file is missing. The scenario count must match what you wrote: a misspelled keyword passes as description text and drops its scenario. If you could not run a check, say so in step 6.
- Reread each scenario against the checklist in [GHERKIN.md](GHERKIN.md) and fix what fails.

## 6. Ask for approval, then stop

Commit the spec files alone. Open a draft change request (pull or merge request) using the commands in `docs/specbyex.md`. When that file names a template for its description, or says nothing about one and the repository has one, keep the template's headings. Fill in what the spec settles, and write "Not built yet" under the rest.

Give the user:

- The link, or the file paths when there is no change request
- The goal and the list of rules, one line each, with **(assumed)** after every rule the user did not explicitly confirm
- **Assumptions**: every other choice you made for the user, such as values, wording, and scope
- Existing scenarios changed or removed

Ask for approval and end your turn. Revise, commit, push when there is a change request, and ask again until the user approves in their own message.

After approval, record the approved commit in the change request description:

```
Approved spec: <full commit sha>
```

With no change request, record that line in an empty commit on the spec branch, so a later session can find it:

```
git commit --allow-empty --only -m "Approved spec: <full commit sha>"
```

From here the `.feature` files are locked: changing one needs a new approval.

Once the approval is recorded, suggest `spec-retro` in one line, for what this session taught.
