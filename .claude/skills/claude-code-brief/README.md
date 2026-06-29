# claude-code-brief

A [Claude Code](https://claude.com/claude-code) plugin that adds a `/briefme` command — a smart project briefing at the start of every session so you never have to re-explain your project.

When you run `/briefme`, Claude gathers context about your repo and prints a clean, one-screen briefing covering:

- **Last worked on** — summary of your most recent commit
- **Recent changes** — files changed in the last commit (`git diff --stat HEAD~1 HEAD`)
- **Open TODOs** — every `TODO`, `FIXME`, and `HACK` comment with file + line
- **Test status** — pass/fail from your project's test command (npm / pytest / cargo / go)
- **Project conventions** — key rules distilled from your `CLAUDE.md`

## Why

The first 5 minutes of any session are usually spent re-orienting: *what did I just do, what's broken, what were my conventions again?* `/briefme` answers all of that in one command — for you, for a teammate, or for a fresh Claude session that has no memory of yesterday's work.

## Installation

### From a local checkout

```bash
git clone https://github.com/njengah/claude-code-brief.git
cd claude-code-brief
claude plugin add .claude/skills/claude-code-brief
```

Then restart Claude Code (or run `/skills` to reload) and the `briefme` skill will be available.

### Marketplace (if published)

```bash
claude plugin add claude-code-brief
```

## Usage

Inside any project:

```
/briefme
```

Or brief a specific project root:

```
/briefme ../other-repo
```

### Example output

```
## 📋 Project Briefing

**Last worked on:** feat(auth): add JWT refresh token rotation (a1b2c3d)

**Recent changes:**
- src/auth/tokens.ts  +42 -7  (most-changed)
- src/auth/index.ts   +3  -1
- tests/auth.test.ts  +18 -0

**Open TODOs:**
- TODO: src/auth/tokens.ts:88 — support key rotation
- FIXME: src/db/pool.ts:14 — connection leak under load
- HACK: src/utils/dates.ts:23 — timezone hack, replace with Intl

**Test status:** PASS — 47 passed, 0 failed (npm test)

**Project conventions:**
- Use named exports, no default exports
- All async fns must handle timeouts
- Run `npm test` before every commit
- No new dependencies without ARCH review
```

## How it works

`/briefme` is a single Claude Code skill (`skills/briefme/SKILL.md`). It instructs Claude to:

1. Read `CLAUDE.md` and distill the key rules.
2. Run `git log --oneline -10` and summarize the last 10 commits.
3. Run `git diff --stat HEAD~1 HEAD` to surface the most recently changed files.
4. Search for `TODO` / `FIXME` / `HACK` comments across the codebase (via `git grep`, cross-platform).
5. Detect and run the project's test command (from `package.json`, `requirements.txt`/`pyproject.toml`, `Cargo.toml`, or `go.mod`).
6. Print the briefing in the fixed format shown above.

All commands use core `git` subcommands and the dedicated search tools so they behave identically on Windows PowerShell and Linux. No external dependencies are required.

## Requirements

- Claude Code with plugin support
- `git` on your PATH (for the git-backed sections)
- The project's own test runner installed (npm, pytest, cargo, or go) if you want test status

## Plugin layout

```
.claude/skills/claude-code-brief/
├── .claude-plugin/
│   └── plugin.json          # plugin manifest (name: claude-code-brief)
├── skills/
│   └── briefme/
│       └── SKILL.md         # the /briefme skill (name: briefme)
└── README.md
```

## License

MIT