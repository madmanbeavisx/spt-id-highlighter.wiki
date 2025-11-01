# Getting Started with SPT ID Highlighter

Welcome! This guide will help you get up and running with SPT ID Highlighter in just a few minutes.

## Installation

### From JetBrains Marketplace

1. Open your JetBrains IDE (Rider, IntelliJ IDEA, WebStorm, etc.)
2. Go to **Settings/Preferences → Plugins**
3. Click the **Marketplace** tab
4. Search for "SPT ID Highlighter"
5. Click **Install**
6. Restart your IDE when prompted

### Manual Installation

1. Download the latest release from [GitHub Releases](https://github.com/madmanbeavisx/spt-id-highlighter/releases)
2. Go to **Settings/Preferences → Plugins**
3. Click the gear icon ⚙️ → **Install Plugin from Disk...**
4. Select the downloaded `.zip` file
5. Restart your IDE

## First Steps

### 1. Open an SPT Project

Open any project containing SPT files (TypeScript, JavaScript, JSON, etc.). The plugin will automatically start working!

### 2. Try Hovering Over an ID

Find any 24-character hexadecimal ID in your code, such as:

```typescript
const prapor = "54cb50c76803fa8b248b4571"
const therapist = "54cb57776803fa99248b456e"
```

Hover your mouse over the ID to see detailed information about the trader.

**What you'll see:**
```
Prapor
━━━━━━━━━━━━━━━━━━━━━━━
Type: TRADER
Currency: RUB
Unlocked By Default: true
```

### 3. Generate a MongoDB ID

Need a new ID for a quest or item?

**For a single ID:**
1. Place your cursor where you want the ID
2. Press `Ctrl+Shift+Alt+W` (Windows/Linux) or `Cmd+Shift+Alt+W` (Mac)
3. A new MongoDB ObjectID will be inserted!

**For multiple IDs:**
1. Type placeholder text on multiple lines:
   ```
   quest_id_1
   quest_id_2
   quest_id_3
   ```
2. Select all lines
3. Press `Ctrl+Shift+Alt+W`
4. Each line will be replaced with a unique MongoDB ID!

## Working with Custom Items

### Creating Your First .sptids File

1. In your project root (or any subdirectory), create a file named `.sptids`
   - **Important:** The filename starts with a dot!

2. Add your custom items in JSON format:

```json
{
  "672419a8d4f7b3c2e8a91f23": {
    "en": {
      "Name": "My Custom Quest",
      "ShortName": "Custom Quest",
      "Type": "QUEST",
      "Trader": "Prapor",
      "TraderId": "54cb50c76803fa8b248b4571",
      "QuestType": "Elimination"
    }
  }
}
```

3. Save the file - it will be automatically loaded by the plugin
4. Hover over your custom ID `672419a8d4f7b3c2e8a91f23` to see the information!

### Supported Item Types

You can define any of these types in your `.sptids` file:

| Type | Description | Example Use Case |
|------|-------------|------------------|
| `QUEST` | Custom quests | New quest lines |
| `TRADER` | Custom traders | Mod traders |
| `ITEM` | General items | Custom loot |
| `WEAPON` | Weapons | Custom guns |
| `AMMO` | Ammunition | Custom ammo types |
| `ARMOR` | Armor pieces | Custom vests/helmets |
| `LOCATION` | Maps/locations | Custom maps |
| `CUSTOMIZATION` | Character customization | Custom clothing |

### Quick Examples

**Custom Trader:**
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

**Custom Item:**
```json
{
  "672419a8d4f7b3c2e8a91f25": {
    "en": {
      "Name": "Experimental Weapon Mod",
      "ShortName": "EXP-MOD",
      "Type": "ITEM",
      "Weight": 0.5,
      "FleaBlacklisted": false
    }
  }
}
```

**Custom Ammo:**
```json
{
  "672419a8d4f7b3c2e8a91f26": {
    "en": {
      "Name": "7.62x39mm Super AP",
      "ShortName": "SAP",
      "Type": "AMMO",
      "Caliber": "Caliber762x39",
      "Damage": 70,
      "PenetrationPower": 55,
      "ArmorDamage": 65
    }
  }
}
```

## Configuration

Customize the plugin to your preferences:

1. Go to **Settings/Preferences → Tools → SPT ID Highlighter**
2. Change the **Language** for tooltips
3. Click **Apply** and **OK**

### Available Languages

- English (en)
- Russian (ru)
- German (ge)
- French (fr)
- Spanish (es)
- Spanish (Mexico) (es-mx)
- Polish (pl)
- Czech (cz)
- Italian (it)
- Japanese (jp)
- Korean (kr)
- Portuguese (po)
- Romanian (ro)
- Slovak (sk)
- Turkish (tu)
- Hungarian (hu)
- Chinese (ch)

## Common Use Cases

### Creating a New Quest

1. **Generate a quest ID:**
   ```typescript
   const myQuestId = "" // Press Ctrl+Shift+Alt+W here
   ```
   Result: `const myQuestId = "672419a8d4f7b3c2e8a91f23"`

2. **Add to your `.sptids` file:**
   ```json
   {
     "672419a8d4f7b3c2e8a91f23": {
       "en": {
         "Name": "Find the Documents",
         "ShortName": "Documents",
         "Type": "QUEST",
         "Trader": "Prapor",
         "TraderId": "54cb50c76803fa8b248b4571",
         "QuestType": "PickUp"
       }
     }
   }
   ```

3. **Use in your quest JSON:**
   ```json
   {
     "_id": "672419a8d4f7b3c2e8a91f23",
     "traderId": "54cb50c76803fa8b248b4571",
     "type": "PickUp",
     ...
   }
   ```

4. **Verify:** Hover over the ID to see your quest info!

### Adding Multiple Items at Once

1. Create a list:
   ```
   trader_id
   quest_id_1
   quest_id_2
   item_id
   ```

2. Select all four lines

3. Press `Ctrl+Shift+Alt+W`

4. Result:
   ```
   6761ad210cae8986a661db3b
   672419a8d4f7b3c2e8a91f23
   672419a8d4f7b3c2e8a91f24
   672419a8d4f7b3c2e8a91f25
   ```

### Multi-Language Support

Add multiple languages to your custom items:

```json
{
  "672419a8d4f7b3c2e8a91f23": {
    "en": {
      "Name": "Eliminate Target",
      "ShortName": "Eliminate",
      "Type": "QUEST",
      "Trader": "Prapor",
      "TraderId": "54cb50c76803fa8b248b4571",
      "QuestType": "Elimination"
    },
    "ru": {
      "Name": "Уничтожить цель",
      "ShortName": "Уничтожить",
      "Type": "QUEST",
      "Trader": "Прапор",
      "TraderId": "54cb50c76803fa8b248b4571",
      "QuestType": "Устранение"
    },
    "de": {
      "Name": "Ziel eliminieren",
      "ShortName": "Eliminieren",
      "Type": "QUEST",
      "Trader": "Prapor",
      "TraderId": "54cb50c76803fa8b248b4571",
      "QuestType": "Eliminierung"
    }
  }
}
```

The plugin will use the language you've selected in settings.

## Next Steps

- Read the **[.sptids File Format Guide](.sptids-File-Format-Guide)** for complete format documentation
- Learn about all **[Features](Features)** available in the plugin
- Check out **[Troubleshooting](Troubleshooting)** if you encounter issues
- Browse the **[FAQ](FAQ)** for common questions

## Need Help?

- Check the [Troubleshooting](Troubleshooting) page
- Look at [FAQ](FAQ)
- [Open an issue](https://github.com/madmanbeavisx/spt-id-highlighter/issues) on GitHub

Happy modding! 🎮
