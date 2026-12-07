# The CLAUDE.md Guide

**🇹🇷 Türkçe: [CLAUDE.md Hazırlama Rehberi](README.tr.md)**

How to write the file that stops Claude Code from relearning your project every
session. Built from 16 real CLAUDE.md files pulled from public repositories, with
every technical claim checked against the installed binary and the official docs.

This is not an essay. It is a skeleton you copy — except for the project section,
which you will not write by hand.

---

## There is no such thing as "a CLAUDE.md"

The files we collected fall into three distinct shapes. Most bad CLAUDE.md files
are bad because they mix the first two.

**The project file** — useless anywhere else. Build commands, directory layout,
"API handlers live in `src/api/handlers/`". Anthropic's own repo (158k ⭐) is the
pure form: 2.2 KB, and not one line of it is advice you could copy. It is entirely
rules about that repository.

**The behavior file** — knows nothing about your project, corrects the model's
habits. "Don't add features that weren't asked for." "State your assumptions."
The most-starred CLAUDE.md on GitHub (239k ⭐) is 2.3 KB and is only this.

**The routing file** — holds no rules, says where the rules are. Supabase's file
(116k ⭐) is **11 bytes**. The whole thing:

```
@AGENTS.md
```

Mix the first two and the file grows. Once it grows, it stops being followed.
This skeleton keeps them apart.

---

## 1. Let Claude write the project section

Plan mode exists for exactly this. Claude reads files and runs shell commands to
explore, then writes a plan — **but does not touch your source.** No edits happen
until you approve.

Open a session at your project root, press `Shift+Tab` until the status bar reads
`⏸ plan mode on`, and paste this:

```
Study this project and plan a CLAUDE.md for the repository root.

Cover only:
- What this project is, one sentence
- Stack and versions (read them from files, do not guess)
- Directory layout: what lives in each top-level directory
- Commands: dev, build, test, lint — from package.json / Makefile / pyproject
- Verification order: after a change, which command runs in which order
- Conventions specific to this repo that contradict general knowledge

Leave out:
- Generic software advice ("write clean code", "remember tests")
- Anything already obvious from the code
- Files and commands that do not exist yet

Stay under 200 lines. For each item, name the file you read it from.
```

When the plan appears, **press `Ctrl+G`.** The plan opens in your own text editor
so you can cut the padding before Claude proceeds. Then approve, and it writes
the file.

For a one-shot version, prefix a single prompt with `/plan`.

**The stronger option.** Claude Code ships a newer `/init` behind an environment
variable:

```bash
CLAUDE_CODE_NEW_INIT=1 claude
```

Started this way, `/init` asks which artifacts to set up (CLAUDE.md, skills,
hooks), explores your codebase with a subagent, closes gaps by asking you
follow-up questions, and presents a reviewable proposal **before writing any
files.** If a CLAUDE.md already exists, it proposes improvements instead of
overwriting.

---

## 2. The skeleton

Once Claude has filled in the project section, the file should look like this:

```markdown
# CLAUDE.md

## Project
[Claude fills this — one sentence, what this thing does]

## Stack
[Claude fills this — language, framework, database, with versions]

## Layout
- [directory/] — [what lives here]

## Commands
- Dev: `...`
- Build: `...`
- Test: `...`
- Lint: `...`

## Verification
After every change, in this order:
1. `[type check]`
2. `[test]`
3. `[lint]`

## Conventions
- [Rules true here that contradict general knowledge]

## Don't
- [Anti-pattern] → do [this] instead

## References
- Behavior rules: @.claude/behavior.md
```

That last line is where the leverage is.

---

## 3. Wire behavior rules in as references

A path starting with `@` is **imported**: that file is loaded into context
alongside the CLAUDE.md referencing it. Relative and absolute paths both work,
relative ones resolve against the importing file, and imports nest up to four
hops deep.

Why a separate file: project facts change with every refactor, behavior rules stay
stable for years. Keep them in one file and you break one while updating the other.

**Two traps, both silent:**

**Imports do not reduce context cost.** The official docs are explicit: imports
help you organize a long file but don't reduce its context cost, because imported
files load together with the CLAUDE.md that imports them. Importing a 40 KB rules
file costs exactly what pasting 40 KB inline costs. You gain organization, not
budget.

**Every unquoted `@` is an import.** Write `@old-rules.md` as a note to yourself
and Claude Code will actually load that file. To keep it as text, wrap it in
backticks — `` `@old-rules.md` ``. Import parsing skips code spans and fenced
blocks.

**To add rules without paying context for them**, use `.claude/rules/`. Give a
rule file a `paths` field and it loads only when Claude touches matching files.
Your frontend rules stop eating context while you work on the backend.

**Multi-step procedures belong in a skill, not here.** If it's a procedure — how
to deploy, how to write a migration — don't put it in CLAUDE.md. Make it a skill
and leave only the routing behind. `openai/openai-agents-python` (31k ⭐) does
this with a single section called "Mandatory skill routing": which work goes to
which skill, nothing more.

---

## 4. Three things that kill the file

**Length.** Target under 200 lines. Longer files consume more context and reduce
adherence. That's the official guidance, not a guess.

**Contradiction.** When two instructions conflict, Claude picks one arbitrarily —
and won't tell you which.

**Staleness.** The quiet one. Leave a command in the file that no longer exists
and Claude will try to run it. To catch it:

```
/doctor prompt-audit
```

It finds instructions written for older models, references to files and commands
that don't exist, and files that contradict each other, then shows proposed edits.
Nothing changes until you tell it to apply them. Requires Claude Code v2.1.283 or
later.

Why this matters more than it sounds: the most-starred CLAUDE.md in the world
**hasn't been updated since 2026-04-20.** Seven months. 239k stars, 23k forks, and
nobody maintaining it. A stale rule is worse than no rule, because now you trust it.

---

## 5. Verify it actually loaded

Writing the file doesn't mean it's being read. In a session:

```
/context all
```

Find your file under **Memory files**. If it isn't there, it isn't loading, and
every rule you wrote is something only you know.

Load order is worth knowing too: files are read from the filesystem root down to
your working directory, so `foo/CLAUDE.md` lands in context before
`foo/bar/CLAUDE.md`. Within each directory, `CLAUDE.local.md` is appended after
`CLAUDE.md` — your personal notes are the last thing read. Put `CLAUDE.local.md`
in `.gitignore`.

---

## Sources

All opened and verified on 2026-12-07. Nothing was copied here — most of these
carry no license, which means no redistribution rights. Go read them yourself:

- [`multica-ai/andrej-karpathy-skills`](https://github.com/multica-ai/andrej-karpathy-skills)
  — 239k ⭐, 2.3 KB. Four-section behavior file. Best of its kind, unmaintained for seven months
- [`anthropics/claude-code`](https://github.com/anthropics/claude-code) — Anthropic's own.
  What a pure project file looks like
- [`supabase/supabase`](https://github.com/supabase/supabase) — 11 bytes. The routing file
- [`openai/openai-agents-python`](https://github.com/openai/openai-agents-python)
  — 16.6 KB, MIT. The enterprise shape; skill routing lives here
- [`josix/awesome-claude-md`](https://github.com/josix/awesome-claude-md) — curated
  collection of CLAUDE.md files from real projects
- [Official docs](https://code.claude.com/docs/en/memory)

Large projects with **no** CLAUDE.md at all: `sst/opencode` (231k ⭐),
`vercel/next.js`, `remotion-dev/remotion`. The file isn't mandatory. If you write
one, write one that works.

---

## Verification

Every technical claim here was checked on 2026-12-07 against Claude Code
**2.1.296** installed locally, the output of `claude --help` (`--permission-mode`
accepts: acceptEdits, auto, bypassPermissions, manual, dontAsk, plan), and the
official documentation at `code.claude.com/docs/en/memory`, `/permission-modes`
and `/common-workflows`. Star counts and file sizes were read the same day from
the GitHub API.

---

Written alongside [@sifirdanclaude](https://instagram.com/sifirdanclaude), a
Turkish-language series on Claude Code.
