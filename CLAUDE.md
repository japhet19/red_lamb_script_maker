# Red Lamb Stories Script Generator

This project generates YouTube scripts for **Red Lamb Stories** - animated Bible stories for children and families featuring Remi the Red Lamb as host.

## Quick Start Commands

| Command | Description |
|---------|-------------|
| `/new-script` | Generate a complete episode script (Interview or Quiz format) |
| `/thumbnail` | Generate a thumbnail image prompt |
| `/check-script` | Audit a script for protocol compliance |
| `/fix-protocol` | Modify the POPPY protocol rules |

## Key Protocol Rules (Quick Reference)

When generating scripts, enforce these critical rules:

### Script Structure
- **Cold Open**: 5-7 lines, Bible Character only (no Remi), high-drama hook
- **Studio Intro**: 8 HeyGen dialogue lines (Remi + Guest greeting)
- **5 Story Sections**: Bible character narrates their testimony
- **CTA**: Thank + Subscribe prompt
- **Transition**: 3 Kling shots teasing next episode

### Dialogue Limits (STRICT)
- **Max 22 HeyGen lines** total per script
- **Dialogue**: Maximum 12 words per line
- **Narration**: Maximum 14 words per line

### Kling Video Distribution (15 total per script)
- Cold Open: 1-2 moments
- Section 1: 2-3 moments
- Section 2: 3-4 moments
- Section 3: 4-5 moments
- Section 4: 2-3 moments
- Section 5: 1-2 moments
- Transition: 3 moments (ALL required)

### SFX Rules
- **Cold Open**: ALL lines get environmental SFX
- **Story Sections 1-5**: SFX only on every 5th line (5, 10, 15, 20...)
- **Studio sections**: NO environmental SFX (only mic bump/squeak for interruptions)
- **Transition**: NO SFX

### Character Description Rules
- All characters have **tan skin**
- Diversity shown via features (hair, eyes, bone structure), NOT skin tone
- Max **2 characters** fully described per image prompt
- Groups = background silhouettes only
- **Remi is NEVER included** in story-world character descriptions

### Image Prompt Modes
- **Film Mode** (Story Sections): Include camera angle, ancient setting, environmental detail
- **Studio Mode** (Intro/CTA): Simple prompts like "Remi semi-profile (excited)"

## File Locations

| Path | Purpose |
|------|---------|
| `protocol/poppy-v11.md` | Complete POPPY Protocol (1.8MB master reference) |
| `outputs/` | Generated scripts (organized by story-date) |
| `templates/` | Production sheet templates |

## Output Format

When generating scripts, save to:
```
outputs/[story-name-kebab-case]-[YYYY-MM-DD]/
├── full_script.md          # Complete script
├── heygen_lines.md         # HeyGen lip-sync lines only
├── image_prompts.md        # All Leonardo image prompts
├── kling_moments.md        # All Kling 5-second video moments
├── voiceover.md            # Clean VO script for ElevenLabs
└── metadata.json           # Episode metadata
```

## For Complete Rules

**ALWAYS read the full protocol** when generating scripts:
```
@protocol/poppy-v11.md
```

The protocol contains detailed rules for:
- TAB 0: Auto-start instructions and mode selection
- TAB 3: Image + Action prompt system
- TAB 4: Dialogue system and limits
- TAB 5: Full script template structure
- TAB 7: Thumbnail CTR optimization
- TAB 10: Music cue placement
- TAB 20-B: Divine action templates
- TAB 21: Studio camera positioning
- And many more specialized tabs...

## Self-Modification

If generated scripts consistently have issues:
1. User runs `/fix-protocol` and describes the problem
2. Claude locates the relevant protocol section
3. Claude proposes a fix
4. User approves
5. Protocol is updated and git-committed

This allows the system to improve over time without developer intervention.
