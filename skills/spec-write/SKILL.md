---
name: spec-write
description: Turn a goal into an executable specification, written as Gherkin .feature files the user approves before any code exists. Use when starting a feature, changing existing behavior, or capturing a behavior bug as a scenario.
---

# Write an executable spec

Produce a spec that is the single source for requirements, acceptance tests, and documentation. The user approves its examples; later work is built from and verified against those same examples.

This skill ends at the user's approval. Its output is spec files only: production code and step definitions come later.

## 1. Read what exists

- `docs/specbyex.md`: project settings. If it is missing, continue, and in step 6 hand over local files instead of a change request.
- The issue or draft the request comes from, when the user names one, with its comments and the issues it links to. If you cannot read it, ask the user to paste it and wait, even when they told you to decide: it may hold decisions already made.
- `specs/`: existing features, their wording, and rules this change may alter or contradict.
- The project's glossary, and the code and tests around the behavior.

Done when you can name every existing scenario this change affects, or state that there are none.

## 2. Agree on the goal

Establish who benefits, what outcome they want, and how they will know it worked. When the request is a solution ("add an export button"), ask what it is for, and offer a simpler way to reach the goal if you see one.

If the request holds several goals that could ship separately, propose the split and specify the first one only.

Done when the user has stated or confirmed a one- or two-sentence goal, and something they can observe that will show it worked. Ask about both in one question. If they say nothing will show it, go on without it.

## 3. Discover rules through examples

**Start wide.** Before probing any rule, list the rules and open questions of the whole goal. If some of them could ship separately, go back to step 2 and propose the split.

Then interview the user **one question at a time**. Ask first the question that others depend on: whether patients can pay later, before what happens when a payment is late. Then ask the one whose answer changes the spec most, because the interview may stop early. After each answer, add, drop, or reword the open questions, and recheck the agreed rules it affects.

**Ask only about real choices.** Before each question, check yourself whether the code, the docs, the existing specs, or the issue settles it:

- **Settled, and it fits the goal**: follow it without asking, and list it as an assumption in step 6.
- **They disagree with the user, or with each other**: show both and ask which is right. Never follow the code silently. A clear request to change what the app does today is not a disagreement.
- **Not settled**: ask.

A fact about an outside system, such as another service's limit, is settled only by its official docs, its source code, or a real response, in the version the project uses. Memory or a blog post is only a lead. When a rule depends on the fact, give the source in the question or the assumption. If you cannot check it, list it in step 6 as not checked.

Put a concrete example in each question, and word it so that "yes" accepts your recommendation. Give the reason, say what each answer changes for the user, and explain a technical term the first time you use it:

> The clinic reschedules an appointment, and the patient cancels it 2 hours before it starts. Should the cancellation be free?
> I recommend yes: the clinic caused the change, and charging for it would cost trust. If not, the patient pays the $20 late fee.

For each rule, probe:

- **Boundaries**: just below, at, and just above each limit
- **Calculation**: for a value worked out from several inputs, list every input, such as each kind of ticket, the number of each, and a discount. One example uses them all together, with two or more of whatever can repeat: 2 adult tickets and 1 child ticket, with $5 off.
- **Absence**: empty, missing, zero, first time
- **Conflict**: two rules that apply at once
- **Actors**: who is allowed, and what everyone else sees
- **Failure**: what the user observes when it goes wrong, and what is undone when a later step fails
- **Time**: expiry, ordering, repetition, two at the same moment
- **Start**: what a person must set up first, and what survives a restart or a reconnect

Skip a probe that cannot apply, and turn one into a question only when it finds a real choice.

Ask once which targets the solution must meet, such as speed, amount of data, privacy, or compatibility. Suggest only those that fit this goal, with a number where one applies. "None" is a valid answer: to recommend it, ask "Is it right that there are no targets?" Never make up a number: use one the user confirmed, or one the code or the issue already has, listed as an assumption.

When no question is left, compare the rules with the issue and with the checks the code already makes, and settle what is missing. Then end with one open question: is there anything about this behavior that you did not ask about?

When the user says to decide for them, decide, skip the questions that leaves, and list each choice as an assumption in step 6. Do not decide a target's number: without one from the user, the code, or the issue, leave that target out.

Done when every rule has an example on each side of its boundary, every open question is answered, listed as an assumption, or placed out of scope by the user, and the user has answered the last question or told you to decide.

## 4. Write the files

Read [GHERKIN.md](GHERKIN.md) first.

Work on a branch. Write:

- `specs/<feature>/<capability>.feature`: the rules and their examples.
- `specs/<feature>/SPEC.md`: goal, out of scope, lasting decisions, and measurable non-functional targets. Under the goal, add one line, **We will know it worked when**, with what the user agreed to in step 2. It links to the `.feature` files and leaves the rules to them. A decision is lasting only when it is hard to reverse, because data, other code, or people will depend on it, would surprise someone who does not know its reason, and had a real alternative. How a function works inside is not. Give its reason. Behavior that someone outside the system could observe is a rule, not a decision. Keep decisions already there, unless the user agreed to replace one.

When behavior changes, edit the existing scenarios in place so the diff shows old against new.

Done when every rule and example agreed in step 3 appears exactly once.

## 5. Check the spec

- Run **Check specs** from `docs/specbyex.md`, or any Gherkin parser when that file is missing. The scenario count must match what you wrote: a misspelled keyword passes as description text and drops its scenario. If you could not run a check, say so in step 6.
- Reread each scenario against the checklist in [GHERKIN.md](GHERKIN.md) and fix what fails.
- List the parts of each `Rule`: every condition, limit, and input it names. Each part needs an example that would fail without it, and one example can cover several parts. Add what is missing, and ask as in step 3 when that needs a decision.
- For each calculated value, work out its example again without each input in turn. When a result stays the same, change the example or add one.
- Check that each scenario is under the rule it would fail for, and move it when it is not.

Done when the count matches, every part of every rule has an example, and every scenario is under its own rule.

## 6. Ask for approval, then stop

Commit the spec files alone. Open a draft change request (pull or merge request) using the commands in `docs/specbyex.md`. When that file names a template for its description, or says nothing about one and the repository has one, keep the template's headings. Fill in what the spec settles, and write "Not built yet" under the rest.

When the work started from an issue, add one line about it to the description:

- **The spec covers everything the issue asks for, except what the user ruled out**: the line that closes it on merge.
- **Anything is left for later**, such as a goal you split off in step 2: `Started from <issue>`. Keep words such as "close" and "fix" away from the issue's number, because a provider may act on them even in "does not close".

Give the user:

- The link, or the file paths when there is no change request
- The goal, how the user will know it worked, and the list of rules, one line each
- **Targets**: each with its number, or "none"
- **(assumed)** after everything above that the user did not explicitly confirm
- **Assumptions**: every other choice made without asking, such as values, wording, and scope. Name the source of each one you took from the code or an issue.
- Existing scenarios changed or removed, and decisions replaced
- The issue the work started from, whether merging closes it, and why

Ask for approval and end your turn. Revise, commit, push when there is a change request, and ask again until the user approves in their own message.

After approval, record the approved commit in the change request description:

```
Approved spec: <full commit sha>
```

With no change request, record that line in an empty commit on the spec branch, so a later session can find it:

```
git commit --allow-empty --only -m "Approved spec: <full commit sha>"
```

From here the `.feature` files are locked, and so are the goal, scope, and targets in `SPEC.md`: changing one needs a new approval.

Once the approval is recorded, suggest `spec-retro` in one line, for what this session taught.
