# Fix POPPY Protocol

Modify the Red Lamb Stories POPPY Protocol based on user feedback.

## Purpose

This command enables self-modification of the protocol. When generated scripts consistently have issues, the user can describe the problem and have Claude fix the underlying rules.

## Step 1: Understand the Issue

Ask the user to describe what's wrong:

**What issue are you seeing with generated scripts?**

Examples:
- "The SFX is appearing on every line instead of every 5th line"
- "The Kling moments aren't distributed correctly"
- "The character descriptions are too long"
- "The quiz answers are being revealed too early"

## Step 2: Read the Full Protocol

Load the complete protocol to search for relevant sections:
@protocol/poppy-v12.md

## Step 3: Locate the Relevant Section

Search the protocol for the section that governs the reported issue.

Tell the user:

**I found the relevant section in the protocol:**

TAB: [TAB number and name]
Section: [Section title]

**Current wording:**
```
[Quote the exact current text]
```

Ask: **Is this the section that needs to be changed?** (yes/no)

If no, search for alternative sections and confirm again.

## Step 4: Propose Changes

Based on the user's description, propose new wording:

**Proposed change:**

```diff
- [old text line 1]
- [old text line 2]
+ [new text line 1]
+ [new text line 2]
```

**Explanation:**
[Explain what the change does and why it should fix the issue]

Ask: **Does this look correct? Type "yes" to apply, "no" to revise, or describe what should be different.**

## Step 5: Wait for Approval

DO NOT make any changes until the user explicitly approves.

If user says "no" or provides feedback:
- Revise the proposed change
- Present again
- Repeat until approved

## Step 6: Apply Changes

Only after user confirms "yes":

1. Edit `protocol/poppy-v12.md` with the approved change
2. Update the version number in the protocol header (e.g., v11.0.0 → v11.0.1)
3. Update the "Last modified" date

## Step 7: Verify and Commit

Read back the changed section to confirm it was applied correctly.

Then ask:

**Would you like to commit this change to git?**

If yes, create a commit with message:
```
fix(protocol): [brief description of what was fixed]

- Changed [specific rule] in TAB [X]
- [Additional details if needed]
```

## Step 8: Confirm Success

Tell the user:

**Protocol updated successfully!**

- Version: [new version]
- Changed: [brief summary]
- Git commit: [commit hash if committed]

**Next time you run `/new-script`, the updated rules will be applied.**

## Safety Rules

- NEVER modify the protocol without explicit user approval
- ALWAYS show before/after for proposed changes
- ALWAYS explain what the change will do
- PRESERVE the existing formatting style of the protocol
- INCREMENT the version number for every change
- OFFER to commit changes to git for tracking
