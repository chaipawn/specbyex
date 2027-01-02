# Fix what `spec-verify` found

Follow this after step 1 of [SKILL.md](SKILL.md), in place of steps 2 to 4.

## 1. Confirm each problem

Read the latest `spec-verify` report in the change request's comments, or ask the user for it. If it was made at an older commit than the current one, some problems may already be fixed.

Account for uncommitted files as step 2 of `SKILL.md` says. Then reproduce each problem before changing anything. Leave the code alone for one you cannot reproduce, and tell the user.

Done when every problem in the report is reproduced, or listed as not reproduced.

## 2. Fix them one at a time

- **Missed rule, and a step checks nothing**: fix the step.
- **Missed rule, and no example covers it**: propose one through **When the spec looks wrong**, because the `.feature` file is locked.
- **Missed part of a rule whose other parts are caught**: add a unit test for it, or propose an example in the same way.
- **Wrong behavior that no scenario caught**: first add a check that fails, as a unit test or a proposed example. Then fix the code.
- **Dishonest step or unit test, or hard-coded answer**: make the step, the test, or the code honest.
- **Rule not built**: build it through steps 2 to 4 of `SKILL.md`.
- **Branch behind the main branch**: step 6 of `SKILL.md` covers it.
- **Wrong or missing claim in the description**: step 7 of `SKILL.md` covers it.
- **Anything else**: fix the cause, then run the check that showed it.

After fixing a step or test, or adding one or an example, break what it checks, see it fail on an assertion or with the error the rule is about, and undo the break. Step 4 of `SKILL.md` says how to write a unit test.

Done when no reproduced problem can be reproduced any more.

## 3. Finish

Follow steps 5 to 7 of `SKILL.md`. In the commit message, name each problem with the line that showed it. Report each problem with its fix and the output that shows it. Then suggest `spec-verify` in a new session, because the old report is about an older commit. If only the description changed, say instead that the report still stands. Also suggest `spec-retro` in one line, for what this session taught.
