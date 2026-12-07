# Claude

## Memory

This projection keeps its shared memory in `brain/branchout-brain`, an
[Open Knowledge Format](https://github.com/open-knowledge-format/open-knowledge-format) v0.3 bundle that
every agent (Claude, Codex, Gemini, ...) reads and writes, versioned and auditable in git.

- At the start of a session read `brain/branchout-brain/MEMORY.md`, then follow its links only as far
  as the task needs.
- Write memory only there, following the rules in `MEMORY.md`, and commit each change with a body
  explaining why. The repository is public: no secrets or personal details.
- If `brain/branchout-brain` is missing, run `branchout clone branchout-brain`.

`branchout claude` points auto memory at the brain (`BRANCHOUT_CLAUDE_MEMORY` in the
Branchoutfile). The brain's OKF format replaces the built-in memory file format: use its frontmatter
(`type`, `title`, `description`, `generated`), standard markdown links with bundle-absolute paths instead
of `[[name]]` links, and its directory `index.md` files instead of adding lines to `MEMORY.md`.
