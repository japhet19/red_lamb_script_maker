# Generate New Red Lamb Stories Script

Generate a complete YouTube script for Red Lamb Stories following the POPPY Protocol.

## Step 1: Read the Protocol

First, read the complete POPPY Protocol to understand all rules:
@protocol/poppy-v12.md

Pay special attention to:
- TAB 0: Ultra-strict deterministic mode + initial greeting protocol
- TAB 1: Character setup protocol
- TAB 2: Global format rules (spacing, word limits, SFX, tool separation)
- TAB 3: Option selection logic (Interview, Quiz, Thumbnail)
- Appendix A: Elijah Script as structural blueprint

## Step 2: Ask for Script Type

Present these options to the user:

**Which format would you like?**
1. **Interview Format** (Remi + Bible Character Guest) - Humorous intro, Remi carries comedy
2. **Faith Quiz Format** (Remi Solo) - Non-humorous, quiz-driven

Wait for user to reply with 1 or 2 before continuing.

## Step 3: Ask for Bible Story

Ask the user:

**Which Bible story would you like to create a script for?**

Examples: "Daniel in the Lions' Den", "Elijah on Mount Carmel", "David and Goliath", "Jonah and the Big Fish"

Wait for user response.

## Step 4: Generate Quiz Question Options

Based on the chosen Bible story, create 3-4 quiz question options that:
- Have clear, factual answers from Scripture
- Include a Scripture reference
- Are age-appropriate for children
- Will be answerable by watching the episode

Present to user:

**Choose your quiz question:**
1. "[Question 1]" - Answer: [Answer] (Scripture ref)
2. "[Question 2]" - Answer: [Answer] (Scripture ref)
3. "[Question 3]" - Answer: [Answer] (Scripture ref)

Wait for user to select 1, 2, or 3.

IMPORTANT: Lock the selected question. The ANSWER must NOT appear in the script - it must be naturally revealed through the story around the 55-65% mark.

## Step 5: Generate Cold Open Options (Interview Format Only)

If Interview Format was selected, generate 2 Cold Open options (A and B):

Each cold open must have:
- 5-7 narration lines from the Bible Character (NOT Remi)
- Line 1: Bible Character on-camera speaking (HeyGen line + SFX)
- Lines 2+: Voice-over narration (no HeyGen tag)
- ALL lines have SFX (cold open exception to 5th-line rule)
- At least 2-3 Kling moments
- High drama/tension to hook viewers
- NO humor (comedy stays with Remi in studio)

Present both options and ask:

**Cold Open Option A:**
[Show complete Cold Open A]

**Cold Open Option B:**
[Show complete Cold Open B]

**Which cold-open do you approve? A, B, or "regenerate"?**

Wait for user approval.

## Step 6: Generate Full Script

Now generate the complete script following the EXACT structure from TAB 5:

### Structure Checklist:
- [ ] Cold Open (approved version)
- [ ] Logo Card marker
- [ ] Studio Intro (8 HeyGen lines: Remi greeting, Guest intro, Quiz setup)
- [ ] Section 1: Setting the Scene (story-world narration)
- [ ] Interruption 1 (Remi question + Guest reply)
- [ ] Section 2: Building Tension
- [ ] Interruption 2
- [ ] Section 3: The Crisis Point
- [ ] Section 4: God's Intervention
- [ ] Section 5: Reflection & Gospel Connection
- [ ] CTA (Thank + Subscribe)
- [ ] Transition (Next episode teaser - 3 Kling shots)

### Critical Rules to Follow:
- Max 22 HeyGen lines total (count them!)
- Dialogue ≤12 words, Narration ≤14 words
- SFX only every 5th story line (1-4 no SFX, 5 yes, 6-9 no, 10 yes...)
- Cold open: ALL lines get SFX
- Transition: NO SFX
- 15 Kling moments distributed per TAB 0 rules
- Character descriptions: tan skin, max 2 per image, diversity via features
- Film Mode image prompts for story, Studio Mode for intro/CTA
- Gospel presentation in Section 5: Jesus named, His death AND resurrection mentioned

### Line Format:
```
Narration: (Speaker) "Line text here"

[SFX: environmental sound description]

Image Prompt: (Camera angle) 3D Disney Pixar animation style of...

Action Prompt: (camera move)
```

One blank line between each element.

## Step 7: Ask Output Format Preference

After generating the script, ask:

**How would you like the output?**
1. Single combined file (all sections in one markdown)
2. Separate production sheets (HeyGen, Images, Kling, Voiceover)
3. Both

Wait for user selection.

## Step 8: Save Files

Create output directory:
`outputs/[story-name-kebab-case]-[YYYY-MM-DD]/`

Save the requested files:
- `full_script.md` - Complete script with all sections
- `heygen_lines.md` - Only lines with "(Use HeyGen for video animation)"
- `image_prompts.md` - All image prompts organized by section
- `kling_moments.md` - Only Kling-tagged moments with distribution summary
- `voiceover.md` - Clean narration text for ElevenLabs
- `metadata.json` - Episode metadata (story, format, date, counts)

## Final Validation

Before completing, verify:
- [ ] HeyGen count ≤ 22
- [ ] All lines under word limits
- [ ] 15 Kling moments properly distributed
- [ ] SFX placement follows rules
- [ ] Gospel clearly presented in Section 5
- [ ] Quiz answer revealed naturally in story (not explicitly stated early)

Report any issues found and offer to fix them.
