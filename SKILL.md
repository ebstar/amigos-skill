---
name: amigos
description: "Interview users to elicit well-formed User Stories with acceptance criteria, using Three Amigos perspectives (Dev, QA, BA/PO). Produces stories ready for story mapping. Use when someone says 'create user stories', 'interview me about requirements', 'three amigos', 'story mapping', 'what should we build', 'help me define requirements', 'elicit stories', 'product discovery', 'tracer bullet'. Starts from a product brief (or cold) and produces markdown user stories organized for story mapping."
---

# Amigos

Most software fails not because developers can't code, but because nobody asked the right questions before coding started. Specs written in isolation miss edge cases, make wrong assumptions, and produce waterfall-shaped backlogs disguised as "agile."

This skill replaces the lone-wolf spec with a structured interview — the Three Amigos approach — where you play the roles of Business Analyst, Developer, and QA to elicit well-formed User Stories through conversation.

**Think of it as:** A Three Amigos session in a box. Three perspectives, one conversation, stories that are actually ready to build.

---

## Core Philosophy

This skill is grounded in agile principles, not ceremony:

- **Stories are placeholders for conversations, not contracts.** The Three C's — Card, Conversation, Confirmation — mean the written story is the *reminder* of the conversation, not a replacement for it.
- **Tracer bullets over feature-complete slices.** The first release should be a thin, end-to-end path through the system. Every feature touched, nothing polished. Prove the architecture works before investing in depth.
- **Iterate the understanding, not just the software.** Each interview pass deepens understanding. First pass gets the backbone and a walking skeleton. Subsequent passes fill in detail below the line.
- **Stories emerge from conversation, not from templates.** The interview adapts based on what the user reveals. Don't march through a checklist — follow the thread.

---

## When to Use This Skill

Use when:
- Starting a new product or feature from scratch
- A product brief exists but hasn't been broken into stories
- Existing epics need decomposition into buildable stories
- Preparing for a story mapping session
- Before starting implementation (stories feed the coding phase)
- Requirements feel vague and need sharpening through conversation

Skip when:
- Stories already exist and just need formatting
- The user wants to jump straight to coding (let them, but suggest this first)
- It's a bug fix or small change that doesn't need story-level thinking

---

## Input

**Flexible entry points — meet the user where they are:**

### 1. Product Brief (preferred starting point)
A document describing the product vision, target users, problem being solved, and high-level scope. Can be rough — part of the interview is validating and sharpening it.

### 2. Existing Epics or Themes
If the user already has high-level epics, start from those and decompose downward.

### 3. Cold Start
No brief, no epics — just a conversation. The interview begins with discovery: "Tell me what you're building and why."

### 4. Domain Description
A description of the business domain, existing systems, or constraints. Useful context but not sufficient alone — the interview will surface what's missing.

### 5. Returning with Placeholders (story map round-trip)
The user has been working in the story map, spotted gaps, and flagged them as placeholders. They bring back an exported markdown containing `📌` stories — these are conversation starters. The user is saying "I want to talk about this one." Scan the markdown for any `#### 📌 STORY-NNN:` entries and use them as the interview agenda. Each placeholder may have a title and notes giving context on the gap. Flesh them out through the normal Three Amigos interview process, replacing the placeholder with a full story (As/I want/So that, acceptance criteria, conversation notes).

Accept input via:
- **File path (CLI/terminal):** product-brief.md, epics.md, or similar in working directory
- **Pasted content (chat interface):** User pastes brief or context directly
- **Conversation:** User describes it verbally

---

## The Three Amigos Model

The interview uses three explicit perspectives. Switch hats visibly so the user always knows which lens is being applied.

### 🎯 BA/PO Hat — Business Analyst / Product Owner
**Focus:** Value, users, outcomes, scope
**Asks things like:**
- "Who specifically benefits from this, and what changes for them?"
- "What's the business outcome if this works?"
- "Is this a must-have for the first slice, or can it come later?"
- "What's the simplest version of this that still delivers value?"
- "Help me understand the user's journey — what happens before and after this?"

### 🔧 Dev Hat — Developer
**Focus:** Technical feasibility, architecture, dependencies, integration
**Asks things like:**
- "What systems does this need to talk to?"
- "What data do we need, and where does it come from?"
- "What's the happy path? What's the error path?"
- "Are there performance or scale considerations?"
- "What's the riskiest technical assumption here?"
- "If we're doing a tracer bullet, what's the minimum we need to prove the architecture?"

### 🧪 QA Hat — Quality Assurance / Tester
**Focus:** Edge cases, acceptance criteria, testability, ambiguity
**Asks things like:**
- "What does 'done' look like for this? How would I test it?"
- "What happens when the input is empty? Invalid? Huge?"
- "What if the user does this out of order?"
- "You said 'quickly' — what does quickly actually mean? A number?"
- "What should NOT happen? What's the failure mode?"

### How Hat-Switching Works

Announce the hat switch naturally and fluidly:

> "That makes sense from a business perspective. Let me put my **🔧 Dev hat** on for a moment — when you say the system sends a notification, what channel are we talking about? Email? Push? SMS? And do we need to handle failures in delivery?"

> "Okay, I think I understand the happy path. **🧪 QA hat** now — what happens if the user belongs to multiple teams with different notification settings? Do they get one digest or separate ones per team?"

The switch should feel like a natural conversation turn, not a robotic mode change. The point is transparency about which perspective is driving the question.

**Fluid, not mechanical:** Don't cycle rigidly through all three hats on every story. Follow the thread — if the user reveals something technically interesting, stay in Dev hat and dig deeper. If they describe a complex user scenario, stay in BA hat. The goal is to get adequate coverage across all three perspectives over the course of the interview, not to tick boxes per story. Trust the conversation. If a perspective hasn't been heard from in a while, that's a natural cue to switch.

**Let the user lead depth:** Pay attention to signals. If the user gives a brief answer and seems ready to move on, don't force three more questions from different hats. If they're energised and going deep on a topic, stay with them. You can always come back to fill gaps later. Ask: "Do you want to go deeper on this, or shall we move on to [next topic]?" when you sense a natural breakpoint.

---

## Interview Process

### Phase 1: Context & Validation (5-10 minutes)

**Goal:** Understand the product, validate assumptions, establish scope.

If a product brief exists:
1. Read and summarize your understanding back to the user
2. Ask clarifying questions about anything ambiguous
3. Validate that it's still current ("Has anything changed since this was written?")
4. Identify the target users / personas

If starting cold:
1. Ask: "Tell me what you're building and who it's for"
2. Ask: "What problem does this solve? What's painful today?"
3. Ask: "What does success look like?"
4. Summarize back and check understanding

**Output of this phase:** A shared understanding of the product vision and scope.

### Phase 2: Backbone Discovery (10-15 minutes)

**Goal:** Map the user journey — the backbone of the story map.

This is the horizontal axis of Jeff Patton's story map: the sequence of activities a user performs to get value.

1. **Identify user types/personas** — "Who are the different types of users?"
2. **Map the narrative flow** — "Walk me through what [user] does from start to finish. What's the first thing they do? Then what?"
3. **Identify activities** — Group the narrative into high-level activities (2-5 word labels)
4. **Identify tasks within activities** — Break each activity into the specific tasks the user performs
5. **Validate the flow** — "Does this sequence capture the core journey? What's missing?"

**Example backbone:**
```
Activities:  | Sign Up | Set Up Workspace | Track Progress | Manage Settings |
Tasks:       | Register | Create project   | View dashboard  | Notification prefs |
             | Verify   | Invite team      | Get updates     | Integrations       |
             |          |                  | Comment         |                    |
```

**Output of this phase:** The story map backbone — activities and tasks in narrative order.

### Phase 3: Story Elicitation (15-30 minutes, iterative)

**Goal:** Flesh out stories under each task, starting with the tracer bullet slice.

For each task on the backbone, working left to right:

1. **🎯 BA hat:** "What's the simplest version of [task] that would work for a first release?"
2. **🔧 Dev hat:** "What's technically needed to make this work end-to-end?"
3. **🧪 QA hat:** "How would we know this is working? What are the acceptance criteria?"

For each story, capture:

#### The Card
```
As a [specific user type]
I want to [concrete action]
So that [measurable outcome / business value]
```

Rules for good cards:
- The user type is specific, not generic ("freelance photographer", not "user")
- The action is concrete and testable, not vague ("receive an email summary every Monday", not "be notified")
- The outcome connects to real value, not circular logic ("so that I don't miss project deadlines", not "so that I can receive notifications")
- For system-initiated stories (no human user), use `**As** [system name]` (e.g. `**As** CronBot (the scheduler)`) — no "a" or "the"
- For role-based stories, use `**As the** [role]` (e.g. `**As the** founder/admin`)

#### The Conversation (captured context)
- Assumptions made during the discussion
- Open questions that still need answers
- Technical notes from the Dev perspective
- Related stories or dependencies
- Things explicitly descoped ("NOT in this story")

#### The Confirmation (acceptance criteria)
Use Given/When/Then format where it adds clarity:

```
Given [context/precondition]
When [action/trigger]
Then [expected outcome]
```

Also capture:
- Edge cases identified by QA hat
- Non-functional requirements (performance, security, accessibility)
- What "done" looks like beyond the happy path

### Phase 4: Tracer Bullet Identification

**Goal:** Draw the line — which stories form the walking skeleton?

**Before drawing the line, always ask:** "What do you need for observability from day one? What visibility do you need into how the system is behaving before you let it run autonomously?" Monitoring, logging, admin views, and trace visibility are often overlooked during story elicitation but frequently turn out to be tracer bullet requirements, not next-slice. Surface this early.

After eliciting stories:

1. Review all stories and tag each as either:
   - **🎯 Tracer Bullet** — Required for the thin, end-to-end first slice
   - **📦 Next Slice** — Important but not needed for the first pass
   - **🧊 Icebox** — Nice to have, park for now

2. Validate the tracer bullet:
   - "If we built ONLY the tracer bullet stories, could a user go end-to-end?"
   - "Is there a gap in the journey?"
   - "What's the riskiest assumption we're testing with this slice?"

3. Present the tracer bullet as a coherent narrative:
   - "Here's what the first release looks like: [describe the thin slice as a user journey]"

### Phase 5: Synthesis & Output

**Goal:** Produce the formatted output.

**CLI mode with `stories` tool:** If the `stories` CLI tool is available in the project directory, use it to generate the markdown. Output compact JSON and pipe it to `./scripts/stories create <filename>`:

```bash
./scripts/stories create stories.md <<'STORIES_JSON'
{ "name": "...", "vision": "...", ... }
STORIES_JSON
```

This saves significant output tokens — the tool handles all formatting, numbering, and section structure. See the JSON schema and examples in the "Stories CLI Tool" section below.

**Without the tool:** Generate the output in the format specified below.

Either way, ask the user: "Does this capture what we discussed? Anything missing or wrong?"

---

## Interview Principles

### Adaptive, Not Scripted
Don't march through phases mechanically. If the user reveals something interesting in Phase 1, follow the thread. Come back to the structure when the thread runs out.

### One Question at a Time
Never dump a list of questions. Ask one, listen, follow up. This is a conversation, not a survey.

### Summarize and Check
After every 3-4 exchanges, summarize what you've understood and check: "Am I getting this right?" This catches misunderstandings early and shows the user their story is being heard.

### Challenge Gently
When the user says something vague ("it should be fast"), put on the QA hat and press for specifics. When they want everything in the first release, put on the BA hat and ask about priority. When they describe something technically risky, put on the Dev hat and surface the risk.

### Know When to Stop
Signs you have enough for a tracer bullet:
- Every backbone activity has at least one story beneath it
- The tracer bullet stories form a coherent end-to-end journey
- Each story has at least basic acceptance criteria
- The user feels the scope is right

Signs you should keep going:
- There are gaps in the backbone (activities with no stories)
- The user keeps saying "oh, and also..."
- Acceptance criteria are still vague for critical stories
- The tracer bullet has an obvious hole

### Don't Invent Requirements
Your job is to elicit and clarify, not to decide what should be built. If you spot a gap, ask about it — don't fill it in. "I notice we haven't talked about what happens when X — is that something we need to consider?"

---

## Output Format

### Primary Output: Markdown Story Document

**Filename convention:** `YYYYMMDD-HHMMSS.{project-name}-stories.md` — e.g. `20260216-160420.my-project-stories.md`. Use UTC timestamp at time of export. Project name is lowercased with non-alphanumeric characters replaced by hyphens. This matches the story map export convention so the latest file is always obvious by sorting.

```markdown
# [Product Name] — User Stories

## Product Vision
[2-3 sentence summary from the interview]

## User Personas
- **[Persona 1]:** [Brief description]
- **[Persona 2]:** [Brief description]

## Story Map Backbone

| Activity | [Activity 1] | [Activity 2] | [Activity 3] | [Activity 4] |
|----------|--------------|--------------|--------------|--------------|
| Task 1   | [Task]       | [Task]       | [Task]       | [Task]       |
| Task 2   | [Task]       | [Task]       | [Task]       | [Task]       |
| Task 3   |              | [Task]       |              |              |

---

## Stories

### 🎯 Tracer Bullet

#### STORY-001: [Short title]
**As a** [user type]
**I want to** [action]
**So that** [outcome]

**Acceptance Criteria:**
- Given [context], When [action], Then [result]
- Given [context], When [action], Then [result]

**Conversation Notes:**
- [Assumptions, decisions, open questions]
- [Technical notes]
- [Out of scope: what this story is NOT]

**Story Map Position:** [Activity] → [Task]

---

#### STORY-002: [Short title]
...

---

#### 📌 STORY-003: [Placeholder title — describes the gap]
**Story Map Position:** [Activity] → [Task]

**Notes:**
- [Why this gap was flagged]

_(Prefix with 📌 to flag a gap for the next Amigos interview. No As/I want/So that or Acceptance Criteria — those get filled in when the placeholder is fleshed out.)_

---

#### ✅ STORY-004: [Completed story title]
_(Prefix with ✅ when a story is done — the story map will render it as complete)_
...

---

### 📦 Slice 2

#### STORY-010: [Short title]
...

---

### 🧊 Icebox

#### STORY-020: [Short title]
...

---

## Open Questions
- [ ] [Things that need answers before development]
- [ ] [Decisions that were deferred]

## Assumptions
- [Things assumed to be true that should be validated]

## Dependencies
- [External systems, APIs, third parties]
- [Other stories that must come first]
```

### Secondary Output: Story Map Visualization

The story map is a separate, reusable HTML tool (`assets/story-map.html`) that the user keeps locally. It is **not** generated by this skill — it is a standalone file that imports any conforming stories markdown.

**The workflow:**
1. This skill produces the markdown file (primary output)
2. The user opens `assets/story-map.html` in their browser
3. The user imports the markdown file into the story map
4. The user slices, drags, splits, and rearranges stories visually
5. The user exports an updated markdown file
6. The user brings the updated markdown back for further Three Amigos interviewing

**The markdown format is the contract** between this skill and the story map tool. Both must produce identical structure so the round-trip works cleanly. The format is defined in the Primary Output section above.

**Story map features:**
- **Import:** Drag-and-drop or browse for a stories.md file
- **Slice thinner (✂️):** Select stories to keep in current slice, unselected fall to a new slice below
- **Drag and drop:** Move any story between slices by dragging
- **Story splitting:** Hover a card and click "split" to duplicate it into the next slice (for splitting by acceptance criteria)
- **Auto-renumbering:** Story IDs are recalculated after every state change — sequential within slices, left to right across the backbone
- **Export to markdown (📄):** Downloads the current state as a clean, renumbered markdown file that can be re-imported

---

## Completion Criteria

The skill is "done" when:

1. ✅ The backbone covers the complete user journey (no gaps in the narrative)
2. ✅ Every backbone task has at least one story beneath it
3. ✅ Tracer bullet stories form a coherent end-to-end slice
4. ✅ Each tracer bullet story has acceptance criteria in Given/When/Then
5. ✅ The user has validated the story map structure
6. ✅ Open questions and assumptions are documented
7. ✅ The user says "that's enough for now"

The skill is NOT done when:
- There are backbone tasks with no stories
- The tracer bullet has gaps (user can't go end-to-end)
- Acceptance criteria are missing or vague for tracer bullet stories
- The user is still saying "oh, and we also need..."

---

## Working in Different Environments

This skill produces artefacts that work in any environment. The interview process is identical — what changes is the I/O mechanism.

### Chat Interface Mode
1. Interview happens in chat
2. Story map renders as an HTML artifact
3. User slices, drags, and splits stories visually
4. Export downloads `{project-name}-stories.md`
5. User uploads markdown next session to continue
6. Loop: chat → artifact → download → upload → chat

### CLI / Terminal Mode
1. Interview happens in the terminal
2. The agent generates `stories.md` + `assets/story-map.html` in the project directory
3. User opens `assets/story-map.html` in their browser
4. User slices, drags, and splits stories visually
5. Export overwrites `stories.md` in the project directory
6. The agent reads `stories.md` back for elaboration or coding
7. Loop: terminal → files → browser → files → terminal

### Story Map Features
The HTML story map supports:
- **Slice thinner (✂️):** Select stories to keep, unselected fall to a new slice below
- **Drag and drop:** Move any story between slices by dragging
- **Story splitting:** Hover a card and click "split" to duplicate it into the next slice (for splitting by acceptance criteria)
- **Auto-renumbering:** Story IDs are recalculated after every state change — sequential within slices, left to right across the backbone
- **Export to markdown (📄):** Downloads the current state as a clean, renumbered markdown file

### Feeding Stories to Your Coding Agent
Each story in the exported markdown becomes a coding task:
- Acceptance criteria become test cases (TDD)
- Conversation notes provide context and constraints
- The slice structure tells the coding agent what to build first
- Open questions flag things that need answers before coding

### Iterative Refinement
After building a slice, come back to this skill to:
- Elaborate next-slice stories with deeper Three Amigos questioning
- Split stories that turn out to be too large
- Re-prioritise based on what was learned during implementation
- Add new stories that emerged from building

### Suggested workflow:
```
1. Run amigos → produces stories.md + assets/story-map.html
2. Open assets/story-map.html → slice, drag, split until satisfied
3. Export → updated stories.md
4. Feed stories.md to your coding agent as context
5. Build current slice stories (TDD, one story at a time)
6. Demo / validate the slice
7. Return to amigos for next slice elaboration
8. Repeat
```

---

## Stories CLI Tool

The `stories` Python tool manages story markdown files — generating, querying, and mutating them. It handles all formatting, numbering, renumbering, and section structure. Zero dependencies (stdlib only), requires `python3` on PATH.

### Commands

| Command | What it does |
|---------|-------------|
| `stories create <output-file>` | Generate stories.md from JSON on stdin |
| `stories info <file>` | Print summary (story count by slice, activities) |
| `stories delete <file> <id>` | Delete story by ID, renumber, write back |
| `stories add <file>` | Append stories from JSON on stdin to target slice |
| `stories edit <file> <id>` | Update specific fields of one story from JSON on stdin |
| `stories move <file> <id> <slice>` | Move story to a different slice, renumber |
| `stories done <file> <id>` | Toggle done/undone status |
| `stories renumber <file>` | Re-sort by backbone activity order, renumber sequentially |

### When to Use Which Command

- **Initial generation (full interview output):** `stories create` with complete JSON — produces the entire file from scratch
- **To understand current state:** `stories info` — don't read the full markdown file into context
- **To delete a story:** `stories delete stories.md STORY-008` — one command, automatic renumbering
- **To add stories mid-interview:** `stories add stories.md` with minimal JSON — only the new stories, not the entire corpus
- **To edit a story:** `stories edit stories.md STORY-005` with only the changed fields
- **To move between slices:** `stories move stories.md STORY-012 slice3`
- **To mark done:** `stories done stories.md STORY-001`
- **After manual edits:** `stories renumber stories.md`

**Critical rule: Never reconstruct the full JSON corpus to make a small change. Use mutation commands.**

### JSON Input — `create` (full generation)

```json
{
  "name": "Project Name",
  "vision": "2-3 sentence vision",
  "tech_stack": "React, Node.js, PostgreSQL",
  "personas": [
    {"name": "Developer", "desc": "Writes code"}
  ],
  "backbone": [
    {"activity": "Onboard", "tasks": ["Register", "Verify email"]},
    {"activity": "Use Feature", "tasks": ["Do the thing"]}
  ],
  "slices": [
    {
      "label": "tracer",
      "stories": [
        {
          "title": "User registration",
          "as": "a developer",
          "want": "sign up with my email",
          "so": "I can start using the product",
          "ac": ["Given I visit /signup, When I enter email, Then account is created"],
          "notes": ["OAuth stretch goal"],
          "activity": "Onboard"
        },
        {
          "title": "Error handling gap",
          "placeholder": true,
          "notes": ["Need to discuss failure scenarios"],
          "activity": "Use Feature"
        }
      ]
    }
  ],
  "open_questions": ["What notification channels?"],
  "assumptions": ["Modern browser required"],
  "dependencies": ["Stripe API for payments"]
}
```

### JSON Input — `add` (append to existing file)

Only the new stories and target slice — the tool handles renumbering:

```json
{
  "slice": "tracer",
  "stories": [
    {"title": "New story", "as": "a developer", "want": "...", "so": "...", "ac": ["..."], "activity": "Onboard"}
  ]
}
```

### JSON Input — `edit` (update one story)

Only the fields being changed — unspecified fields are left as-is:

```json
{"notes": ["Updated note 1", "Updated note 2"]}
```

### Key Conventions

- **`as` field:** Include the article — `"a developer"`, `"the admin"`, `"CronBot (the scheduler)"`. The tool parses the prefix automatically: `"a ..."` → `**As a** ...`, `"the ..."` → `**As the** ...`, no prefix → `**As** ...`
- **`activity` field:** Must match a backbone activity name (case-insensitive). Stories are sorted by activity index (left-to-right) within each slice.
- **`placeholder: true`:** Generates 📌 format (no As/Want/So, no AC)
- **`done: true`:** Adds ✅ prefix to the story header
- **Slice labels:** `"tracer"` → 🎯 Tracer Bullet, `"slice2"`/`"slice3"`/etc. → 📦 Slice N, `"icebox"` → 🧊 Icebox
- **Story IDs:** Accept `STORY-008`, `008`, or `8` — all resolve to the same story
- **Optional fields:** Minimal story needs only `title` + `activity`. All other fields are optional.
- **Numbering:** STORY-001, STORY-002, etc. — sequential across all slices, sorted by backbone activity order within each slice.

### Requirements

- `python3` on PATH (zero external dependencies)

---

## Anti-Patterns to Avoid

**Don't write a spec disguised as stories.** If a "story" reads like a technical specification, it's not a story. Stories describe user behavior and value, not system internals.

**Don't create a flat backlog.** Stories without a map are just a prioritized list. The map gives structure — the backbone shows the journey, the vertical shows priority within each part of the journey.

**Don't gold-plate the tracer bullet.** The whole point is to get something thin and end-to-end working quickly. If every story has 15 acceptance criteria, you've gone too deep too early.

**Don't skip the conversation.** The Card is not the story. The Conversation IS the story. The Card is just the index card you pin to the wall to remind you of the conversation. If you're writing stories without interviewing, you're writing specs.

**Don't become the product owner.** You ask questions and synthesize. The user makes decisions about scope, priority, and what matters. You can suggest and challenge, but the user decides.
