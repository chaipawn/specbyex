# Check what the plan relies on outside the project

List the facts about outside libraries, services, and formats that a rule or the approach depends on, such as limits, error responses, defaults, and ordering. Check only those, each in the version the project uses or will use, and stop when they are answered.

## Look it up, or try it out

- **The project already uses it**: look the fact up in the source that owns it: its official docs, its source code, or a real response. A blog post, a search summary, or memory is only a lead. Try it out only when the source does not answer.
- **The project does not use it yet**: also try out the behavior that the scenarios depend on, including one case that must be refused. Docs rarely give the exact message, or what happens to input the library does not know.

## Try it out safely

- Work in a new temporary folder outside the repository, and install the library there, not in the project.
- Use made-up data. Before a call that costs money, needs the user's credentials, or changes anything in a real service, ask the user.
- Write down the version, what you ran in one line, and what it showed. Then delete the folder. Copy none of its code into the repository or the plan: `spec-build` writes the code from a failing scenario.

## When you can't check it

With no source, network, or access, never state the fact as true. Put it under **Risks**, with what goes wrong if it is false, and have the first task that needs it check it before building on it.

Done when every fact has its version, and a link or what the trial showed, or is under **Risks**.
