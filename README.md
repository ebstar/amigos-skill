# Amigos

Go from a vague idea to a prioritised backlog and story map with testable acceptance criteria — in one (or more) conversation. Rinse. Repeat.

Amigos is a skill for your agent that runs a Three Amigos session — Business Analyst, Developer, and QA — interviewing you about what you're building and producing user stories ready for story mapping and implementation.

Most products fail not because ~~developers~~ agents can't code, but because the builders intent was not clear. This skill replaces the lone-wolf spec with a structured conversation that surfaces edge cases, challenges assumptions, and produces stories that are ready to build. More importantly it avoids creating huge waterfall style spec files and helps you to iterativly interact with your requirements, incramentally adding humnan taste and style to whatever your agent is building.

![Story map tool showing user stories arranged by activity and slice](assets/storymap-screenshot.png)

## Quick Start

```bash
# 1. Clone into your agent's skills directory
git clone https://github.com/ebstar/amigos-skill.git /path/to/your/skills/amigos

# 2. Start a conversation with your agent

# 3. Run the skill
> /amigos
# or just say: "Help me define requirements for my app"
```

No dependencies. No build step. No API keys. Works with any agent that supports skills.

## What You Get

In about 15 minutes you go from "I have an idea" to:

- A **story map backbone** — the user journey across your product
- **Prioritised user stories** with Given/When/Then acceptance criteria
- A **tracer bullet slice** — the thinnest end-to-end path to prove your architecture
- A **visual story map** you can rearrange in your browser

The agent interviews you wearing three hats:

- **BA/PO** — Who benefits? What's the simplest version that delivers value?
- **Dev** — What systems are involved? What's the riskiest technical assumption?
- **QA** — What does "done" look like? What happens when the input is empty?

## How It Works

```
┌─────────────────┐     stories.md     ┌─────────────────┐
│                  │ ──────────────────→│                  │
│   Amigos Skill   │                    │   Story Map      │
│  (agent chat)    │ ←──────────────── │   (browser)      │
│                  │  updated stories   │                  │
└─────────────────┘                    └─────────────────┘
        │                                       │
        │          stories.md                   │
        └──────────────┬────────────────────────┘
                       ↓
              ┌─────────────────┐
              │  Coding Agent    │
              │ (implementation) │
              └─────────────────┘
```

1. **Interview** — Amigos skill produces `stories.md`
2. **Visualise** — Open `assets/story-map.html`, import `stories.md`, rearrange until the slices feel right
3. **Export** — Download updated markdown
4. **Build** — Feed `stories.md` to your coding agent; acceptance criteria become test cases
5. **Track** — Mark stories done in either the story map or the markdown — the status round-trips
6. **Repeat** — Return to Amigos for next slice elaboration

## Installation

### Option 1: Clone (recommended)

```bash
git clone https://github.com/ebstar/amigos-skill.git /path/to/your/skills/amigos
```

### Option 2: Download

Download the [latest release](https://github.com/ebstar/amigos-skill/releases) and unzip into your agent's skills directory.

### What gets installed

The skill needs `SKILL.md` plus the `scripts/` directory for CLI features. The companion `story-map.html` is a standalone browser tool — see [references/story-map.md](references/story-map.md).

### Verify it works

Start your agent and say "three amigos" or "create user stories". The skill should activate and begin the interview.

## Usage

### Trigger Phrases

The skill activates when you say things like:

- "Create user stories" / "Interview me about requirements"
- "Three amigos" / "Story mapping"
- "What should we build?" / "Help me define requirements"
- "Tracer bullet" / "Product discovery"

### Entry Points

Start from wherever you are:

- **Product brief** — Upload or paste a document describing your product. The agent reads it, summarises its understanding, and starts asking questions.
- **Existing epics** — Already have high-level epics? Start there and decompose downward.
- **Cold start** — No docs at all. The agent asks: "Tell me what you're building and why."

### Output Format

A markdown file structured for story mapping:

```markdown
# [Product Name] — User Stories

## Product Vision
## User Personas
## Story Map Backbone

| Activity | Sign Up | Configure | Use Feature | Manage |
|----------|---------|-----------|-------------|--------|
| Tasks    | ...     | ...       | ...         | ...    |

---

## Stories

### 🎯 Tracer Bullet

#### STORY-001: User registration
**As a** team lead
**I want to** create an account
**So that** I can track my team's progress

**Acceptance Criteria:**
- Given I visit the site, When I sign up with email, Then my account is created

**Conversation Notes:**
- OAuth only for MVP

**Story Map Position:** Sign Up → Register

---

#### ✅ STORY-002: Already completed story
...

### 📦 Slice 2
### 🧊 Icebox
## Open Questions
## Assumptions
## Dependencies
```

Stories prefixed with `✅` are marked as done. This status is preserved through the round-trip — the story map shows them as completed, and exporting writes the `✅` back. Your coding agent can mark a story done by adding the `✅` prefix to its header line.

### Environments

The interview works identically in both environments. What changes is the I/O:

- **Chat interface** — Interview in chat. Stories download as markdown. Open `assets/story-map.html` in your browser to visualise.
- **CLI / terminal** — Interview in terminal. The agent writes `stories.md` to your project directory. Acceptance criteria feed directly into TDD.

## The Interview

Five phases, adapted fluidly rather than marched through mechanically:

1. **Context & Validation** — Understand the product, validate assumptions, establish scope
2. **Backbone Discovery** — Map the user journey (the horizontal axis of a Jeff Patton story map)
3. **Story Elicitation** — Flesh out stories under each task, starting with the tracer bullet
4. **Tracer Bullet Identification** — Draw the line: which stories form the walking skeleton?
5. **Synthesis & Output** — Produce the formatted markdown

One question at a time. Summarise-and-check every few exchanges. Challenge gently when things are vague. Never invent requirements — your product, your decisions.

## Philosophy

- **Stories are placeholders for conversations, not contracts.** The written story is the reminder, not a replacement.
- **Tracer bullets over feature-complete slices.** First release = thin, end-to-end path. Prove the architecture before investing in depth.
- **Stories emerge from conversation, not templates.** The interview adapts based on what you reveal.

## Repo Structure

```
amigos-skill/
├── README.md            ← you are here
├── SKILL.md             ← the skill (what the agent reads)
├── LICENSE
├── scripts/
│   └── stories          ← CLI tool for story markdown management
├── assets/
│   └── story-map.html   ← standalone visual story mapping tool
└── references/
    └── story-map.md     ← story map documentation
```

## Licence

MIT
