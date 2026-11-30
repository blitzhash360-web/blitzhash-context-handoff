# AGENTS.md — BlitzHash Context Handoff

Instructions for AI coding agents (Cursor, Claude Code, Codex, Copilot, Windsurf, Gemini, Qoder and others).

**Which case are you in?**

- **You were given this repo's link and asked to set up a handoff / context files for a project** → follow [Set up Context Handoff in a project](#set-up-context-handoff-in-a-project), every step, in order.
- **You are working on this repo's own code** → skip to [Working on this repo](#working-on-this-repo).

---

## Set up Context Handoff in a project

**Do not stop after `init`.** The job is done when `HANDOFF.md` exists and its human sections are filled in, the rules file for every agent tool the project uses is exported, the secret check passes, a CI check guards it, and the skill is installed. Finish every step and the [Definition of done](#definition-of-done).

What it is: a zero-dependency Node CLI that writes one `HANDOFF.md` from the code (stack, commands, folders, env var **names only**, public-prefix warnings, deploy/CI, TODOs, recent commits) plus human sections (Decisions, Conventions, Open tasks, Gotchas), then exports it to Cursor, Claude Code, AGENTS.md, Windsurf, Copilot and Gemini rules files. It never reads env values, redacts key-shaped strings, and refuses to write output that still looks like a secret. Node.js 18.17+, no network (besides the `npx` download).

### Step 0 — Ground rules (no regressions)

1. `git status` clean, or a new branch (`git checkout -b add-handoff`).
2. Files this adds/edits: `HANDOFF.md`, the exported rules files (Step 4), `.github/workflows/context-check.yml`, and the skill folder. In rules files that already exist, **only the `<!-- context-handoff:start -->…end` block is added or replaced**; the rest of the file stays as it was. Do not touch app code.
3. Never put secret values into `HANDOFF.md` (names only). Never `--force` over a hand-written `.cursor/rules/project-context.mdc` without asking.
4. The host's build/lint/test must behave exactly as before (this adds docs only); run them once at the end.

### Step 1 — Detect

```bash
git status
ls HANDOFF.md AGENTS.md CLAUDE.md GEMINI.md .github/copilot-instructions.md .cursor/rules .windsurf/rules 2>/dev/null   # existing agent files
cat package.json 2>/dev/null | head -30
```

Pick export targets from what the project uses (existing files/folders above, or the user's tools). If unsure, use `all`.

### Step 2 — Preview, then write HANDOFF.md

```bash
npx -y github:blitzhash360-web/blitzhash-context-handoff scan      # prints what init would write, writes nothing
npx -y github:blitzhash360-web/blitzhash-context-handoff init      # creates or refreshes HANDOFF.md
```

Expected: `HANDOFF.md` with an auto-generated block between `context-handoff:auto` markers and seeded human sections. Re-running `init` replaces only the auto block.

### Step 3 — Fill the human sections

Open `HANDOFF.md` and fill **Decisions**, **Conventions**, **Open tasks**, **Gotchas** with what you can confirm from the code and the conversation (e.g. why a library was chosen if documented, naming/style rules visible in the code, TODOs that matter, known traps such as "webhook not verified yet"). Ask the user for what you cannot infer; leave a short `TODO: ask owner` rather than guessing. Never paste env values.

### Step 4 — Export to every agent tool

```bash
npx -y github:blitzhash360-web/blitzhash-context-handoff export                         # dry run: lists files and actions
npx -y github:blitzhash360-web/blitzhash-context-handoff export --write                 # all targets
# or: --to cursor,claude,agents,windsurf,copilot,gemini (comma-separated subset)
```

| Target | File |
|---|---|
| `cursor` | `.cursor/rules/project-context.mdc` (`alwaysApply: true`) |
| `claude` | `CLAUDE.md` |
| `agents` | `AGENTS.md` |
| `windsurf` | `.windsurf/rules/project-context.md` |
| `copilot` | `.github/copilot-instructions.md` |
| `gemini` | `GEMINI.md` |

### Step 5 — Secret / staleness check and CI

```bash
npx -y github:blitzhash360-web/blitzhash-context-handoff check; echo "exit=$?"     # expect 0
```

Create `.github/workflows/context-check.yml`:

```yaml
name: Context check
on: [pull_request]
permissions:
  contents: read
jobs:
  context:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npx -y github:blitzhash360-web/blitzhash-context-handoff check
```

### Step 6 — Install the skill (keeps it fresh later)

```bash
npx -y degit blitzhash360-web/blitzhash-context-handoff/skills/context-handoff .claude/skills/context-handoff   # Claude Code
npx -y degit blitzhash360-web/blitzhash-context-handoff/skills/context-handoff .agents/skills/context-handoff   # other Agent Skills tools
```

No `degit`? `mkdir -p .claude/skills/context-handoff && curl -fsSL https://raw.githubusercontent.com/blitzhash360-web/blitzhash-context-handoff/main/skills/context-handoff/SKILL.md -o .claude/skills/context-handoff/SKILL.md` (same for `.agents/skills/`).

### Step 7 — Verify

```bash
test -f HANDOFF.md && grep -c "context-handoff:auto" HANDOFF.md            # expect 2 (start/end markers)
npx -y github:blitzhash360-web/blitzhash-context-handoff check; echo "exit=$?"   # expect 0
grep -l "context-handoff:start" AGENTS.md CLAUDE.md GEMINI.md .github/copilot-instructions.md 2>/dev/null
git diff --stat      # HANDOFF.md, exported files, workflow, skill only; pre-existing text in rules files unchanged
```

Run the host's build/test once: unchanged.

### Step 8 — Report

List the files written, which sections you filled and which need the owner's input, and how to refresh: `npx -y github:blitzhash360-web/blitzhash-context-handoff init && npx -y github:blitzhash360-web/blitzhash-context-handoff export --write`.

### Definition of done

- [ ] `HANDOFF.md` written; human sections filled or marked `TODO: ask owner`
- [ ] Exported to every agent tool the project uses; existing rules text preserved
- [ ] `check` exits 0; CI workflow added
- [ ] Skill installed; host build/tests unchanged; user told what to fill in and how to refresh

### Troubleshooting

| Symptom | Fix |
|---|---|
| `init`/`export` refuses to write (secret pattern) | Something key-shaped is in a TODO, commit subject or your text. Remove it from the source, then re-run. |
| `.cursor/rules/project-context.mdc` skipped | It was hand-written. Ask before `--force`, or use a different target. |
| `check` warns HANDOFF.md is stale | Re-run `init` then `export --write`. |
| No git history section | Not a git repo, or `--no-git` was used. |

### Rollback

Delete `HANDOFF.md`, the workflow, the skill folders, and files that export created; in files that existed before, delete only the `<!-- context-handoff:start -->…<!-- context-handoff:end -->` block. Or `git checkout -- .` before committing.

---

## Working on this repo

- Zero dependencies, Node 18.17+, ESM. CLI `bin/context-handoff.mjs`; logic in `src/`; skill in `skills/context-handoff/SKILL.md`; demo app in `examples/demo-app`.
- Test: `npm test` and `node bin/context-handoff.mjs demo`. Tests assert fake `.env` values never appear in any output; keep that passing.
