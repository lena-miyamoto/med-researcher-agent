# CLAUDE.md

## Command Contract

- Run all repo Python tools through `uv run ...` from repo root. Applies to Claude Code, Copilot, every subagent.
- No direct filesystem access to `med-db/` — exclusive domain of the `med-db` skill. Tool layer is only interface.
- After edits to any `*.md`: `uv run lint-md` (or `--fix`). **Never run `uv run rumdl` directly**.
- After edits to `*.md` under `./med-db/`: also `uv run lint-md --fix-source-md <PATH>` on changed file or containing archive dir.
- Canonical test command after editing any `*.py`: `.claude/scripts/bwrap-pytest.sh`, but only when `bwrap` is on PATH (`command -v bwrap`).
  - All Python tests live under `tests/` and run in the root project.
  - Execute the script directly — it has a working shebang; never call it through `sh`, `bash`, `uv run`, or any other program.
  - Without `bwrap`, fall back to `uv run test` from the repo root.
  - When the wrapper is available, never run bare `pytest` — it bypasses the read-only, network-isolated sandbox.
- **Run the wrapper bare — this is the only sanctioned invocation.** The permission allow rule matches the wrapper as a single leaf command plus its arguments → the wrapper binary must start the command line, repo-relative (`.claude/scripts/…` or `./.claude/scripts/…`); its own arguments — pytest filters — are allowed.
  - Forbidden: pipe (`| tail`), chain (`&&`, `||`, `;`), shell or runner prefix (`sh`, `bash`, `uv run`, …), absolute path, second command on the line.
  - Anything else adds an unallowed leaf command or an unmatched path → the hook prompts instead of running.
- Lint/format: `uv run lint` and `uv run format` (default `.claude/scripts` + `tests`; `--fix` to autofix; paths to override).
- Diagnose repo Python bugs through test harness: write regression test, run `.claude/scripts/bwrap-pytest.sh` (`uv run test` without `bwrap`), fix, re-run. Never poke script internals with inline interpreter or throwaway script.

## Source Of Truth

- `.claude/` owns skills/agents/scripts; `.github/` holds thin wrappers only. Shared utilities: `.claude/scripts/utils.py` (extract helpers used by ≥2 scripts; don't pre-emptively generalize).
- Instruction files under `.claude/` must never reference `med-db` archive by file path or CLI command — `med-db/` gitignored, regenerated per checkout; references break on fresh machine. Refer to `med-db` skill by name only. Exception: `med-db` skill's own files (`.claude/skills/med-db/SKILL.md` and `.claude/agents/references/med-db-commands.md`) sole owners of those paths and commands. Never cite generated, ignored, or archive output paths as templates, exemplars, or sources of truth.
- Instruction files and code examples must never contain real names or personalized details lifted from session logs. Anonymize every example — generic roles (`the client`, `their partner`) or placeholder names, never actual client or developer names.
- Repo-owned content (DSM-5-TR and ICD-11 mental-health codes, therapy methodology guidelines, research briefs) lives in version-controlled files under `.claude/`; copyrighted or external content fetched via the `med-db` skill at first init.
- German prose: standard orthography (umlauts, `ß`), unless requested.

## Working Rules

- Make smallest local change that works. If patch context stale, re-read and retry.
- Scratch files ephemeral unless asked otherwise.
- **Never format by hand.** Run formatter: `uv run lint-md --fix` (`*.md`), `uv run format` (`*.py`).
- Read `.claude/agents/references/coding-style.md` before writing or editing Python.
- Read `.claude/scripts/DEVELOPER.md` before modifying `.claude/scripts/`.

## Commits

Commit messages follow Conventional Commits v1.0.0 — <https://www.conventionalcommits.org/en/v1.0.0/#specification>.

## Medical DB

**Only the `med-db` skill may touch `./med-db/` files directly.** Sole executor.
