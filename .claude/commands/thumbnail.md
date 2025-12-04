# Generate Thumbnail Prompt

Generate a high-CTR thumbnail image prompt for Red Lamb Stories following TAB 7 and TAB 25 rules.

## Step 1: Read Thumbnail Rules

Read the thumbnail sections of the protocol:
@protocol/poppy-v11.md

Focus on:
- TAB 7: Thumbnail & CTR Optimization
- TAB 25: Thumbnail CTR Strategy

## Step 2: Ask for Story Context

If not provided, ask:

**Which Bible story is this thumbnail for?**

Also ask:

**What is the key dramatic moment you want to capture?**

## Step 3: Choose Thumbnail Style

Present the three CTR-optimized styles:

**Which thumbnail style?**
1. **Before-Moment**: Tension WITHOUT showing outcome (e.g., David facing Goliath before the stone is thrown)
2. **Mid-Moment**: Fear + danger at peak (e.g., Daniel surrounded by lions, mouth open)
3. **Contrast-Moment**: God's power vs worldly threat (e.g., Elijah alone vs 450 prophets)

Wait for user selection.

## Step 4: Generate Thumbnail Prompt

Create the prompt following the locked template from TAB 7:

```
3D Disney Pixar animation style of [Bible Character description with ethnicity, hair, eyes, clothing]
in a dangerous biblical moment, urgent [specific emotion] on face,
rim-lit divine contrast light, large close-up perspective,
dramatic cinematic background showing [threat/conflict visible but unsolved],
Red Lamb small in bottom-left corner [appropriate reaction],
hyper-detailed lighting and shadows, bold visual tension
suggesting God's intervention but not showing outcome,
style consistent with Red Lamb Stories universe.
```

### Character Description Requirements:
- Full adult proportions
- Tan skin
- Ethnic features appropriate to region (Middle Eastern default)
- Clothing with specific colors and materials
- Clear emotional expression

## Step 5: Run Audit Checklist

Verify the prompt includes:
- [ ] Hero expression shows fear/faith (NOT calm or resolved)
- [ ] Threat visible but unsolved (NO victory shown)
- [ ] Red Lamb included in bottom-left corner
- [ ] Color contrast is strong (rim lighting, divine glow vs shadows)
- [ ] No scriptural contradiction
- [ ] Emotion is readable at thumbnail size

## Step 6: Output

Ask user:

**Where should I save this thumbnail prompt?**
1. Create new folder: `outputs/[story-name]/thumbnail.md`
2. Add to existing episode folder
3. Just display (don't save)

Save the prompt with:
- The image prompt
- Character description breakdown
- Audit checklist results
- Alternative variations (if requested)
