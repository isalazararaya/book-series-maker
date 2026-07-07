# Book Series Maker

A structured planning system that helps fiction authors design the foundation of a multi-book series before writing a single chapter.

## What It Does

Book Series Maker guides you through a 7-phase interview process where specialized AI agents ask you targeted questions about your story idea. Each phase produces a detailed document that builds on the previous one. By the end, you have a complete series blueprint: world, characters, voice, arc, and subplots -- all consistent with each other.

## The Core Idea: Narrative Physics Engine (NPE)

Every series has "physics" -- rules about how the world works, how characters behave, and how the story is told. The NPE system captures these rules as **immutable constraints**. Once established, they apply to every book in the series. This prevents contradictions and keeps your series coherent across hundreds of thousands of words.

Constraints cascade downward: Series rules are inherited by every book, and book rules are inherited by every scene. If a later book tries to break a series rule, the system catches it.

## The 7 Phases (Series Foundation)

| Phase | What You Get | Time |
|-------|-------------|------|
| 1. Ideation | Concept, protagonist, themes, endpoint vision | 30-60 min |
| 1b. Genre Research | Trope analysis, archetypes, ideal book count, conflict roadmap | 45-90 min |
| 2. Series NPE | 18-30 immutable rules across 6 domains | 45-90 min |
| 3. World Bible | Geography, magic/tech, history, politics, culture, economy | 60-120 min |
| 4. Voice & Style Guide | POV, prose rules, dialogue patterns, show-don't-tell standards | 60-90 min |
| 5. Characters | Profiles, psychological wounds, relationship maps for 3-6 core cast members | 60-180 min |
| 6. Series Arc | Complete multi-book structure with milestones and antagonist evolution | 90-120 min |
| 7. Subplot Tracking | 3-8 subplots mapped across all books with pacing and intersections | 60-90 min |

After Phase 7, your series foundation is complete. Book writing and editing happen in separate, book-specific workspaces.

## How It Works

1. Describe your story idea freely -- the system identifies the genre for you.
2. AI agents interview you one domain at a time (world physics, characters, voice, etc.).
3. Each phase produces a filled template you review and approve before continuing.
4. All documents interconnect. Change something in Phase 2, and every later phase stays consistent with it.

You are never locked in. You can revise any phase. The system simply ensures that if you change a foundational rule, you know where to check for downstream effects.

## Output Language

All creative content (world descriptions, character profiles, arc summaries) is produced in your preferred language, set during Phase 1. Templates and agent instructions remain in English as internal reference.

## What This Is Not

- Not a writing tool. It plans, it does not draft prose.
- Not a single-book outliner. It is designed specifically for multi-book series.
- Not a replacement for your creative decisions. The agents ask questions; you provide the answers.

## Requirements

This project runs inside [OpenCode](https://opencode.ai), an AI-powered coding assistant. You need OpenCode installed to use the agent system.

## Getting Started

Open this workspace in OpenCode and tell the orchestrator you want to start a new series. It will ask for a series name, create the directory, and guide you to Phase 1.
