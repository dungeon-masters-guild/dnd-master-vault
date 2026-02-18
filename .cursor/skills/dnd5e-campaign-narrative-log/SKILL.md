---
name: dnd5e-campaign-narrative-log
description: Writes and maintains a novel-style narrative log of a D&D 5e campaign in Markdown, based on what happens in play and existing records.
---

# D&D 5e – Novel-Style Narrative Log

## When to use this skill

Use this skill when the user wants the campaign to be recorded as a **story-like narrative** (novel style) in addition to mechanical records and timelines.

Combine it with:
- `dnd5e-dm-core` – for running the actual sessions.
- `dnd5e-campaign-markdown-records` – for character sheets, timeline, and known NPCs.

## File and naming

1. Ask for, or reuse, the campaign **slug** (e.g. `war-of-the-north`, `shadows-of-the-oak`).
2. Ensure the folder `campaigns/<slug>/` exists.
3. Use a single narrative file:
   - `campaigns/<slug>/story-log.md`

This file is intended to be **player‑visible** and safe to share. Do **not** include out‑of‑character secrets or hidden information that the PCs do not know.

## Tone and point of view

- Write in a **novel‑like prose style**, focusing on atmosphere, emotions, and key actions.
- Default to **third person** from the party’s perspective (e.g. “The party enters…”, “Edran feels…”).
- Keep tense consistent within a campaign (recommended: **past tense**).
- Avoid meta‑game notation (no raw dice rolls or stat blocks) unless the user explicitly requests it.

## Structure of `story-log.md`

Append content in chronological order, but structure the text like a **novel**, not as “Session X” entries.

Use a lightweight structure like:

```markdown
# <Readable campaign title>

## <Evocative title>
<Several paragraphs of narrative describing a coherent sequence of events.>

## <Next evocative title>
<Several paragraphs continuing the story, referencing past events when relevant.>
```

Guidelines:
- Do **not** use the word “chapter” in headings; just pick evocative titles.
- Each section should feel like a short chapter in a novel, not a bullet list.
- Highlight:
  - Important choices made by the PCs.
  - Emotional beats, discoveries, and turning points.
  - How the world and NPCs react to the party.

## Workflow for updating the narrative

When asked to update or create the narrative log:

1. **Identify the campaign**
   - Determine the campaign slug and readable title.
   - If the file does not exist, create `story-log.md` with a `# <Title>` header.

2. **Gather facts**
   - Use the existing `timeline.md`, character sheets, and NPCs file to understand:
     - Which events need to be narrated next.
     - Key scenes, choices, and consequences.

3. **Write narrative sections**
   - For each new story segment:
     - Add a `## <Evocative title>` heading (without the word “chapter”).
     - Write several paragraphs that:
       - Follow the established tone and tense.
       - Are consistent with the recorded facts.
       - Avoid spoilers and DM-only secrets.

4. **Preserve existing text**
   - Never overwrite or heavily rewrite previous narrative sections unless the user explicitly asks for editing.
   - Append new content at the end, keeping the whole file as a continuous story log.

## Examples of user requests

- “Turn the last few sessions into a continuous novel-style narrative in `story-log.md`.”
- “Write a story-style segment for the events around the sacred oak in ‘Shadows of the Sacred Oak’.”
- “Update the campaign’s story log with what happened today, focusing on Edran’s point of view.”

