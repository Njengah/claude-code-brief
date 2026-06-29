# Claude Code Brief

A Claude Code plugin that briefs you at the start of every session.

Run `/briefme` and Claude reads your git history, recent changes, open TODOs, and CLAUDE.md so you never have to re-explain your project again.



---

## How it Works

Every developer using Claude Code has the same problem. You open a new session and spend the first few minutes re-explaining what you were working on, what changed, and what the conventions are.

`/briefme` fixes that. One command and Claude walks in already knowing:

- What you worked on last (from git log)
- What files changed recently (from git diff)
- What TODOs and FIXMEs are open (from grep)
- Whether your tests are passing
- Your project conventions (from CLAUDE.md)

---

## Install

### Option 1: From the Claude Code marketplace

```
/plugin marketplace add Njengah/claude-code-brief
/plugin install claude-code-brief@Njengah
```

### Option 2: Clone and auto-load

```bash
git clone https://github.com/Njengah/claude-code-brief
cp -r claude-code-brief/.claude/skills/claude-code-brief your-project/.claude/skills/
```

Claude Code auto-loads plugins from `.claude/skills/` so `/briefme` will be available in your next session.

---

## Usage

```
/briefme
```

Claude will produce a clean briefing in this format:

```
📋 Project Briefing

Last worked on: [summary from git log]
Recent changes: [files changed in last commit]
Open TODOs: [list with file and line number]
Test status: [passing or failing]
Project conventions: [key rules from CLAUDE.md]
```

---

## Works With

- Claude Code (Anthropic)
- Any model running through Claude Code

---

## License

MIT