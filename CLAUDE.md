# Project Instructions

> Template note: replace every `{{PLACEHOLDER}}` below and delete this line when
> you spin up a real project from this harness. See `SETUP.md`.

## Memory

The repo `memory/` directory is the only place memories are stored: one `.md`
file per fact, indexed by a one-line pointer in `memory/MEMORY.md`. The harness
auto-memory path is symlinked to it. Types, file format, and save rules live in
[`memory/README.md`](memory/README.md); read it before saving a memory.

## Writing and Sourcing Discipline

The full, numbered rule set (R1 to R14) lives in `docs/writing-rules.md`. That
file is the single source of truth; the `deliverable-check` skill and the
`citation-checker` and `style-reviewer` agents reference it by R-number. Read it
before writing any deliverable. The three rules the project owner is most burned
by, in brief:

- **No made-up numbers (R2).** Never present an invented figure as fact. Source
  it, label it illustrative with round numbers, or cut it. In `research/` notes
  every figure carries a `[S#]` marker resolving to the note's Sources block.
- **No time estimates (R14).** Never size work in hours, days, or weeks. Use
  concrete units: lines of code, files touched, item counts, token count.
- **No em dashes (R1).** Banned in all prose. Replace with a comma, parentheses,
  two sentences, a colon, or "vs."/"or"/"to".

Two PostToolUse hooks enforce these at write time on Markdown files:
`check-em-dash.py` (R1, hard block) and `check-prose.py` (R2 and R14, advisory).

**Pre-ship gate.** Before any document goes to a stakeholder, run the
`deliverable-check` skill, and for number-heavy docs the `citation-checker` and
`style-reviewer` subagents.

---

## Repository Index and Frontmatter

**Read [`INDEX.md`](INDEX.md) first.** It is a generated map of every authored
doc, with a `status` and one-line `summary` per file, grouped by directory, with
superseded and frozen docs collapsed at the bottom. It exists so you (or an LLM
landing cold) can find the right file, and tell current from stale, in one read
instead of grepping the tree.

Every authored `.md` carries YAML frontmatter with two required fields and a few
optional ones:

```yaml
---
status: working          # required (see vocabulary below)
summary: One line for the index, what this file is.   # required
version: 0.3             # optional; living/versioned docs may keep it in the body instead
tags: [markets, onchain] # optional
supersedes: ../old.md    # optional
superseded_by: null      # optional (pair with the above)
---
```

**`status` answers "should I treat this as current truth?":**

| status | meaning |
|--------|---------|
| `canonical` | authoritative reference, cite freely |
| `working` | current findings/analysis, not authoritative |
| `source` | primary input (transcript, inbound doc); cite as evidence, not as fact |
| `draft` | in progress, not yet reliable |
| `superseded` | replaced, follow `superseded_by` |
| `frozen` | archived, do **not** cite |

`updated` is derived from git and the group is derived from the path, so neither
lives in frontmatter (nothing to keep in sync). When a file carries no `status`,
the generator infers one from its location (`build_index.py` `STATUS_RULES`), but
prefer to set it explicitly.

**Keep the index fresh:** run `python3 scripts/build_index.py` after adding,
moving, or re-statusing a doc. The `check-index-stale.py` hook prints an advisory
reminder when an authored `.md` is newer than `INDEX.md`. Validate with
`python3 scripts/build_index.py --check` (flags missing/unknown frontmatter and a
stale index). Backfill an existing corpus with `python3 scripts/seed_frontmatter.py`.

---

## Git Safety

- Never force push
- Never skip hooks
- Never commit secrets
- Use heredoc syntax for multi-line commit messages

---

## Project-Specific Instructions

**Project:** {{PROJECT_NAME}}
**Description:** {{PROJECT_DESCRIPTION}}

**Stakeholders:** {{STAKEHOLDERS}} (named owners for internal deliverables)

**Project glossary:** list canonical terms vs banned synonyms, and the canonical
spelling of the project and product names. The `deliverable-check` skill and
`style-reviewer` agent enforce these.

### Repository Structure

- `INDEX.md`: generated map of every authored doc (read it first; see above)
- `research/`: research notes, analysis, and findings (Markdown)
- `analysis/`: scripts for data analysis and quick prototyping
- `docs/`: structured documentation and reference material
- `scripts/`: utility scripts
- `memory/`: persistent memory files plus the `MEMORY.md` index
- `.claude/rules/`: rules for one area, scoped with `paths:` frontmatter so each
  loads only when Claude touches a matching file
- `docs/archive/`: frozen docs. Reads are denied in `.claude/settings.json` so
  search does not surface them; extend that `deny` list with generated or binary
  files nobody should read

### Conventions

- All research documents in Markdown. Start a note from `research/TEMPLATE.md`.
- Provenance as you go: every specific figure or factual claim in a `research/`
  note carries a `[S#]` source marker that resolves to the note's `## Sources`
  block. This is what `citation-checker` validates and `check-prose.py` looks for.
- Analysis scripts stay short and focused
- No build system. The only dependency is Python 3 (for the hooks) and bash (for
  the `scripts/` helpers).

### Scripts

- `scripts/setup.sh`: one-shot setup for a project spun up from the harness
  (memory symlink, placeholder check, hook tests, first index build). Idempotent.
- `scripts/check-setup.sh`: fails if any `{{PLACEHOLDER}}` is unfilled.
- `scripts/test-hooks.sh`: committed tests for both write-time hooks. Run after
  editing a hook.
- `scripts/build_index.py`: regenerates `INDEX.md` from frontmatter (`--check`
  validates without writing). Config block at the top maps paths to statuses.
- `scripts/seed_frontmatter.py`: backfills `status` + `summary` into docs that
  lack frontmatter (for adopting an existing corpus). Idempotent.
- `scripts/frontmatter.py`: shared no-dep frontmatter parser used by both.
- `scripts/test-index.sh`: committed tests for the index tooling.
