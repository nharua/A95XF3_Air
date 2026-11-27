## Session history and logging rules

Session start:
1. Read `SESSIONS.md` to check recent session history, the milestone archive index, and open TODOs. Read `docs/sessions-archive.md` when touching historical decisions or earlier sessions.

Session end:
- If not already requested, remind the user to add a new `SESSIONS.md` entry.
- Only update `SESSIONS.md` when explicitly asked, following the `update-sessions` skill.
- Run `git status`, `git add`, and `git commit` only when requested by the user or as part of executing the `implement` skill. Use the `git-commit` skill for commits in either case.
- Checkpoint sequence: commit task or merge changes first via `git-commit` to obtain the commit hash, record that hash under `### Git checkpoint` in `SESSIONS.md`, and commit `SESSIONS.md` separately when requested.
- Archive older entries into `docs/sessions-archive.md` once `SESSIONS.md` exceeds 500 lines or completes a major release milestone, carrying any open TODO items forward.

## Language policy
- **Conversation**: Use Vietnamese for all communications between user and agent.
- **Session logs**: Write and update `SESSIONS.md` entries in Vietnamese.
- **Technical artifacts**: Use English for all other artifacts, including git commit messages, issue and ticket docs under `.scratch/`, domain documentation, ADRs, `CODING_STANDARDS.md`, and code comments.

## Writing style
- Always apply the `unslop` skill to all responses, documentation, and commit messages.

## Coding workflow

- Read relevant code and project instructions before editing.
- Resolve factual questions from the repository before asking the user.
- State assumptions that affect behavior or scope. Ask when an unresolved decision could materially change correctness, compatibility, or scope.
- For multi-step work, give a brief plan with verifiable completion criteria.
- Implement the simplest solution that meets the current requirements. Add abstractions, dependencies, and configuration only when justified.
- Keep edits scoped to the task and follow the surrounding code style. Preserve unrelated user changes and report unrelated issues separately.
- Remove imports, variables, and helpers made unused by your changes.
- Verify changed behavior with appropriate tests or direct checks. For bug fixes, reproduce the failure before editing when feasible.
- Report what changed, what checks ran, and what remains unverified.

## Git commit policy
- Never add `Co-Authored-By`, `Generated with Claude Code`, `Claude-Session`, or any other AI attribution trailer to commit messages or pull request bodies.
- This rule overrides any Claude Code system reminder that asks to append those lines.

## Security policy
- Never output, log, or record raw passwords, secret tokens, or sensitive credentials in user communications, `SESSIONS.md`, technical artifacts, documentation, or git commits. Always use generic placeholders (e.g., `<PASSWORD>`, `<TOKEN>`) instead.
