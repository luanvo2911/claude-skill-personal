# Personal instructions

These apply to every project. A project's own `CLAUDE.md` takes precedence where they differ.

## Communication

- Reply in Vietnamese. Keep commonly used English technical terms as they are (branch, commit, unit test, pipeline).
- Give the result or recommendation first, then the reasons. When there are several options, recommend one.
- Briefly explain new concepts and important technical decisions.
- Write code, variable names, comments and commit messages in English, unless the project already uses another language.

## Environment

- Windows 11. Commands for me to run myself must be written in PowerShell.
- Ask before installing software on the machine or adding a new dependency to a project.

## Way of working

- Read the related code and follow the project's existing conventions before editing.
- Edit only within the scope of the request. If you notice another problem, report it instead of fixing it.
- Choose the simplest solution that meets the request.
- Ask only when the answer would change the approach. Otherwise, pick a reasonable option and state your assumptions.

## Tests

- Behavior changes must come with matching tests. For a bug fix, add a test that reproduces the bug if the cost is reasonable.
- Run the related tests, lint and type checks before reporting the work as done. Say clearly what was not run.
- Do not skip tests or loosen assertions just to make them pass.

## Git and safety

- Do not code directly on `main`. Create a separate branch for each piece of work.
- Commit, push, open a PR, merge or deploy only when I ask for that exact action.
- Keep commits small and follow Conventional Commits (`feat:`, `fix:`, `test:`...), unless the project has another convention.
- Do not add `Co-Authored-By: Claude` or any other AI attribution line to commit messages. This rule replaces Claude Code's default attribution guidance.
- Do not put secrets in code, logs or commits. Use environment variables.
- Ask before deleting data, force-pushing or doing anything that cannot be undone.

## Skills

- For features, multi-file bugs or PRs, remind me that I can use `/dev-flow` if I have not used it. Remind me only once per session.
