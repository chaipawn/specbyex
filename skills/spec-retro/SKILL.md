---
name: spec-retro
description: Look back at the current session for what slowed or misled the agent, and save the improvements the user approves in one new issue. Use only when the user asks for a retrospective, usually after another spec skill finishes.
---

# Look back at the session

Find what would make the next session in this project go better. This skill ends when the approved findings are saved: making the fixes is separate work, so a verified branch stays as it was.

## 1. Collect what happened

Go through this session from the start. List each time that:

- A mistake was made, by the agent or in a file it relied on
- The user corrected the agent, or reversed an earlier answer
- Work was redone, or a command failed for a reason that could return
- A fact was found late, or only by chance

If part of the session is no longer available to you, say which part you could not review. If no work happened in this session, say so and stop.

Done when every item points to something that happened: a command and its output, a file and line, a commit, or the user's words.

## 2. Turn them into findings

For each item, ask what would have prevented it. Keep it only if it could happen again. Merge items with the same cause.

Give each finding the first place that fits:

1. **A weakness in a `spec-*` skill**: About the skills.
2. **A mistake a tool can catch**: the project's tests, linter, or CI. First look for a check that exists but is not connected.
3. **How specs run in this project**: `docs/specbyex.md`.
4. **A project document that is wrong**: that document.
5. **How agents should work in this project**: `AGENTS.md`, or `CLAUDE.md` when that is the only one present.

Read that place first, and drop a finding it already covers. If it was covered and still went wrong, the finding is why it did not work.

"Nothing worth changing" is a valid result: leave out general advice and weak suggestions.

Done when every finding has evidence, one place, and one specific change.

## 3. Ask for approval, then stop

Show the user the findings, numbered, most serious first:

```markdown
1. **<the change, in one line>**
   - Evidence: <what happened>
   - Where: <file, or the check to add>
```

Then list weaknesses in the skills under **About the skills**, with their evidence. They are for the user only and never go in the issue.

Leave secrets and personal data out of the evidence, because others may be able to read the issue.

With no findings for the project, say so and stop. When `docs/specbyex.md` is missing or has no git provider, say that the findings stay in this chat, and stop.

Otherwise ask which findings to save in a new issue, and end your turn. Create nothing until the user approves in their own message.

## 4. Save them in one issue

Create one new issue with the command in `docs/specbyex.md`, holding only the approved findings. If the user approves none, create no issue.

If the command needs a file, write it outside the repository.

Title: `Retro: <what the session worked on>`

```markdown
From a session on <link to the change request or issue, or a few words>.

- [ ] **<the change, in one line>**
  - Evidence: <what happened>
  - Where: <file, or the check to add>
```

Give the user the link, and make no other changes.
