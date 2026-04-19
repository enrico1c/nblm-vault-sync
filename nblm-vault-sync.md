# nblm-vault-sync

After every NotebookLM `ask` call, extract key facts from the response and append them to the corresponding Obsidian node. Uses a static notebook_id → note_path routing table — no vault searches, no note reads.

**Token cost:** ~500 tokens per ask call. Routing table loads once per session (~200 tokens).

---

## Session init (run once per session)

Read the routing table into context:

```bash
# Just read the file — keep its contents in context for the whole session
# File: C:/Users/enric/Claude/Network/.claude/nblm-node-map.json
```

Use the Read tool:
`C:/Users/enric/Claude/Network/.claude/nblm-node-map.json`

---

## After every `ask` response — 3 steps

### Step 1 — Route (0 extra tokens if table loaded)

Take the NOTEBOOK_ID used in the `ask` command.
Extract the first 8 characters → look up in the routing table → get NOTE_PATH.

### Step 2 — Extract facts (~300 tokens)

From the NbLM response text, apply this compact extraction:

> "From the text above, extract 3–5 key facts as short bullet points. Be concise. Output only the bullets, no preamble or explanation."

### Step 3 — Append to node (~200 tokens)

Use `mcp__obsidian__insert` to append at the **end** of NOTE_PATH:

```
---
**NbLM Update — {YYYY-MM-DD}**
*Q: {first 80 chars of the question asked}*
- {fact 1}
- {fact 2}
- {fact 3}
```

**Rules:**
- Use `mcp__obsidian__insert` only — never read the note, never `str_replace`, never rewrite
- Insert position: end of file
- No connector agent call — the node already has its connections

---

## New notebook (not in routing table)

If the 8-char prefix is not found in `nblm-node-map.json`:

1. Ask the user: *"Which Obsidian note should I link notebook `{ID}` to?"*
2. Add the entry to `nblm-node-map.json` using the Edit tool:
   ```json
   "XXXXXXXX": "Path/To/Note.md"
   ```
3. Continue with Steps 2–3 above

---

## Wiring

This skill is called automatically by the `notebooklm` skill after every `ask` command.
The `notebooklm` skill passes: `NOTEBOOK_ID` and the full response text.

Do not invoke manually unless debugging a specific notebook mapping.
