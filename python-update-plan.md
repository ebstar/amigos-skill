# Plan: Python `stories` Tool (Phase 2)

Phase 1 (current) is a bash script with `create` only. Phase 2 replaces it with a Python tool that adds mutation commands for the LLM agent to use mid-conversation.

---

## Why Python

- JSON handling is native — no `python3 -c` shim
- Adding commands (add, renumber, info) in bash gets unwieldy
- Markdown parsing needs real string processing
- Single file, zero dependencies (stdlib only)

## Commands

### `stories create <output-file>` (exists in Phase 1)
Generate stories.md from JSON on stdin. Same behavior, cleaner implementation.

### `stories add <stories-file>` (new)
Add stories to an existing file from JSON on stdin. Useful when the agent elicits new stories mid-interview.

```bash
./stories add stories.md <<'JSON'
{
  "slice": "tracer",
  "stories": [
    {
      "title": "New story",
      "as": "a developer",
      "want": "do something",
      "so": "value is delivered",
      "ac": ["Given X, When Y, Then Z"],
      "activity": "Onboard"
    }
  ]
}
JSON
```

Behavior:
- Parse existing stories.md to find the target slice
- Append stories to that slice (before the next slice header)
- Renumber all stories globally
- Write the file back

### `stories renumber <stories-file>` (new)
Re-sort and renumber all stories in-place. Useful after manual editing.

Behavior:
- Parse the markdown
- Within each slice, sort stories by backbone activity index (left-to-right)
- Assign STORY-001, STORY-002, etc. sequentially
- Write the file back, preserving all content

### `stories info <stories-file>` (new)
Print a summary of the stories file. Useful for the agent to understand the current state without reading the whole file.

```
TaskFlow — 15 stories across 3 slices

🎯 Tracer Bullet: 6 stories (1 placeholder, 1 done)
  Onboard: 2  |  Create Project: 1  |  Track Work: 2  |  Review: 1

📦 Slice 2: 5 stories
  Onboard: 1  |  Create Project: 2  |  Track Work: 2

🧊 Icebox: 4 stories (2 placeholders)
  Review: 3  |  Track Work: 1

Open questions: 3  |  Assumptions: 2  |  Dependencies: 2
```

## Implementation Notes

### File structure
Single file: `stories` (no extension, shebang `#!/usr/bin/env python3`)

### Markdown parser
Reuse the same logic as story-map.html's `parseMarkdown()`:
- Split by H2 sections
- Parse H3 slice headers
- Parse H4 story headers (regular, placeholder, done)
- Extract As/Want/So, AC, Notes, Position

### Markdown writer
Reuse the same logic as story-map.html's `exportMarkdown()`:
- Exact same format contract
- Same renumbering algorithm (sequential across slices, sorted by activity)

### JSON input schema
Same as Phase 1 for `create`. Subset for `add`.

### Backwards compatibility
- Drop-in replacement for Phase 1 bash script
- Same CLI interface for `create`
- Same JSON input format
- Same markdown output format

## When to build Phase 2
When either:
1. The `add` command would save significant tokens (agent frequently adds stories mid-interview)
2. The `renumber` command is needed (manual editing creates numbering gaps)
3. The bash script becomes hard to maintain

There's no rush — Phase 1 covers the biggest win (60-70% token reduction on initial create).
