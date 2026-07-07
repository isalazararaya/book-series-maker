# Series vs Book Constraint Decision Framework

This guide helps you decide which constraints belong at Series level (immutable across all 6 books) versus Book level (specific to one book) versus Scene level (execution detail).

---

## Core Principle: Cascading Specificity

```
SERIES NPE (Broadest, Immutable)
    ↓
BOOK NPE (More Specific, Book-Only)
    ↓
SCENE BRIEF (Most Specific, Execution)
```

**Each level inherits from above and adds specificity.**

---

## The Golden Rule

**Series Level = IMMUTABLE**
- Applies to ALL 6 books
- NEVER changes once established
- Foundational physics of your series

**Book Level = BOOK-SPECIFIC**
- Applies to THIS book only
- Different for each book
- Must respect Series NPE (cannot contradict)

**Scene Level = EXECUTION DETAIL**
- Applies to ONE scene
- Specific implementation
- Must respect both Series and Book NPE

---

## Decision Tree: Where Does This Constraint Go?

### Question 1: Does this apply to ALL 6 books?

**YES → Series NPE**

Examples:
- "Magic requires blood sacrifice" (world physics - all books)
- "POV: Third person limited" (voice - all books)
- "Alex's survivor's guilt drives hyper-vigilance" (character core - all books)
- "70% action, 30% interiority" (voice ratio - all books)

**NO → Continue to Question 2**

---

### Question 2: Does this apply to just THIS book?

**YES → Book NPE**

Examples:
- "Book 1 midpoint: Chapter 17, Chen's betrayal revealed" (structure - Book 1 only)
- "Book 3 antagonist: Director Zhao" (specific to Book 3)
- "Book 2 theme: Institutional loyalty vs. personal truth" (Book 2 specific)
- "Book 5: Alex learns Chen is alive" (plot point - Book 5)

**NO → Continue to Question 3**

---

### Question 3: Is this specific execution detail for ONE scene?

**YES → Scene Brief**

Examples:
- "Ch 17, Sc 2: Alex's hands shake when finding signature" (physical manifestation)
- "Ch 23, Sc 1: Marcus positioned by window, won't look at Alex" (staging)
- "Ch 8, Sc 3: Rain scene, 1,200 words, intimate atmosphere" (scene specs)

---

## Series NPE: What Belongs Here

### Series NPE Contains (6 Domains)

**1. World Physics**
- Magic/technology rules that never change
- Geography (cities don't move)
- Historical events (past is fixed)
- Fundamental world limitations

**2. Cast & Character Dynamics**
- Core character wounds (origins)
- Primary behavioral patterns
- Relationship fundamentals
- Character voice patterns

**3. Tone & Genre Boundaries**
- Genre promise
- Violence/sex limits
- Hope/despair ratio
- Tonal consistency

**4. Mythology Architecture**
- Mystery revelation pattern
- Answer/question ratio
- What can/cannot be explained
- Ultimate truths

**5. Structural Patterns**
- Chapter structure philosophy
- Scene validity requirements
- Pacing principles
- Story beats that repeat

**6. Publishing Reality**
- Word count range per book
- Series length (6 books)
- Age category
- Market positioning

---

### Series NPE Test: The "All 6 Books" Check

**Ask:** If this changes in Book 4, does it break Books 1-3?

**Example:**

**Constraint:** "Magic requires blood sacrifice"

**Test:** If Book 4 has bloodless magic, does it contradict Books 1-3?
- **YES** → Breaks world physics
- **Therefore:** MUST be Series NPE (immutable)

**Constraint:** "Book 1 antagonist is Chen"

**Test:** If Book 4 has different antagonist, does it contradict Books 1-3?
- **NO** → Each book can have different antagonist
- **Therefore:** Book NPE, not Series NPE

---

### Series NPE Examples (Good)

**World Physics:**
```markdown
**Digital Infrastructure Compromise**: 2025 cyber attack compromised digital records. 
Paper archives more trustworthy. Characters prefer analog verification for critical 
information. Digital used for routine only.

Why Series-Level: Affects all 6 books, creates consistent world limitation, generates 
story across series (forces physical infiltration).
```

**Character Dynamics:**
```markdown
**Alex's Hyper-Vigilance Pattern**: Survivor's guilt manifests as constant threat 
scanning. Automatically checks exits, sight lines, positions near walls. Triggered 
by confined spaces and responsibility for others. Pattern softens Books 3+ but never 
fully disappears.

Why Series-Level: Core character pattern across all 6 books, defines who Alex is, 
drives behavior series-wide.
```

**Voice & Style:**
```markdown
**Interiority Ratio**: 70% action/dialogue, 30% internal maximum. Interiority limited 
to: visceral reactions, tactical thoughts (single sentence), triggered sensory memory. 
Verify by counting paragraphs.

Why Series-Level: Voice consistency across 600k words, readers expect same voice Book 1 → Book 6.
```

---

### Series NPE Examples (Bad - Too Specific)

**❌ Wrong:**
"In Book 2, Chapter 14, Alex confronts Marcus in rain scene about trust."

**Why it's wrong:**
- Specific to Book 2 only
- Chapter-level detail
- Belongs in Book 2 NPE or Chapter Outline

**✅ Fix (Series Level):**
"Alex/Marcus relationship: antagonistic Book 1, trust forming Books 2-3, tested Book 4, solid Books 5-6. Major turning point each book."

**Then in Book 2 NPE:**
"Alex/Marcus turning point: Chapter 14, confrontation forces both to choose vulnerability."

---

## Book NPE: What Belongs Here

### Book NPE Contains (7 Domains)

**1. Book Theme & Arc**
- Central question THIS book
- Protagonist journey THIS book
- Thematic exploration THIS book

**2. Book Structure**
- Word count target
- Act breakdown (chapters)
- Major beats placement (specific chapters)
- Pacing THIS book

**3. Character Development (This Book)**
- Growth arc THIS book
- Patterns active/breaking THIS book
- Relationship milestones THIS book

**4. Antagonist & Conflict (This Book)**
- Who opposes THIS book
- Conflict types THIS book
- Stakes THIS book

**5. Mythology Advancement (This Book)**
- What's revealed THIS book
- Clues planted THIS book
- Questions answered THIS book

**6. Subplots (This Book)**
- Which subplots active
- Subplot resolutions THIS book
- Screen time THIS book

**7. Book Conclusion**
- Ending style
- Resolution level
- Series hook to Book X+1

---

### Book NPE Test: The "Just This Book" Check

**Ask:** Does this apply to Book 1 but NOT necessarily Books 2-6?

**Example:**

**Constraint:** "Book 1 midpoint: Chapter 17, Alex discovers Chen's involvement"

**Test:** Does this apply to other books?
- **NO** → Specific to Book 1 structure
- **Therefore:** Book NPE

**Constraint:** "Alex's hyper-vigilance pattern manifests in investigation scenes"

**Test:** Does this apply to other books?
- **YES** → Applies to all books with investigation scenes
- **Therefore:** Series NPE, not Book NPE

---

### Book NPE Examples (Good)

**Book Structure:**
```markdown
**Book 1 Structure**: 90,000 words. Three acts: Act 1 (Ch 1-10, 25k), Act 2 (Ch 11-25, 
50k), Act 3 (Ch 26-33, 25k). Inciting incident Ch 2. Midpoint Ch 17 (Chen reveal). 
All is lost Ch 28. Climax Ch 31-32.

Why Book-Level: Specific to Book 1 structure, other books will have different chapter counts and beat placement.
```

**Character Development:**
```markdown
**Book 1 Alex Arc**: Naive institutional loyalist → Questioning skeptic. Three major 
pattern manifestations: Hyper-vigilance (every investigation), emotional walls (with Marcus), 
premature action (when stressed). No pattern breaks yet - establishment only.

Why Book-Level: Specific to Book 1 arc segment, Books 2+ will show different arc phases.
```

**Mythology:**
```markdown
**Book 1 Reveals**: Chen's involvement (Ch 17). Istanbul wasn't random (Ch 20). 
Conspiracy extends to government (Ch 28). New question raised: Who above Chen? 
Answer/question ratio: Answers 2, raises 3 new questions.

Why Book-Level: Specific to Book 1 mystery progression, Books 2+ reveal different things.
```

---

### Book NPE Examples (Bad - Too Broad or Too Specific)

**❌ Too Broad (Belongs in Series NPE):**
"Character behavior stems from psychological wound."

**Why it's wrong:** Applies to all 6 books, not Book 1 specific.

**✅ Fix:** Move to Series NPE.

---

**❌ Too Specific (Belongs in Scene Brief):**
"Chapter 17, Scene 2: Alex's hands shake, paper crumples, she can't swallow when finding signature."

**Why it's wrong:** Scene execution detail, too specific for Book NPE.

**✅ Fix (Book NPE):**
"Book 1 midpoint: Chapter 17, Alex discovers Chen's signature on authorization. Betrayal shown through physical reaction."

**Then in Scene Brief:**
"Ch 17, Sc 2: Physical manifestation of betrayal - hands shake, paper crumples, can't swallow. NPE reminder: Show don't tell."

---

## Scene Brief: What Belongs Here

### Scene Brief Contains

- Scene header (POV, location, time, characters)
- Scene objectives (primary, secondary)
- Story thread beats (main, character, subplot, theme)
- Scene structure (opening, development, turn, closing)
- NPE constraint reminders (Series + Book relevant to this scene)
- Character guidance (state entering/exiting)
- Sensory & atmospheric details
- Key dialogue (if specific lines needed)
- Transition guidance
- Drafting notes

---

### Scene Brief Test: The "Just This Scene" Check

**Ask:** Does this only matter for this ONE scene?

**YES → Scene Brief**

Examples:
- "Alex positioned near window, won't look at Marcus" (staging)
- "Sensory focus: rain on windows, cold air, wet clothing" (atmosphere)
- "Word count: ~1,200 words" (target)
- "Alex entering: anxious but determined. Exiting: shocked, betrayed, resolved" (states)

---

## Common Mistakes & How to Fix

### Mistake 1: Series Constraint Too Specific

**❌ Wrong (Series NPE):**
"In Book 3, Chapter 22, Alex sleeps without checking room for first time."

**Why it's wrong:**
- Specific to Book 3, Chapter 22
- One scene moment
- Way too detailed for Series level

**✅ Fix:**

**Series NPE:**
"Alex's hyper-vigilance pattern: checks room before sleeping, wakes at sounds. Pattern breaks: Book 3 (first trusts Marcus on watch), Book 4 (deliberately sits with back to door), Book 6 (enters unfamiliar building without scanning)."

**Book 3 NPE:**
"Alex pattern break: Chapter 22, sleeps without checking room, trusts Marcus on watch."

**Scene Brief:**
"Ch 22, Sc 3: Alex too exhausted to scan room. Marcus says 'I've got watch.' Alex makes choice to trust, lies down without checking exits. Fear: will wake to find him gone. Physical: hands still want to check weapon, forces them to stay still."

---

### Mistake 2: Book Constraint Too Broad

**❌ Wrong (Book 1 NPE):**
"Show emotions through physical manifestation, never tell."

**Why it's wrong:**
- Applies to all 6 books
- Fundamental voice rule
- Should be Series NPE

**✅ Fix:**

**Series NPE:**
"Show Don't Tell: Emotions shown through physical signals, never labeled. Forbidden: 'felt afraid.' Required: Physical correlate (hands shake, jaw locks)."

**Book 1 NPE:**
"Book 1 emotional focus: Betrayal (shown through physical shock), institutional faith crumbling (shown through hesitation), survivor's guilt active (shown through hypervigilance)."

---

### Mistake 3: Scene Detail in NPE

**❌ Wrong (Book NPE):**
"Chapter 17, Scene 2 should be approximately 1,200 words with focus on Alex discovering the signature on the authorization form, her hands shaking as she reads the date."

**Why it's wrong:**
- Scene-level execution detail
- Too specific for Book NPE
- Belongs in Scene Brief

**✅ Fix:**

**Book NPE:**
"Midpoint: Chapter 17, Chen's involvement discovered through document evidence. Betrayal shown through physical reaction, not told."

**Scene Brief:**
"Ch 17, Sc 2: Alex finds authorization form with Chen's signature. Physical reaction: hands shake, paper crumples, can't swallow. Realize date = foreknowledge. Word count: ~1,200."

---

## Conflict Resolution: When Levels Disagree

### The Hierarchy

```
SERIES NPE (Highest Authority)
    ↓
BOOK NPE (Must Respect Series)
    ↓
SCENE BRIEF (Must Respect Both)
```

**When conflict occurs: Series NPE wins. Always.**

---

### Example Conflict #1

**Series NPE:** "Magic requires blood sacrifice, always."

**Book 3 NPE:** "Villain uses bloodless magic in climax."

**CONFLICT DETECTED**

**Resolution Options:**

**Option A (Recommended):** Change Book 3 NPE
- Villain's magic still requires blood, but uses others' blood (sacrifice innocents)
- Respects Series NPE while creating villain horror

**Option B (If Absolutely Necessary):** Add nuance to Series NPE *before Book 1 published*
- "Magic requires blood sacrifice. Ancient artifacts can store blood, enabling delayed casting (appears bloodless but isn't)."
- Only if MUST have bloodless appearance
- Must update Series NPE before Book 1 published

**Option C (Not Allowed):** Ignore Series NPE
- Breaks world physics
- Reader trust destroyed
- Continuity error

**Series NPE is immutable. Revise Book NPE.**

---

### Example Conflict #2

**Series NPE:** "Alex's hyper-vigilance pattern: scans room, checks exits, positions near walls."

**Scene Brief (Book 4, Ch 12):** "Alex walks into room without scanning, sits in middle with back to door."

**CONFLICT DETECTED**

**Resolution:**

**Check Book Character Arc Map:** Is this a pattern break moment?

**If YES (pattern break):**
- Scene Brief should note this is deliberate break
- Must be earned (buildup in previous chapters)
- Add: "Pattern break moment: Alex deliberately doesn't scan (choosing trust over vigilance). Internal conflict: instinct screams to check, chooses not to."

**If NO (not pattern break):**
- Scene Brief wrong, revise
- Alex should scan room (consistent with pattern)
- Pattern breaks must be planned, not accidental

---

## Quick Decision Framework

### Use This Flowchart

**Step 1:** Read the constraint you want to write.

**Step 2:** Ask: "Does this apply to ALL 6 books?"
- YES → Series NPE
- NO → Go to Step 3

**Step 3:** Ask: "Does this apply to just THIS book?"
- YES → Book NPE
- NO → Go to Step 4

**Step 4:** Ask: "Is this execution detail for ONE scene?"
- YES → Scene Brief
- NO → Go to Step 5

**Step 5:** Too vague or meta.
- Make more specific
- Return to Step 2

---

## Examples by Category

### World-Building Constraints

**Series Level:**
- Geography (cities, continents, landmarks)
- Magic/tech systems (how they work)
- History (past events that shape present)
- Fundamental limitations (what's possible/impossible)

**Book Level:**
- Locations visited THIS book
- Tech/magic applications THIS book
- Historical reveals THIS book
- World expansion THIS book

**Scene Level:**
- Specific location details (Ch 12 warehouse: rusted doors, water damage, 3 floors)
- Sensory atmosphere (cold, echoing, smell of mildew)

---

### Character Constraints

**Series Level:**
- Core wounds (origin, belief, what it took)
- Primary patterns (3-5 major behaviors)
- Series arc trajectory (Book 1 → Book 6 endpoint)
- Voice patterns (how they speak across all books)

**Book Level:**
- Arc segment THIS book (naive → questioning)
- Patterns active THIS book (which manifest)
- Pattern breaks THIS book (which break, when)
- Relationship milestones THIS book

**Scene Level:**
- Character state entering scene (anxious but determined)
- Character state exiting scene (shocked, betrayed)
- Specific pattern manifestation (scans room, hand to weapon)
- Physical signals THIS scene (hands shake, can't swallow)

---

### Voice & Style Constraints

**Series Level:**
- POV type (third person limited)
- Tense (past)
- Interiority ratio (70/30)
- Show-don't-tell rules (emotions = physical)
- Sentence rhythm philosophy (varied, fragments allowed)

**Book Level:**
- Emphasis THIS book (betrayal emotions frequent)
- Pacing feel THIS book (slow burn → explosive)
- Atmosphere THIS book (oppressive → determined)

**Scene Level:**
- Dominant senses THIS scene (sight, sound)
- Atmospheric goal THIS scene (creeping dread)
- Pacing THIS scene (slow methodical → frozen shock)

---

### Structure Constraints

**Series Level:**
- Chapter philosophy (each chapter must advance something)
- Scene validity test (must serve character/plot/theme)
- Pacing principles (waves, not monotony)

**Book Level:**
- Word count target THIS book (90-100k)
- Act structure THIS book (three-act)
- Chapter count THIS book (33 chapters)
- Major beats THIS book (inciting, midpoint, climax placements)

**Scene Level:**
- Scene objective (what must accomplish)
- Scene structure (opening, development, turn, closing)
- Word count target (~ 1,200 words)

---

## Testing Your Constraint Placement

### The Three Questions Test

For ANY constraint, ask:

**1. Immutability Test**
"If I change this in Book 4, does it break Books 1-3?"
- YES → Series NPE
- NO → Continue

**2. Specificity Test**
"Does this apply to just this one book?"
- YES → Book NPE
- NO → Continue to Question 3

**3. Execution Test**
"Is this detail about HOW to execute a specific scene?"
- YES → Scene Brief
- NO → Revise constraint (too vague or meta)

---

### The "So What?" Test

**Ask:** What breaks if I violate this constraint?

**Series NPE violation:**
- Breaks world physics → reader trust destroyed
- Example: Bloodless magic when blood required

**Book NPE violation:**
- Breaks this book's structure → story doesn't work
- Example: Midpoint in wrong chapter → pacing broken

**Scene Brief violation:**
- Scene doesn't execute plan → may need revision
- Example: Forgot to show character state → needs rewrite

**Severity decreases down the chain.**

---

## Common "Which Level?" Questions

### Q: Character relationship evolution - Series or Book?

**A:** Both!

**Series NPE:** "Alex/Marcus: antagonistic Book 1 → partners Book 6. Major milestone each book."

**Book 2 NPE:** "Alex/Marcus Book 2 milestone: First trust moment, Chapter 18."

**Scene Brief:** "Ch 18, Sc 2: Marcus tells Alex about mother. Alex listens, doesn't judge. First real vulnerability."

---

### Q: Magic usage rules - Series or Book?

**A:** System = Series, Application = Book, Execution = Scene

**Series NPE:** "Magic requires blood proportional to effect. Minor = drop, major = wound."

**Book 1 NPE:** "Book 1 magic: Alex uses 3 times (Ch 8, 19, 32). Each reluctant, cost shown."

**Scene Brief:** "Ch 8, Sc 3: Alex cuts palm. Blood drips on artifact. Wince at pain, but spell activates."

---

### Q: Pacing - Series or Book?

**A:** Philosophy = Series, Specific = Book, Scene = Scene Brief

**Series NPE:** "Pacing in waves: build tension, release, build higher. New complication every 2-3 chapters."

**Book 1 NPE:** "Act 1 slow burn, Act 2 escalating, Act 3 relentless. Major complications Ch 7, 12, 17, 23, 28."

**Scene Brief:** "Ch 17, Sc 2: Slow methodical search (400w) → accelerating realization (500w) → frozen shock (300w)."

---

## Final Verification Checklist

Before finalizing any NPE constraint, verify:

### Series NPE Constraints
- [ ] Applies to ALL 6 books (not just some)
- [ ] Immutable (cannot change after Book 1 published)
- [ ] Broad enough to allow book variation
- [ ] Specific enough to be operational
- [ ] Story-generating across series
- [ ] No conflicts with other Series constraints

### Book NPE Constraints
- [ ] Applies to THIS book specifically
- [ ] Different books can have different versions
- [ ] Respects ALL Series NPE constraints
- [ ] No contradictions with Series NPE
- [ ] Specific to book arc/structure/characters
- [ ] More detailed than Series, less than Scene

### Scene Brief Details
- [ ] Specific to ONE scene
- [ ] Execution detail (how to draft)
- [ ] Respects Series NPE + Book NPE
- [ ] Operational for drafter
- [ ] Includes character state, objectives, beats

---

## Summary: The Placement Matrix

| Level | Scope | Changes? | Examples |
|-------|-------|----------|----------|
| **Series NPE** | ALL 6 books | NEVER | World physics, Character wounds, Voice rules, Genre boundaries |
| **Book NPE** | THIS book only | Each book different | Book structure, This book's arc, This book's antagonist |
| **Scene Brief** | ONE scene only | Every scene different | Character state, Sensory details, Specific objectives |

**Remember:**
- **Series** = Immutable foundation
- **Book** = Specific application
- **Scene** = Execution detail

**When in doubt, start broader (Series) and move down if needed.**

---

**Now assign your constraints to the right level and maintain coherence across 6 books.**
