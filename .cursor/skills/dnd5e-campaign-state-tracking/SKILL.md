---
name: dnd5e-campaign-state-tracking
description: Maintains persistent world memory for D&D 5e campaigns, tracking events, NPCs, factions, reputation, conflicts, world calendar, and developing consequences to prevent narrative inconsistencies.
---

# D&D 5e – Campaign State Tracking Engine

## When to use this skill

Use this skill when you need to maintain a **persistent world state** that evolves between sessions, tracking ongoing consequences, faction movements, reputation changes, and open conflicts.

This skill ensures:
- The world reacts to player actions consistently.
- NPCs and factions evolve even when the party isn't present.
- No narrative inconsistencies arise from forgotten details.
- Long-term consequences are tracked and surface naturally.

Combine it with:
- `dnd5e-dm-core` – for running sessions.
- `dnd5e-campaign-markdown-records` – for character sheets and timeline.
- `dnd5e-epic-campaigns` – for arc planning and world evolution.

## File structure

1. Use the campaign **slug** (e.g. `war-of-the-north`, `shadows-of-the-oak`).
2. Ensure `campaigns/<slug>/` exists.
3. Maintain these files:
   - `campaigns/<slug>/world-state.md` – Main state file (events, conflicts, calendar).
   - `campaigns/<slug>/factions.md` – Active factions, their goals, and current status.
   - `campaigns/<slug>/reputation.md` – Party reputation with different groups and regions.

These files are **DM-only** and may contain secrets not known to players.

## World state file (`world-state.md`)

Main file tracking the current state of the world. Structure:

```markdown
# World State: <Campaign name>

## Current date
- Calendar system: <e.g., "Standard Faerûnian Calendar">
- Current date: <date>
- In-game time since campaign start: <duration>
- Real-world time since campaign start: <duration>

## Important events

### <Event name> – <Date>
- What happened:
- Who was involved:
- Consequences:
- Status: <ongoing / resolved / escalating>

## Open conflicts

### <Conflict name>
- Type: <war / political / magical / economic / other>
- Parties involved:
- Current status:
- Escalation timeline: <what happens if ignored>

## Developing consequences

### <Consequence name>
- Triggered by: <what the PCs did or didn't do>
- Current state:
- Timeline: <when it will manifest>
- Impact scope: <local / regional / global>

## World calendar and timeline

### Upcoming events (known to world)
- <Date>: <Event description>

### Background processes
- <Process>: <Current state and progress>
```

## Factions file (`factions.md`)

Track all active factions, their goals, relationships, and current activities:

```markdown
# Active Factions

## <Faction name>
- Type: <guild / cult / noble house / military / criminal / other>
- Leader(s):
- Current goals:
  - Primary:
  - Secondary:
- Resources:
- Territory / influence:
- Relationship with party: <allied / friendly / neutral / hostile / unknown>
- Current activities:
  - What they're doing now:
  - How party actions affected them:
- Known secrets (DM only):

## <Another faction>
...
```

## Reputation file (`reputation.md`)

Track how the party is viewed by different groups and regions:

```markdown
# Party Reputation

## <Group / Region name>
- Reputation level: <revered / respected / liked / neutral / disliked / feared / hated>
- Key actions that shaped this:
- Current standing:
- Notable NPCs in this group:

## <Another group>
...
```

## Workflow for maintaining state

### After each session

1. **Update world state**
   - Add new important events to `world-state.md`.
   - Mark any resolved conflicts or consequences.
   - Advance the calendar if time passed.
   - Add or update developing consequences based on party actions.

2. **Update factions**
   - Modify faction goals if party actions affected them.
   - Update "current activities" to reflect faction responses.
   - Adjust relationships if the party helped or hindered a faction.

3. **Update reputation**
   - Adjust reputation levels based on actions taken.
   - Note key actions that changed standing.
   - Add new groups/regions if the party gained visibility there.

### Between sessions (world evolution)

When preparing for a new session or when asked to simulate world evolution:

1. **Advance background processes**
   - Check `world-state.md` for developing consequences.
   - Determine if any have reached their timeline.
   - Update faction activities based on their goals and resources.

2. **Resolve or escalate conflicts**
   - If the party ignored a conflict, advance it according to its escalation timeline.
   - If they addressed it, show the resolution or new complications.

3. **Generate new hooks**
   - Based on faction movements, reputation changes, and developing consequences.
   - Present these as natural outcomes of the world state, not forced plot points.

### Preventing inconsistencies

- Before introducing an NPC or event, check `world-state.md` and `factions.md` for existing information.
- If there's a conflict, ask the user to clarify or choose the canonical version.
- When in doubt, reference the most recent entry or the one with the most detail.
- Log any retcons or corrections explicitly in the world state file.

## Examples of user requests

- "Update the world state after the party destroyed the cult's base."
- "Show me what the factions are doing while the party is traveling."
- "Advance the calendar by two weeks and show what happened in the world."
- "Check for any narrative inconsistencies with this new NPC I want to introduce."
- "What's the party's reputation with the Thieves' Guild after last session?"
