---
name: briefme
description: Produce a smart project briefing at the start of a session — summarizes CLAUDE.md rules, recent git history, last-commit file changes, open TODO/FIXME/HACK comments, and test status, then prints a clean briefing. Run when the user asks to be briefed on a project (e.g. "/briefme", "brief me on this project", "what's the state of this repo").
argument-hint: "[optional: path to project root, defaults to current directory]"
---

# briefme — Smart Project Briefing

When the user invokes `/briefme`, gather context about the current project and produce a concise, well-formatted briefing. The goal is to let a developer (or a fresh Claude session) get up to speed on a project in seconds without re-explaining anything.

## What to do

Run the steps below, then print the briefing in the exact format specified at the end.

All shell commands MUST work on both Windows PowerShell and Linux. Prefer core `git` subcommands (they behave identically on both platforms) over platform-specific text tools. Use the Bash tool for the commands below — it runs POSIX sh on both OSes, so the same command string works everywhere. Do NOT use `find`, `grep`, `sed`, or `awk` as raw shell calls; use `git grep` (cross-platform) or the dedicated Grep tool instead.

If an optional step has nothing to show (e.g. no CLAUDE.md, no TODO comments, not a git repo), state that plainly in the briefing — do not skip the section.

### Step 1 — Summarize project conventions from CLAUDE.md

- Read `CLAUDE.md` in the project root if it exists (use the Read tool).
- Extract the key rules and conventions: coding standards, build/test commands, architecture notes, forbidden patterns, and any "IMPORTANT"/"MUST" directives.
- If no `CLAUDE.md` exists, note "No CLAUDE.md found" for that section.

### Step 2 — Summarize the last 10 commits

- Run: `git log --oneline -10`
- Summarize what changed across those commits in 1–3 sentences (themes, not a commit-by-commit dump). Also surface the single most recent commit's subject line verbatim for the "Last worked on" field.

If the directory is not a git repository, run `git rev-parse --is-inside-work-tree` first to confirm, and if it fails, note "Not a git repository" for the git-backed sections.

### Step 3 — Show files changed most recently

- Run: `git diff --stat HEAD~1 HEAD`
- List the files that changed, with insertions/deletions, ordered by magnitude (most churn first). Call out the single most-changed file.

### Step 4 — Find open TODO / FIXME / HACK comments

- Use `git grep` so the same command works on Windows PowerShell and Linux:
  - `git grep -n -E "TODO|FIXME|HACK" -- . ':(exclude)node_modules' ':(exclude).git'`
  - If `git grep` finds nothing (e.g. empty index), fall back to the Grep tool with pattern `TODO|FIXME|HACK`, which is also cross-platform.
- List each hit as `file:line  <comment text>`. Group by marker type (TODO, FIXME, HACK). Cap the list at 30 entries and note if more exist.

### Step 5 — Check test status

Determine the project's test command, then run it.

- If `package.json` exists (Read it): use the `test` script → run `npm test --silent` (or `npm test` if `--silent` is unsupported). If there is no `test` script, note "No test script in package.json".
- Else if `requirements.txt` or `pyproject.toml` exists: run `pytest -q` (or `python -m pytest -q`).
- Else if `Cargo.toml` exists: run `cargo test --quiet`.
- Else if `go.mod` exists: run `go test ./...`.
- Else: note "No recognized test setup found".

Run the chosen test command with a reasonable timeout (e.g. 120s). Capture the exit code and the tail of the output. Report PASS or FAIL with a one-line summary (e.g. "12 passed, 0 failed" or "1 failed: test_xyz"). Do not dump the full test log.

Treat a non-zero exit code as failing. If the command is not found, note that (e.g. "pytest not installed").

### Step 6 — Print the briefing

Produce EXACTLY this format, in this order, using the gathered data. Use bold labels. Keep it tight — this is a briefing, not a report.

```
## 📋 Project Briefing

**Last worked on:** <one-line summary from most recent commit, or "Not a git repository">

**Recent changes:** <files from `git diff --stat HEAD~1 HEAD`, most-changed file first; or "Not a git repository">

**Open TODOs:** <grouped list of TODO/FIXME/HACK with file:line, or "None found">

**Test status:** <PASS/FAIL + one-line summary, or "No test setup found">

**Project conventions:** <key rules from CLAUDE.md as a short bulleted list, or "No CLAUDE.md found">
```

## Notes

- Keep the whole briefing readable in one screen — trim verbose git diffs and long TODO lists.
- Never invent facts. If a command produced no output, say so rather than guessing.
- Do not modify any files. `/briefme` is read-only.
- The optional argument is a path to the project root; if provided, `cd` there (or pass `--git-dir`/`-C` to git) before running. Default is the current working directory.