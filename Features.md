SPT ID Highlighter provides a comprehensive set of features to enhance your SPT modding workflow.

## 🔍 Automatic ID Detection

### Smart Recognition
- Automatically detects 24-character hexadecimal MongoDB ObjectIDs
- Works across all file types (TypeScript, JavaScript, JSON, etc.)
- No configuration needed - works out of the box

### Visual Highlighting
- Subtle italic and underline styling for known IDs
- Non-intrusive design that doesn't clutter your code
- Easy to spot SPT IDs at a glance

**Example:**
```typescript
const prapor = "54cb50c76803fa8b248b4571"  // Automatically highlighted
const customQuest = "672419a8d4f7b3c2e8a91f23"  // Also highlighted if in .sptids
```

## 📖 Rich Documentation Tooltips

Hover over any SPT ID to see detailed, context-aware information.

### Trader Information
```
Prapor
━━━━━━━━━━━━━━━━━━━━━━━
Type: TRADER
Currency: RUB
Unlocked By Default: true
```

### Quest Information
```
Gunsmith - Part 1
━━━━━━━━━━━━━━━━━━━━━━━
Type: QUEST
Trader: Mechanic - 5a7c2eca46aef81a7ca2145d
Quest Type: WeaponAssembly

Full Details:
https://escapefromtarkov.fandom.com/wiki/Gunsmith_-_Part_1
```

### Item Information
```
AK-74N 5.45x39 assault rifle
━━━━━━━━━━━━━━━━━━━━━━━
Type: WEAPON
Weight: 3.01
Flea Blacklisted: false
```

### Ammo Information
```
5.45x39mm BS gs
━━━━━━━━━━━━━━━━━━━━━━━
Type: AMMO
Caliber: Caliber545x39
Damage: 40
Armor Damage: 48
Penetration Power: 51
Weight: 0.01
```

### Location Information
```
Customs
━━━━━━━━━━━━━━━━━━━━━━━
Type: LOCATION
Map ID: 56f40101d2720b2a4d8b45d6
Time Limit: 45
Insurance: true
Airdrop Chance: 0.25
Boss Spawns: Reshala
```

### Customization Items
```
Tactical Baseball Cap
━━━━━━━━━━━━━━━━━━━━━━━
Type: CUSTOMIZATION
Body Part: Head
Sides: USEC, BEAR
Available By Default: true
```

## 🎯 Custom Item Support

### .sptids File Format
Define your own items, quests, traders, and more using simple JSON files.

**Key Features:**
- Place `.sptids` files anywhere in your project
- Automatically loaded and merged with built-in database
- Hot-reload support (changes reflected immediately)
- Multi-language support

**Example:**
```json
{
  "6761ad210cae8986a661db3b": {
    "en": {
      "Name": "Black Market Dealer",
      "ShortName": "BMD",
      "Type": "TRADER",
      "Currency": "USD",
      "UnlockedByDefault": true
    }
  }
}
```

### Supported Custom Types

| Type | Supported Fields |
|------|------------------|
| **QUEST** | Name, ShortName, Trader, TraderId, TraderLink, QuestType |
| **TRADER** | Name, ShortName, Currency, UnlockedByDefault |
| **ITEM** | Name, ShortName, Weight, FleaBlacklisted, QuestItem |
| **WEAPON** | All ITEM fields + weapon-specific properties |
| **AMMO** | Name, ShortName, Caliber, Damage, ArmorDamage, PenetrationPower, Weight |
| **ARMOR** | Name, ShortName, Weight, FleaBlacklisted |
| **LOCATION** | Name, ShortName, Id, EscapeTimeLimit, Insurance, AirdropChance, BossSpawns |
| **CUSTOMIZATION** | Name, ShortName, Description, BodyPart, Sides, IntegratedArmorVest, AvailableAsDefault, PrefabPath |

See [.sptids File Format Guide](.sptids-File-Format-Guide) for complete documentation.

## ⚡ MongoDB ID Generator

Generate valid MongoDB ObjectIDs with a simple keyboard shortcut.

### Single ID Generation
**Shortcut:** `Ctrl+Shift+Alt+W` (Windows/Linux) or `Cmd+Shift+Alt+W` (Mac)

1. Place cursor where you want the ID
2. Press the shortcut
3. A valid 24-character MongoDB ObjectID is inserted

**Example:**
```typescript
const newQuestId = ""  // Press Ctrl+Shift+Alt+W
// Result: const newQuestId = "672419a8d4f7b3c2e8a91f23"
```

### Batch ID Generation
Generate multiple IDs at once by selecting multiple lines.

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

### Confirmation for Large Batches
- Automatically confirms generation for up to 10 IDs
- Shows confirmation dialog for more than 10 IDs
- Prevents accidental mass generation

### Configuring Language
Go to **Settings → Tools → SPT ID Highlighter** and select your preferred language.

### Multi-Language .sptids Files
Define custom items in multiple languages:

```json
{
  "672419a8d4f7b3c2e8a91f23": {
    "en": {
      "Name": "Eliminate Target",
      "ShortName": "Eliminate",
      "Type": "QUEST"
    },
    "ru": {
      "Name": "Уничтожить цель",
      "ShortName": "Уничтожить",
      "Type": "QUEST"
    },
    "de": {
      "Name": "Ziel eliminieren",
      "ShortName": "Eliminieren",
      "Type": "QUEST"
    }
  }
}
```

The plugin automatically uses the configured language.

## 🎨 IDE Integration

### Supported IDEs
Works with all JetBrains IDEs (version 2024.1+):
- JetBrains Rider
- IntelliJ IDEA
- WebStorm
- PhpStorm
- PyCharm
- GoLand
- RubyMine
- CLion
- And more!

### Supported File Types
The plugin works in:
- TypeScript (`.ts`, `.tsx`)
- JavaScript (`.js`, `.jsx`)
- JSON (`.json`)
- Text files (`.txt`)
- And more!

### Non-Intrusive Design
- Subtle highlighting that doesn't interfere with your workflow
- Tooltips appear on hover (doesn't pop up automatically)
- Respects your IDE theme and color scheme

## 🔧 Diagnostics & Debugging

### Built-in Diagnostics Tool
Access via **Tools → SPT ID Highlighter: Show Diagnostics**

Shows:
- Number of items loaded from built-in database
- Number of custom items loaded from .sptids files
- Current language setting
- List of loaded .sptids files

### Error Logging
All errors are logged to the IDE's log file:
- Failed .sptids file parsing
- Invalid JSON syntax
- Missing required fields

View logs: **Help → Diagnostic Tools → Show Log in Explorer**

## Coming Soon

Features planned for future releases:

- [ ] Quick navigation to item definitions
- [ ] Code completion for SPT IDs
- [ ] .sptids file validation and linting
- [ ] Auto-import from SPT server database

Have a feature request? [Open an issue](https://github.com/madmanbeavisx/spt-id-highlighter/issues)!

## See Also

- [Getting Started](Getting-Started) - Installation and first steps
- [.sptids File Format Guide](.sptids-File-Format-guide) - Complete format reference
- [MongoDB ID Generator](Mongo-ID-Generator) - Detailed generator guide
- [Configuration](Configuration) - Customization options
