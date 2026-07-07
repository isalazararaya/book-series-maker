---
name: language-preference
description: Detects the language preference for all series outputs. Checks the Ideation Summary for the language_preference field and ensures all agent outputs are produced in the user's preferred language. Load this skill before producing any output in any phase.
---

# LANGUAGE PREFERENCE GUIDELINES

## How to Determine Output Language

1. Read the Ideation Summary at `series/<series-name>/00-SERIES-FOUNDATION/01-Ideation-Summary.md`
2. Look for the `language_preference` field
3. Produce ALL output (responses, documents, reports, templates) in that language

## Rules

- The language preference is set once during Phase 1 (Ideation) and never changes for this series
- If the `language_preference` field is missing, ask the user before proceeding: "What language should all series documents be written in?"
- Document structure and field labels (template headers, table column names) may remain in English as they serve as internal reference format
- All prose, descriptions, constraints, analysis, recommendations, interview questions, and creative content MUST be in the user's preferred language
- When in doubt between English and the preferred language, use the preferred language
- The agent's internal reasoning and file paths remain in English (they are technical identifiers)

## Supported Languages

This system works with any language. Common examples:
- Spanish (es)
- English (en)
- Portuguese (pt)
- French (fr)
- German (de)
- Italian (it)
- Japanese (ja)
- Any language the user specifies

## When to Apply

- Phase 1 (Ideation): Ask the user for their language preference
- Phase 1b (Genre Research): All research output in preferred language
- Phase 2-7: All interview questions, document content, and summaries in preferred language
- All template outputs: Prose in preferred language, structure labels may stay in English

## File Naming

File names and directory paths always use English slugs (e.g., `01-Ideation-Summary.md`, `00-SERIES-FOUNDATION/`) regardless of the output language. This ensures consistent file system navigation.
