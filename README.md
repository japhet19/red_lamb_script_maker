# Red Lamb Stories Script Generator

Generate YouTube scripts for Red Lamb Stories - animated Bible stories for children and families.

## Quick Start

### Step 1: Open the Project
1. Open **Terminal** (Applications > Utilities > Terminal)
2. Navigate to this folder:
   ```
   cd ~/Documents/red-lamb-script-maker
   ```
3. Start Claude Code:
   ```
   claude
   ```

### Step 2: Generate a Script
Type this command and press Enter:
```
/new-script
```

Claude will ask you:
1. **Format**: Interview (Remi + Guest) or Quiz (Remi Solo)
2. **Story**: Which Bible story to use
3. **Quiz Question**: Choose from options
4. **Cold Open**: Choose version A or B

Then it generates your complete script!

### Step 3: Find Your Files
Generated scripts are saved to:
```
outputs/[story-name]-[date]/
```

## All Commands

| Command | What It Does |
|---------|-------------|
| `/new-script` | Generate a complete episode script |
| `/thumbnail` | Generate a thumbnail image prompt |
| `/check-script` | Audit a script for rule violations |
| `/fix-protocol` | Modify the rules if something's wrong |

## Output Files

Each script generates these files:

| File | Use It For |
|------|-----------|
| `full_script.md` | Complete episode reference |
| `heygen_lines.md` | HeyGen lip-sync recording |
| `image_prompts.md` | Leonardo AI image generation |
| `kling_moments.md` | Kling 5-second video clips |
| `voiceover.md` | ElevenLabs voice recording |

## If Something Goes Wrong

### Scripts have consistent errors?
```
/fix-protocol The [describe the problem]
```

Claude will find the rule and help you fix it.

### Need to check a script?
```
/check-script outputs/[folder-name]/full_script.md
```

Claude will audit it and show any issues.

### Want to undo changes?
This project uses git. To see what changed:
```
git log --oneline
```

To undo the last change:
```
git revert HEAD
```

## Key Rules (Quick Reference)

These rules are enforced automatically:

- **22 HeyGen lines max** per script
- **12 words max** per dialogue line
- **14 words max** per narration line
- **15 Kling moments** distributed across sections
- **SFX every 5th line** in story sections (all lines in cold open)
- **All characters have tan skin** (diversity via features, not skin tone)

## Need Help?

1. Type `/help` in Claude Code to see available commands
2. Just ask Claude - describe what you need
3. Contact [Your Name] if you're stuck

## Files in This Folder

```
red-lamb-script-maker/
├── .claude/commands/     # Slash commands
├── protocol/            # The POPPY Protocol rules
├── outputs/             # Your generated scripts
├── templates/           # Production sheet formats
├── CLAUDE.md            # Project configuration
└── README.md            # This file
```

---

**Happy scripting!** May your stories bring children closer to Jesus.
