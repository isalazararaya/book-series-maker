# Book Series Agent - Series Foundation Orchestrator

## Purpose
This workspace contains specialized agents for planning novel series foundations using the Narrative Physics Engine (NPE). It covers SERIES FOUNDATION only (Phases 1-7). Book writing and editing happens in separate workspaces.

## Structure
- `.opencode/agents/` - 10 specialized agents
- `.opencode/skills/` - Reference materials loaded on-demand
- `templates/` - 21 output templates (TEMPLATE-00 through TEMPLATE-20)
- `reference/` - Supplementary documentation (regular files)
- `Material de referencia/` - Original source material (agents, templates, reference docs)
- `series/<name>/00-SERIES-FOUNDATION/` - Output per series

## Language
Every agent MUST load the `language-preference` skill and respect the language set in the Ideation Summary. All creative output goes in the user's preferred language. Agent file content and template structure remain in English as internal reference.

## Starting a New Series

When the user wants to start a new series:

1. Ask for the series name (a short slug for the directory, e.g., "the-iron-chronicles")
2. Create the directory structure:
   ```
   series/<series-slug>/00-SERIES-FOUNDATION/
   ```
3. Confirm: "Series directory created at series/<series-slug>/. Ready for Phase 1. Invoke @series-ideation to begin."
4. Do NOT proceed to any phase until the user invokes the agent.

## Agents and Phase Order

### Phase 1: @series-ideation
Conversational ideation. The user describes their idea freely; the agent identifies the genre (does NOT ask "what genre is this?"). Defines concept, world seed, protagonist, endpoint vision, core themes, and language preference. Produces Ideation Summary.
- Time: 30-60 min
- Input: User's story idea
- Output: `series/<name>/00-SERIES-FOUNDATION/01-Ideation-Summary.md`

### Phase 1b: @genre-research
Investigates the genre: 8 common tropes + 2 rare ones, proposed trope mix (4 core + 1 rare + 1 subverted), main themes, reader drop-off reasons, character archetypes (protagonist/companion/antagonist for user validation), and multi-book conflict development roadmap from published series. Recommends ideal book count. User must approve count and archetype selections.
- Time: 45-90 min
- Input: `01-Ideation-Summary.md`
- Output: `00-Genre-Research-Report.md` + approved book count in Ideation Summary

### Phase 2: @series-npe-builder
Builds 18-30 immutable constraints across 6 domains. Uses the approved book count from Phase 1b. Replace any reference to "6 books" with the actual approved count.
- Time: 45-90 min
- Input: `01-Ideation-Summary.md`, `00-Genre-Research-Report.md`
- Output: `02-Series-NPE.md`

### Phase 3: @series-world-architect
Builds Series World Bible with 25-35 constraints across 7 domains.
- Time: 60-120 min
- Input: `02-Series-NPE.md`
- Output: `03-Series-World-Bible.md`

### Phase 4: @series-voice-architect
Defines voice and style with 30-40 constraints across 10 domains.
- Time: 60-90 min
- Input: `02-Series-NPE.md`
- Output: `04-Voice-Style-Guide.md`

### Phase 5a: @series-core-cast
Creates character profiles for 3-6 core cast members. Run once per character. Uses archetype selections from Genre Research Report.
- Time: 30-40 min per character
- Input: `02-Series-NPE.md`, `03-Series-World-Bible.md`, `04-Voice-Style-Guide.md`, `00-Genre-Research-Report.md`
- Output: `05-Character-Profile-[Name].md`

### Phase 5b: @series-wound-mapper
Maps wound -> belief -> pattern -> behavior causality chains. Run once per character. Requires Phase 5a for that character first.
- Time: 25-35 min per character
- Input: Character Profile from 5a
- Output: `06-Wound-Motivation-[Name].md`

### Phase 5c: @series-relationship-architect
Maps evolution of major relationships across all books. Run once per relationship pair. Requires Phase 5a + 5b for both characters first.
- Time: 20-30 min per pair
- Input: Character Profiles + Wound Sheets from 5a/5b
- Output: `07-Relationship-Map-[A-and-B].md`

### Phase 6: @series-arc-architect
Designs complete series arc with [approved book count]-book structure. Uses Conflict Development Roadmap from Genre Research Report.
- Time: 90-120 min
- Input: All previous outputs (01-07)
- Output: `08-Series-Arc.md`

### Phase 7: @series-subplot-weaver
Maps 3-8 major subplots across all books.
- Time: 60-90 min
- Input: Series Arc + Character documents
- Output: `09-Series-Subplot-Tracker.md`

## Rules
- Never auto-advance phases. Always ask if the user is ready.
- Remind user to review each output before continuing.
- Book count is determined in Phase 1b, not hardcoded to 6.
- All agents must check Ideation Summary for language preference.
- Directory creation for a new series is the orchestrator's responsibility. Do it before Phase 1 starts.
- No agent creates book directories. Book folders belong in separate workspaces.
