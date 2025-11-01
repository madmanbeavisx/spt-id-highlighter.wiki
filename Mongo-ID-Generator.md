The MongoDB ID Generator allows you to quickly create valid MongoDB ObjectIDs for use in your SPT projects.

## Overview

MongoDB ObjectIDs are 24-character hexadecimal strings used throughout SPT to uniquely identify items, quests, traders, and more. The generator creates cryptographically random IDs that follow the MongoDB ObjectID format.

## Keyboard Shortcut

**Windows/Linux:** `Ctrl+Shift+Alt+W`
**macOS:** `Cmd+Shift+Alt+W`

You can customize this shortcut in **Settings → Keymap → Plugins → SPT ID Highlighter → Generate MongoDB ObjectId**.

## Usage

### Single ID Generation

Generate a single MongoDB ObjectID at your cursor position.

**Steps:**
1. Place your cursor where you want the ID
2. Press `Ctrl+Shift+Alt+W`
3. A 24-character ID is inserted

**Example:**
```typescript
const newQuestId = ""  // Place cursor here
```

After pressing `Ctrl+Shift+Alt+W`:
```typescript
const newQuestId = "672419a8d4f7b3c2e8a91f23"
```

### Multiple ID Generation

Generate multiple IDs at once by selecting multiple lines.

**Steps:**
1. Type placeholder text on each line
2. Select all lines
3. Press `Ctrl+Shift+Alt+W`
4. Each line is replaced with a unique ID

**Example:**
```
quest_1
quest_2
quest_3
```

Select all three lines and press `Ctrl+Shift+Alt+W`:
```
672419a8d4f7b3c2e8a91f23
672419a8d4f7b3c2e8a91f24
672419a8d4f7b3c2e8a91f25
```

### Confirmation Dialog

When generating more than 10 IDs at once, you'll see a confirmation dialog:

```
Generate 15 MongoDB ObjectIds?
[Yes] [No]
```

This prevents accidental mass generation. Click **Yes** to proceed.

## Use Cases

### Creating a New Quest

1. **Generate the quest ID:**
   ```typescript
   const myQuest = ""  // Ctrl+Shift+Alt+W
   ```
   Result: `const myQuest = "672419a8d4f7b3c2e8a91f23"`

2. **Add to .sptids file:**
   ```json
   {
     "672419a8d4f7b3c2e8a91f23": {
       "en": {
         "Name": "Find the McGuffin",
         "ShortName": "McGuffin",
         "Type": "QUEST"
       }
     }
   }
   ```

3. **Use in quest JSON:**
   ```json
   {
     "_id": "672419a8d4f7b3c2e8a91f23",
     "name": "Find the McGuffin",
     ...
   }
   ```

### Creating Multiple Quest Conditions

Generate IDs for all quest conditions at once:

```typescript
const conditions = {
  findItem: "",      // Will become ID 1
  handoverItem: "",  // Will become ID 2
  visitLocation: "", // Will become ID 3
  killTarget: ""     // Will become ID 4
}
```

Select all four empty strings and press `Ctrl+Shift+Alt+W`:

```typescript
const conditions = {
  findItem: "672419a8d4f7b3c2e8a91f23",
  handoverItem: "672419a8d4f7b3c2e8a91f24",
  visitLocation: "672419a8d4f7b3c2e8a91f25",
  killTarget: "672419a8d4f7b3c2e8a91f26"
}
```

### Creating a Batch of Items

1. Create a list:
   ```
   custom_helmet
   custom_vest
   custom_backpack
   custom_weapon
   custom_ammo
   ```

2. Select all lines and press `Ctrl+Shift+Alt+W`

3. Result:
   ```
   6761ad210cae8986a661db3b
   6761ad210cae8986a661db3c
   6761ad210cae8986a661db3d
   6761ad210cae8986a661db3e
   6761ad210cae8986a661db3f
   ```

4. Copy these IDs into your `.sptids` file

### Generating Trader and Quest IDs Together

```json
{
  "": {  // Trader ID - Ctrl+Shift+Alt+W
    "en": {
      "Name": "Custom Trader",
      "Type": "TRADER"
    }
  },
  "": {  // Quest ID 1 - Ctrl+Shift+Alt+W
    "en": {
      "Name": "Quest 1",
      "Type": "QUEST"
    }
  },
  "": {  // Quest ID 2 - Ctrl+Shift+Alt+W
    "en": {
      "Name": "Quest 2",
      "Type": "QUEST"
    }
  }
}
```

Select all three empty strings and generate IDs in one go.

## Technical Details

### MongoDB ObjectID Format

Generated IDs follow the MongoDB ObjectID specification:
- **Length:** 24 hexadecimal characters
- **Format:** `[timestamp][machine][process][counter]`
- **Uniqueness:** Guaranteed to be unique

### Example Breakdown

```
672419a8d4f7b3c2e8a91f23
├─────┬──────┘ │  │  └─ Counter (3 bytes)
│     │        │  └─── Process ID (2 bytes)
│     │        └────── Machine ID (3 bytes)
│     └─────────────── Timestamp (4 bytes)
└───────────────────── Hex characters only (0-9, a-f)
```

### Randomness

The generator uses:
- Current timestamp for temporal uniqueness
- Random machine identifier
- Random process identifier
- Incrementing counter for same-millisecond uniqueness

This ensures that:
- IDs are unique even when generated rapidly
- IDs from different machines don't collide
- IDs are sortable by creation time

## Features

### ✅ Guaranteed Uniqueness
Each generated ID is guaranteed to be unique, even when generating thousands in rapid succession.

### ✅ Valid MongoDB Format
All generated IDs are valid MongoDB ObjectIDs that work with SPT's database.

### ✅ Batch Generation
Generate multiple IDs with a single command - perfect for creating many items or quests.

### ✅ Safety Confirmation
Automatic confirmation dialog for large batches prevents accidental generation.

### ✅ IDE Integration
Works in any JetBrains IDE with full undo/redo support.

## Tips & Best Practices

### Tip 1: Generate Before Defining
Generate all your IDs first, then fill in the details:

```json
{
  "672419a8d4f7b3c2e8a91f23": {
    "en": {
      "Name": "",  // Fill in later
      "ShortName": "",
      "Type": "QUEST"
    }
  }
}
```

### Tip 2: Keep a Reference List
When generating multiple related IDs, keep a comment mapping:

```typescript
// Quest IDs
const QUEST_1 = "672419a8d4f7b3c2e8a91f23"  // Find documents
const QUEST_2 = "672419a8d4f7b3c2e8a91f24"  // Eliminate target
const QUEST_3 = "672419a8d4f7b3c2e8a91f25"  // Visit location
```

### Tip 3: Use Descriptive Placeholders
When batch generating, use descriptive placeholders that you can reference later:

```
quest_find_documents
quest_eliminate_target
quest_visit_location
```

This helps you remember what each ID was meant for after generation.

### Tip 4: Generate One Extra
If you're unsure how many IDs you need, generate one extra. It's easier to delete an unused ID than to generate and insert a new one later.

## Troubleshooting

### Generator Not Working?

**Problem:** Nothing happens when pressing the shortcut
**Solution:**
- Check that you have an editor window focused
- Verify the shortcut in **Settings → Keymap → Generate MongoDB ObjectId**
- Try with cursor in an empty space (not inside a string)

**Problem:** Shortcut conflicts with another action
**Solution:**
- Go to **Settings → Keymap → Plugins → SPT ID Highlighter**
- Right-click **Generate MongoDB ObjectId**
- Choose **Add Keyboard Shortcut**
- Assign a different shortcut

**Problem:** Generated ID is too long/short
**Solution:**
- This shouldn't happen - IDs are always 24 characters
- If you see a different length, please [report an issue](https://github.com/madmanbeavisx/spt-id-highlighter/issues)

### Selection Issues

**Problem:** Only one ID generated for multiple lines
**Solution:**
- Make sure you've selected the full lines (including newlines)
- Try selecting from the beginning of the first line to the end of the last line

**Problem:** Confirmation dialog appears for less than 10 lines
**Solution:**
- Your selection might include empty lines - the generator counts them too
- Remove empty lines or confirm the dialog

## Keyboard Shortcut Reference

| Action | Windows/Linux | macOS |
|--------|---------------|-------|
| Generate single ID | `Ctrl+Shift+Alt+W` | `Cmd+Shift+Alt+W` |
| Generate multiple IDs | Select lines, then `Ctrl+Shift+Alt+W` | Select lines, then `Cmd+Shift+Alt+W` |

## See Also

- [Getting Started](Getting-Started) - Basic usage guide
- [.sptids File Format Guide](.sptids-File-Format-Guide) - How to use generated IDs
- [FAQ](FAQ) - Common questions
- [Troubleshooting](Troubleshooting) - Problem solving
