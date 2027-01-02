GitHub, using the `gh` CLI. A change request is a pull request.

- **Open a draft change request**: `git push -u origin <branch>`, then `gh pr create --draft --title "<title>" --body-file <file>`
- **Push new commits**: `git push`
- **Read a change request**: `gh pr view <number> --json title,body,comments,headRefOid,baseRefName,isDraft`
- **Update its description**: `gh pr edit <number> --body-file <file>`, with `--attach <image>` for each image the text refers to
- **Comment on it**: `gh pr comment <number> --body-file <file>`
- **Mark it ready for review**: `gh pr ready <number>`
- **Create an issue**: `gh issue create --title "<title>" --body-file <file>`
- **Create a task under a parent issue**: add `--parent <number>`, and `--blocked-by <numbers>` when it depends on other tasks
- **Read an issue**: `gh issue view <number> --json title,body,comments,state,parent,blockedBy,subIssues`
- **Update an issue's description**: `gh issue edit <number> --body-file <file>`
- **Close a task**: `gh issue close <number>`
- **Close an issue on merge**: put `Closes #<number>` in the change request description, on its own line for each issue
