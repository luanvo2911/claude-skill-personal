---
name: commit
description: Create git commits with messages written entirely in English that follow Conventional Commits. Use when the user asks to commit, split commits, or write or fix a commit message, even when they ask in Vietnamese or another language.
argument-hint: "[notes or scope to commit]"
---

# commit

User notes, may be empty: `$ARGUMENTS`

Reply in the user's language, but **write the entire commit message in English**: subject, body and footer. Translate the meaning of notes written in another language. Keep only proper names, code identifiers and quoted strings as they are.

## Process

1. **Look at the changes.** Run `git status`, `git diff`, `git diff --staged` and `git log --oneline -10`. Also read new untracked files. If there is nothing to commit, say so and stop.
2. **Look at the repo's conventions.** If there is a commitlint config, or rules in `CONTRIBUTING.md` or `CLAUDE.md`, use the types, scopes and lengths defined there. Take scopes from the commit history. If the history does not follow the standard, still use Conventional Commits.
3. **Choose the content.**
   - If files are already staged, commit only those unless the user says otherwise.
   - If nothing is staged, stage the files that belong to the request by name. Do not use `git add -A` or `git add .`.
   - Do not stage `.env`, build output or temporary files; leave them as they are and mention them in the report. If the content about to be committed contains a secret, stop and report it.
   - Split unrelated changes into separate commits, one purpose each.
4. **Write the message** as described below, based on the actual diff. Do not guess at reasons that neither the diff nor the user gives.
5. **Commit.** Use `git commit -m` for a one-line message. For a message with a body, use `git commit -F -` with a quoted heredoc (`<<'EOF'`) in Bash.
6. **Check** with `git log -1 --stat` and `git status`, then report the hash, the message and anything left uncommitted.

If the user only wants a message, provide it and do not commit.

## Format

```text
<type>(<scope>)!: <description>

<body>

<footer>
```

`scope`, `!`, body and footer are optional.

| Type | Use for |
|---|---|
| `feat` | A new feature for users |
| `fix` | A bug fix |
| `docs` | Documentation changes only |
| `style` | Code formatting only, no behavior change |
| `refactor` | Code restructuring that neither adds a feature nor fixes a bug |
| `perf` | A performance improvement |
| `test` | Adding or fixing tests |
| `build` | Build system or dependencies |
| `ci` | CI configuration and scripts |
| `chore` | Maintenance that fits no type above |
| `revert` | Reverting an earlier commit |

**Subject**

- Use the imperative mood: `add`, not `added` or `adds`.
- Start the description in lowercase and do not end it with a period.
- Aim for 50 characters for the whole line, 72 at most.
- Be specific about what changed. Avoid `update code`, `fix bug`, `misc changes`.
- `scope` is a short noun for the area of code, such as `auth` or `api`. Leave it out if it is unclear.

**Body**

- Add one only when the subject is not enough. Explain the reason and the impact; do not retell the diff.
- Separate it from the subject with a blank line, and keep each line to 72 characters.

**Footer**

- Breaking change: add `!` before the `:` and a footer `BREAKING CHANGE: <what breaks and how to migrate>`.
- Issue: `Closes #123` or `Refs #123`, only when the user or the branch name gives that number.
- Do not add `Co-Authored-By` for an AI or any other AI attribution line.

## Examples

```text
fix(auth): reject expired refresh tokens
```

```text
feat(api)!: paginate the orders endpoint

Large accounts timed out because every order was returned at once.

BREAKING CHANGE: GET /orders now returns { items, nextCursor }
instead of an array. Read results from the items field.
Closes #123
```

## Limits

- Commit only when the user has asked for a commit. Do not push on your own.
- Do not use `--amend`, rebase or rewrite history unless asked.
- Do not use `--no-verify`. If a hook fails, look at the error: fix it if it comes from the changes being committed, otherwise report it to the user.
- Do not change the git config. If `user.name` or `user.email` is missing, give the user the command to set it.
- Follow the branch rules in `CLAUDE.md`. If you are on the default branch and the rules forbid committing to it directly, create a new branch first.
