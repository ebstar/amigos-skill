# Story Map

A standalone HTML tool for visualising and rearranging User Stories produced by the [Amigos](../README.md) skill. No server, no build step, no dependencies — open it in your browser and drop in a markdown file.

## Quick Start

1. Open `assets/story-map.html` in any modern browser
2. Drop your `stories.md` onto the import screen (or click to browse)
3. Your stories appear as cards on a grid: activities across the top, slices down the side
4. Edit visually — slice, drag, split, mark done
5. Click **📄 Export .md** to download the updated markdown
6. Bring the updated file back to the agent for further interviewing or implementation

No file? Click **Load a demo project** on the import screen to explore with sample data.

## Features

### The Grid

The story map renders as a CSS grid. The top row shows your **activity headers** (the backbone from your markdown's `## Story Map Backbone` table) as dark column headers. Below that, a task row shows the tasks for each activity. Stories appear as coloured cards within their activity column, grouped into horizontal slices.

Each card shows the story ID, title, and persona. Click a card to expand it and see the full story (As/I want/So that), acceptance criteria, and conversation notes.

### Slice Thinner ✂️

Click the **✂️ Slice** button in the toolbar to enter slicing mode. The toolbar turns amber and cards become selectable. Click stories you want to **keep** in their current slice — unselected stories fall to a new slice below. Click **✓ Confirm** to apply, or **Cancel** to abort.

This is how you thin out an overly thick tracer bullet or break a large slice into smaller increments.

### Drag and Drop

In normal view mode, hover over a card to reveal the **⠿** grip handle. Drag a card to move it between slices — drop zones appear between slices when dragging. You can promote stories up to the tracer bullet or demote them to the icebox.

### Story Splitting

Hover over a card to reveal the **✂ split** button in the bottom-right corner. Clicking it duplicates the story into the next slice below, adding a `[Split — edit AC for this slice]` note to both copies. This is useful when a story needs to be broken apart by acceptance criteria — keep some criteria in the current slice, move the rest down.

### Mark Done ✅

Hover over a card to reveal the **✅ done** button in the bottom-left corner. Clicking it marks the story as complete — the card fades, the title gets a strikethrough, and a ✅ badge appears next to the story ID. Click **↩ undo** to reverse it.

Done status round-trips through the markdown. When you export, done stories get a `✅` prefix on their header line:

```markdown
#### ✅ STORY-003: User registration
```

This means your coding agent (or any tool editing the markdown) can mark a story as done by adding `✅` before the story ID, and the story map will pick it up on the next import. The stats bar at the bottom tracks the done count.

### Delete Story 🗑

Hover over a card to reveal the **🗑 delete** button. Clicking it asks for confirmation, then permanently removes the story. Remaining stories are renumbered automatically. This is particularly useful after splitting a story — if one half turns out to be unnecessary, just delete it.

### Auto-Renumbering

Story IDs (`STORY-001`, `STORY-002`, etc.) are recalculated after every change — moving, slicing, or splitting. Numbering is sequential within slices, reading left to right across the backbone. You never need to manually renumber.

### Import / Re-import

Click **📂 Import** in the toolbar to load a new file (you'll be warned about losing unsaved changes). The parser handles the standard Amigos output format and is forgiving about minor variations.

### Export to Markdown 📄

Click **📄 Export .md** to download the current state as a clean markdown file. The filename is derived from your project name (e.g. `my-project-stories.md`). The exported file preserves everything: vision, personas, backbone, stories with done status, open questions, assumptions, and dependencies.

## Slice Colours

Slices are colour-coded automatically:

| Slice | Colour |
|-------|--------|
| 🎯 Tracer Bullet | Green |
| 📦 Slice 2 | Amber |
| 📦 Slice 3 | Red |
| 📦 Slice 4 | Purple |
| 📦 Slice 5–10 | Rotating palette |
| 🧊 Icebox | Blue (always last) |

## The Markdown Contract

The story map reads and writes a specific markdown structure. This format is the contract between the Amigos skill, the story map, and your coding agent. All three must produce identical structure for the round-trip to work.

### Required sections

- `# [Project Name] — User Stories` — H1 title (the ` — User Stories` suffix is stripped for display)
- `## Story Map Backbone` — A markdown table with activities as column headers and tasks as rows
- `## Stories` — Contains H3 slice headers and H4 story entries

### Optional sections

- `## Product Vision` — Displayed below the title in the map view
- `## Tech Stack` — Preserved through export
- `## User Personas` — Preserved through export
- `## Open Questions` / `## Assumptions` / `## Dependencies` — Preserved through export

### Story format

```markdown
#### STORY-001: Short title
**As a** end user
**I want to** perform an action
**So that** I get value

**Acceptance Criteria:**
- Given context, When action, Then result

**Conversation Notes:**
- Technical note or assumption

**Story Map Position:** Activity Name → Task Name
```

The `**As**` line supports variants: `**As a**`, `**As the**`, or `**As**` (no article) for system stories.

The `**Story Map Position**` field places the card in the correct activity column. The activity name must match a backbone column header. The optional `→ Task Name` part is preserved but not used for placement.

Done stories use the `✅` prefix: `#### ✅ STORY-001: Title`

### Slice headers

```markdown
### 🎯 Tracer Bullet
### 📦 Slice 2
### 🧊 Icebox
```

The emoji prefix determines the slice colour. Additional slices beyond the palette get auto-assigned colours.

## Technical Details

The tool is a single self-contained HTML file (~1000 lines). It uses vanilla JavaScript with no framework or build tooling. Styles use DM Sans from Google Fonts (falls back to system fonts if offline). All state is held in memory — there's no localStorage or server communication. The grid uses CSS Grid with `minmax()` columns that adapt to the number of activities.

## Requirements

A modern browser. That's it.

## Licence

MIT
