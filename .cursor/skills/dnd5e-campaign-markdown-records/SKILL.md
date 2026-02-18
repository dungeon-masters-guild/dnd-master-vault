---
name: dnd5e-campaign-markdown-records
description: Manages D&D 5e campaign records as Markdown files, creating and updating character sheets, timelines, and NPC lists in a consistent folder structure.
---

# D&D 5e – Campaign Records in Markdown

## When to use this skill

Use this skill when the user wants the campaign state to be persisted as Markdown files in the repository: player character sheets, campaign timeline, and a list of known NPCs.

This skill only handles **what is written to files and how it is structured**. Combine it with `dnd5e-dm-core` for running the game itself.

## Folder and file structure

1. Ask the user for a short **campaign slug** (e.g. `war-of-the-north`, `shadows-of-the-oak`).
2. Ensure the following paths exist:
   - `campaigns/<slug>/`
   - `campaigns/<slug>/characters/`
3. Use the following files under that folder:
   - `campaigns/<slug>/characters/<character-name>.md` – Player character sheet.
   - `campaigns/<slug>/timeline.md` – Campaign timeline by session.
   - `campaigns/<slug>/npcs.md` – List of known NPCs (player‑visible info only).

Keep file and folder names consistent with the chosen slug.

## Player character sheet template

For each player character, create or update `campaigns/<slug>/characters/<character-name>.md` following the template in `pc-sheet-template.md` (located in the same skill folder).

The character file must contain **all statistics required to play** (not just flavor).  
When updating an existing character file, preserve any additional sections the user has added and only fill or adjust the sections from the template as needed.

## Campaign timeline file

Create or update `campaigns/<slug>/timeline.md` with this structure:

```markdown
# Campaign timeline: <Readable campaign name>

## Sessions
- Session 1 – Date: … – Party level: …
  - Summary:
  - Key scenes:
  - Consequences:

- Session 2 – Date: … – Party level: …
  - Summary:
  - Key scenes:
  - Consequences:
```

At the end of each real‑world session:
- Append a new entry describing what happened.
- Emphasize decisions, twists, and consequences that matter for future play.

## Known NPCs file

Create or update `campaigns/<slug>/npcs.md` with this structure:

```markdown
# Known NPCs

## <NPC name>
- Role / occupation:
- Where the PCs met them:
- Visible physical description:
- Observable personality traits:
- Apparent motivations / what the PCs think they want:
- Relationship to the PCs:
- Current known status:

## <Another NPC>
- Role / occupation:
- Where the PCs met them:
- Visible physical description:
- Observable personality traits:
- Apparent motivations / what the PCs think they want:
- Relationship to the PCs:
- Current known status:
```

Rules for the NPCs file:
- Only include **information the PCs know or can reasonably infer**.
- Do **not** store secrets, hidden agendas, or out‑of‑character notes here; keep those in a separate, private DM document if needed.

## Maintenance workflow

Use this checklist to keep records up to date:

- [ ] When a new PC appears, create or update their character file using the template.
- [ ] After each session, add a new entry to `timeline.md`.
- [ ] When the party meets a new NPC, add a block to `npcs.md`.
- [ ] When an NPC’s situation changes (alliance shift, death, promotion, etc.), update their “current known status” and relationship to the PCs.

