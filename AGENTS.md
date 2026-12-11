# Agents

Instructions for every coding agent working in the branchout projection (Claude, Codex, Gemini,
Cursor, OpenCode, ...). `CLAUDE.md` and `GEMINI.md` import this file; put shared rules here, not in
agent-specific config. Personal preferences stay in each person's own agent config.

## Required skills

Work in this projection needs the `branchout-skills` package: `branchout` (workspace and CLI),
`todo`, and `review-branchout-pr` (the skill the PR review bot runs). At the start of a session,
check that the `branchout` skill is available. If it is not, ask the user to install it before doing
branchout work:

- Claude Code: `claude plugin marketplace add Branchout/branchout-marketplace` then
  `claude plugin install branchout-skills@branchout-marketplace`. With `branchout claude` each
  projection has its own Claude config, so install it once per projection.
- Codex: `git clone https://github.com/Branchout/branchout-skills.git ~/.codex/branchout-skills`, then
  `ln -s ~/.codex/branchout-skills/skills ~/.agents/skills/branchout-skills`
- Gemini CLI: `gemini extensions install https://github.com/Branchout/branchout-skills`
- Cursor and OpenCode: see `skills/branchout-skills/README.md`

Until it is installed, read the skill directly when a task matches it:
`skills/branchout-skills/skills/<skill>/SKILL.md`.

## Memory

This projection keeps its shared memory in `brain/branchout-brain`, an
[Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) v0.3 bundle that
every agent reads and writes, versioned and auditable in git.

- At the start of a session read `brain/branchout-brain/MEMORY.md`, then follow its links only as far
  as the task needs.
- Write memory only there, following the rules in `MEMORY.md`. Its format replaces any built-in memory
  format your agent has. The repository is public: no secrets or personal details.
- If `brain/branchout-brain` is missing, run `branchout clone branchout-brain`.

## Commits and pull requests

- Every commit message has a body explaining why the change was made.
- No agent attribution: no `Co-Authored-By:` trailer naming an agent and no "Generated with ..." banner
  on commits, pull requests or comments. For Claude, set `"attribution": false` in your own settings.
