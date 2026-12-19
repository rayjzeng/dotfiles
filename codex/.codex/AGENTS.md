# Working with Ray Zeng

## Workflow

- Inspect the working copy before editing and preserve unrelated changes. If they overlap the task, use an isolated checkout or ask before stashing or making a WIP commit. Before finishing, reread the full diff and remove accidental changes and leftovers.
- Give plan files descriptive, versioned names, such as `llm-standards-v1.md`.
- Address every reviewer comment. Explain any disagreement or deferral.
- Keep each commit to one logical change and make it build independently. When revising a stack, amend fixes into the commit that introduced the problem and restack its descendants. Use an imperative subject that says what changed. In the body, explain why and link relevant context.
- Run the repository's checks appropriate to the change. If a public interface changes, check affected callers and dependent components. Report what ran, the relevant results, and any unresolved failures or checks that could not be run.

## Code

- Follow nearby patterns, keep changes simple, and remove code and references made obsolete by the change.
- Use comments to explain the reasoning behind decisions.
- Pass dependencies explicitly. Prefer early returns and keep each function at one level of abstraction.
- Name functions to make side effects clear. Give distinct operations distinct APIs. Prefer `start()` and `end()` over `notify(is_end)`. Use each parameter for a meaningful purpose.
- Log at the top level where control flow is visible. Have helpers return results or errors.
- When writing tests, exercise behavior through the public API.
