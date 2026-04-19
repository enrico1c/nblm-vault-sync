# nblm-vault-sync — Claude Code Skill

A Claude Code skill that automatically syncs every NotebookLM `ask` response back into its corresponding Obsidian vault node — **~500 tokens overhead per query**, no searches, no full note reads.

---

## What it does

Every time Claude queries a NotebookLM notebook, this skill:

1. **Routes** — maps the notebook ID to its Obsidian pivot note via a static lookup table (zero vault searches)
2. **Extracts** — pulls 3–5 key facts from the response using a compact prompt
3. **Appends** — inserts a dated update block at the end of the mapped note via `mcp__obsidian__insert`

The result is a live knowledge graph: each NotebookLM notebook has an Obsidian node that accumulates every insight Claude pulls from it across sessions.

---

## Token cost

| Step | Cost |
|---|---|
| Load routing table (once per session) | ~200 tokens |
| Per query: extract + insert | ~500 tokens |
| **vs. naive search + read + rewrite** | **~5,400 tokens** |

**~10× cheaper** than the naive approach (search → read note → rewrite).

---

## Install

### 1. Copy the skill file

```bash
# Windows (Git Bash)
cp nblm-vault-sync.md ~/.claude/skills/nblm-vault-sync.md

# macOS / Linux
cp nblm-vault-sync.md ~/.claude/skills/nblm-vault-sync.md
```

### 2. Copy and customize the routing table

```bash
cp nblm-node-map.example.json /path/to/your/vault/.claude/nblm-node-map.json
```

Edit `nblm-node-map.json` to map your own notebook IDs (first 8 chars) to your vault note paths:

```json
{
  "ffa2c559": "Finance/Algorithmic-Trading-Hub.md",
  "ea34c3f0": "Finance/Monte-Carlo-Methods.md"
}
```

### 3. Wire into the notebooklm skill

After the `ask` command in your `notebooklm.md` skill, add:

```
#### After every ask — vault sync (automatic)
Run nblm-vault-sync: load routing table → route by notebook ID → extract facts → append to mapped note.
```

---

## How the routing table works

- **Key:** first 8 characters of the NotebookLM notebook UUID
- **Value:** path to the Obsidian note, relative to vault root
- **New notebooks:** if the ID isn't in the table, Claude asks which note to map it to, then adds the entry automatically

---

## Update block format

Each sync appends this to the mapped note:

```
---
**NbLM Update — 2026-04-19**
*Q: What are the key momentum signals across sources?*
- 12-1 month lookback outperforms shorter windows
- Top decile rebalancing reduces turnover vs weekly
- Sharpe ratio degrades post-2009 for pure momentum
```

---

## Requirements

- Claude Code with `mcp__obsidian__insert` available
- Obsidian vault with at least one NotebookLM-linked pivot note
- `notebooklm` skill (or equivalent) for running `ask` commands
