# Audit Script for Protocol Compliance

Validate a generated Red Lamb Stories script against the POPPY Protocol rules.

## Step 1: Load Script and Protocol

Ask user for script location:

**Which script would you like to audit?**

Provide the path (e.g., `outputs/david-goliath-2024-12-03/full_script.md`)

Then read both:
- The script file
- @protocol/poppy-v11.md (for reference)

## Step 2: Run Validation Checks

### A. Structure Checks
- [ ] Cold Open present (5-7 lines)
- [ ] Cold Open is Bible Character only (no Remi)
- [ ] Logo card marker present after cold open
- [ ] Remi Studio Intro present (8 HeyGen lines)
- [ ] All 5 Story Sections present
- [ ] Interruptions present between sections
- [ ] CTA section present
- [ ] Transition section present (3 Kling shots)

### B. HeyGen Line Count
Count ALL lines containing "(Use HeyGen for video animation)":
- [ ] Total ≤ 22 lines

Report: "Found [X] HeyGen lines. [PASS/FAIL]"

If fail, list the line numbers.

### C. Word Count Validation
For each dialogue line (HeyGen):
- [ ] ≤ 12 words

For each narration line:
- [ ] ≤ 14 words

Report any violations with line numbers and current word count.

### D. Kling Distribution Check
Count Kling moments by section:

| Section | Expected | Found | Status |
|---------|----------|-------|--------|
| Cold Open | 1-2 | ? | ? |
| Section 1 | 2-3 | ? | ? |
| Section 2 | 3-4 | ? | ? |
| Section 3 | 4-5 | ? | ? |
| Section 4 | 2-3 | ? | ? |
| Section 5 | 1-2 | ? | ? |
| Transition | 3 (ALL) | ? | ? |
| **TOTAL** | **15** | ? | ? |

Report: "Found [X] Kling moments. Distribution: [PASS/FAIL]"

### E. SFX Placement Check
- Cold Open: ALL lines should have SFX
- Story Sections: ONLY every 5th line (5, 10, 15, 20, 25...)
- Studio sections: NO environmental SFX (only interruption sounds allowed)
- Transition: NO SFX

Report violations with line numbers.

### F. Image Prompt Format Check
- Film Mode (story sections): Must include camera angle, "3D Disney Pixar animation style", setting
- Studio Mode (intro/CTA): Should be simple format like "Remi semi-profile (emotion)"

### G. Gospel Presentation Check (Section 5)
- [ ] Jesus is named explicitly
- [ ] His death on the cross mentioned
- [ ] His resurrection mentioned
- [ ] Theme connected to Gospel

### H. Character Description Check
- [ ] All characters described with tan skin
- [ ] Max 2 characters fully described per image
- [ ] Remi NOT appearing in story-world descriptions

## Step 3: Generate Report

Output a summary:

```
# Script Audit Report
Script: [filename]
Date: [audit date]

## Summary
- Structure: [PASS/FAIL]
- HeyGen Count: [X/22] [PASS/FAIL]
- Word Counts: [PASS/FAIL] ([X] violations)
- Kling Distribution: [X/15] [PASS/FAIL]
- SFX Placement: [PASS/FAIL] ([X] violations)
- Image Prompts: [PASS/FAIL]
- Gospel: [PASS/FAIL]
- Characters: [PASS/FAIL]

## Issues Found
[List each issue with line number and specific problem]

## Recommendations
[Specific fixes for each issue]
```

## Step 4: Offer Fixes

If issues were found, ask:

**Would you like me to fix these issues?**
1. Yes, fix all issues
2. Yes, but let me approve each fix
3. No, just save the report

If fixing, update the script file and re-run validation to confirm.
