# Describe the change request

The reader decides whether to merge, and has approved the spec but not seen the code. Write no introduction, and keep the prose brief.

## 1. Gather

- **The current description.** The update replaces all of it, so copy its `Approved spec` line and every line that closes or names an issue unchanged. Keep anything else that is still true and that the new text does not cover, such as goals left for later. With no change request, take the `Approved spec` line from the branch's commits.
- **The commit messages**, from `git log <main>..HEAD`: what failed before, and the decisions of every session.
- **The last run of Verify everything**: what passes now.
- **The whole diff**, from `git diff <main>...HEAD`, and the risks in the plan when there is one. A deleted `PLAN.md` is still in the branch's history.
- **The repository's own template**, named in `docs/specbyex.md`. When that file says nothing about one, look for it in the repository.

## 2. Write

With a repository template, keep its headings and fill them in. Put the sections below under the headings that match, and add only those with no match. Otherwise use:

```markdown
Approved spec: <full commit sha>
<each line that closes an issue or says which one the work started from; omit when there is none>

## Summary

<one or two sentences: the goal, and a link to the feature folder>

<the smallest view that shows the change: a diff sketch, call tree, file tree, or diagram>

## Evidence

- **<rule title, or target>**
  **Before:** `<the line that failed>`
  **After:** `<the passing result>`

## Merge danger

**Door:** <one-way or two-way>: <how to undo it, or what cannot be undone>

**Blast radius:** <who or what is affected if this is wrong>
```

- **Summary**: usually one view, with only the parts the reader needs. Name rules by title and leave their content in the `.feature` files.
- **Evidence**: one entry for every rule and every check. Copy **Before** from the commit messages, never from memory, and write "not recorded" when they lack it. "All tests pass" is not evidence. When the change is visible and the project can produce them, add screenshots from before and after.
- **Merge danger**: a door is one-way when reverting the code would not bring back what was there before: deleted or migrated data, sent messages, a changed public API. One such effect makes the whole change one-way. Records that the feature saves in normal use, and additions such as an index, do not.

Leave out secrets and personal data. Write the text to a file outside the repository, then update the description.
