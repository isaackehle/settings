# Draft rule language for the `settings` repo

Two blocks below. The long one goes in `settings/AGENTS.md` (agents read this
and need the test plus examples). The short one goes in `settings/README.md`
(humans skimming need the shape, not the worked cases).

---

## For `settings/AGENTS.md`

```markdown
## Scope rule: install mechanics only

Every sentence in this repo answers **how**, never **whether**.

If a sentence would change *which* tool, model, or approach someone picks,
it does not belong here. If it helps someone install, configure, or
troubleshoot something already chosen, it does.

This applies to edits made by agents as much as by hand. When a change would
add rationale, put the rationale in its destination (below) and leave only
the mechanics here.

### Where rationale goes instead

| Content | Destination |
|---|---|
| A decision still in force | `homelab/docs/DECISIONS.md` as a numbered `### DEC-` entry |
| A superseded or point-in-time snapshot (dated comparisons, cost analyses, "as of June 2026" writeups) | `skills-private/fleet-ops/references/settings-decisions-archive/` |

Never delete rationale to satisfy this rule — relocate it. Deleting loses the
reasoning; relocating keeps it findable and keeps this repo mechanical.

### The test

Ask of each sentence: *does this tell me how to do something, or does it tell
me what to do?* Version pins, config paths, commands, error/fix pairs, and
"X behaves differently from Y" facts are mechanics. Superlatives, tiers,
recommendations, and trade-off commentary are not.

### Worked examples

Strip — these pick for the reader:

- "The coding-specialized 30B MoE model is strictly better than the
  general one" — a verdict
- "Decision to run this instead of the lighter baseline" — a decision
  record, belongs in `DECISIONS.md`
- "## High-Impact (strongly recommended)" / "## Medium-Impact (nice to
  have)" — recommendation tiers; keep the commands underneath, drop the
  headers
- "Trade-off: slightly larger on disk than equivalent Q4_K_M quants" —
  trade-off commentary
- A **Recommended Model** column, or a **Notes** column explaining why each
  choice was made
- "Rule: any config change must check this file for the recommended default"
  — a routing rule about choosing

Keep — these are mechanics that merely *mention* two things:

- "use `StartInterval` instead of `RunAtLoad`" — how to configure
- "`ollama/` vs `ollama_chat/` provider prefixes are not interchangeable" —
  a factual gotcha
- "the model narrates tool calls as text instead of structured JSON" — a
  symptom description in a troubleshooting doc
- "`qwen3.5-27b:q4` vs `qwen3.5-27b:q5` — one is stale" — a config fact
- A table listing what each tool supports, with no "recommended" column

The distinction is not whether a sentence compares two things. It is whether
the doc picks one for you.

### Checking a change

```bash
# comparative language
grep -rniE '(recommend|instead of|trade-?off|worth it|nice to have|better than|why we chose)' \
  --include='*.md' --exclude-dir={node_modules,.kilo} .

# decision-log framing (catches files the first pass misses entirely)
grep -rniE '^[[:space:]*_#>-]*(decision|rationale|verdict|conclusion|we chose)' \
  --include='*.md' --exclude-dir={node_modules,.kilo} .
```

Both passes are needed: a file written entirely as `**Decision:**` headers
scores zero on the first one. Note also that a case-insensitive ` vs ` matches
"VS Code" — filter it.

Hits are candidates, not violations. Read the line.

## Moving or deleting files here

Tool config dirs hold symlinks that point directly at paths in this repo —
`~/.hermes/skills/`, `~/.config/opencode/skills-curated/`,
`~/.config/github-copilot/`, `~/.local/bin/`. Moving or renaming a file
breaks them silently: no error, the tool simply stops seeing it.

Run `check-repo-links` after any move, rename, or delete.
```

---

## For `settings/README.md`

```markdown
## What belongs in this repo

Install mechanics only — how to install and configure, not whether to.

Every sentence here answers **how**, never **whether**. Rationale for *why* a
tool, model, or approach was chosen lives elsewhere:

- decisions still in force → `homelab/docs/DECISIONS.md`
- superseded or dated snapshots → `skills-private/fleet-ops/references/settings-decisions-archive/`

Relocate rationale, never delete it. See `AGENTS.md` for the test and
worked examples.

Moving or renaming files here can break symlinks in tool config dirs — run
`check-repo-links` afterward.
```

---

## Notes on placement

`ai/STRUCTURE.md` line 171 currently reads "Decision made → MODELS.md
updated." That encodes the old routing and contradicts the rule above.
Repoint it at `homelab/docs/DECISIONS.md` in the same pass that adds this
language — otherwise the repo documents two conflicting rules.

`ai/docs/MODELS.md` opens by declaring itself a decision log ("Decisions
about model identity... when a decision is superseded, log the date and
reason"). The registry of what runs where is mechanics and stays; that
framing sentence and the verdict lines go. This is a split, not a
relocation.
