# Frequently Asked Questions

Common questions about SPT ID Highlighter.

## General Questions

### What is SPT ID Highlighter?

SPT ID Highlighter is a JetBrains IDE plugin that automatically detects and highlights SPT (Single Player Tarkov) MongoDB ObjectIDs in your code, providing rich tooltips with item, quest, and trader information.

### Which IDEs are supported?

All JetBrains IDEs version 2024.1 and later:
- JetBrains Rider
- IntelliJ IDEA (Ultimate, Community)
- WebStorm
- PhpStorm
- PyCharm
- GoLand
- RubyMine
- CLion
- And more!

### Is the plugin free?

Yes! SPT ID Highlighter is completely free and open source.

### Does it work offline?

Yes! The plugin works completely offline. All item data is bundled with the plugin, and no internet connection is required.

### Does the plugin collect any data?

No. The plugin doesn't collect, send, or store any telemetry data. Everything runs locally on your machine.

## Installation & Setup

### How do I install the plugin?

1. Open your IDE
2. Go to **Settings → Plugins → Marketplace**
3. Search for "SPT ID Highlighter"
4. Click **Install**
5. Restart your IDE

See [Getting Started](Getting-Started) for detailed instructions.

### Can I install it manually?

Yes! Download the `.zip` file from [GitHub Releases](https://github.com/madmanbeavisx/spt-id-highlighter/releases) and install via **Settings → Plugins → ⚙️ → Install Plugin from Disk**.

### Do I need to configure anything?

No! The plugin works out of the box. However, you can:
- Change the language for tooltips
- Customize keyboard shortcuts
- Add custom items via `.sptids` files

## Features & Usage

### What types of items does it recognize?

- Items (weapons, armor, etc.)
- Quests
- Traders
- Locations/Maps
- Ammunition
- Customization items
- And more!

### How do I see information about an ID?

Simply hover your mouse over any 24-character MongoDB ObjectID in your code. A tooltip will appear with detailed information.

### What information is shown in tooltips?

Depends on the item type:
- **Quests:** Name, trader, quest type, and links
- **Items:** Name, type, weight, flea status
- **Traders:** Name, currency, unlock status
- **Ammo:** Damage, penetration, armor damage
- **Locations:** Time limits, insurance, boss spawns

### Can I add custom items?

Yes! Create a `.sptids` file in your project with custom item definitions. See [.sptids File Format Guide](.sptids-File-Format-Guide) for details.

### How do I generate MongoDB IDs?

Press `Ctrl+Shift+Alt+W` (Windows/Linux) or `Cmd+Shift+Alt+W` (macOS) to generate valid MongoDB ObjectIDs. See [MongoDB ID Generator](MongoDB-ID-Generator) for more details.

## .sptids Files

### What is a .sptids file?

A JSON file that lets you define custom SPT items, quests, traders, and more. The plugin automatically loads these files and merges them with the built-in database.

### Where do I put .sptids files?

Anywhere in your project directory! The plugin will find them automatically.

### Can I have multiple .sptids files?

Yes! You can have as many as you want in different directories. All will be loaded and merged.

### What format should .sptids files use?

JSON format with specific structure. See [.sptids File Format](SPTIDS-File-Format) for complete documentation.

### Do .sptids files need to be in English?

No! You can add multiple languages. The plugin will use the language configured in settings.

### How do I know if my .sptids file loaded correctly?

Use **Tools → SPT ID Highlighter: Show Diagnostics** to see:
- Number of custom items loaded
- List of loaded `.sptids` files
- Any error messages

## Language Support

### What languages are supported?

17 languages:
- English, Russian, German, French, Spanish, Spanish (Mexico), Polish, Czech, Italian, Japanese, Korean, Portuguese, Romanian, Slovak, Turkish, Hungarian, and Chinese

### How do I change the language?

Go to **Settings → Tools → SPT ID Highlighter** and select your preferred language.

### Can I add translations to custom items?

Yes! Add multiple language blocks to your `.sptids` file entries. See [.sptids File Format](SPTIDS-File-Format) for examples.

### What happens if a translation is missing?

The plugin falls back to English, and if that's not available, shows the item ID.

## Technical Questions

### What is a MongoDB ObjectID?

A 24-character hexadecimal string used by MongoDB to uniquely identify documents. SPT uses these as IDs for items, quests, traders, etc.

### Are generated IDs guaranteed to be unique?

Yes! The generator creates valid MongoDB ObjectIDs that are guaranteed to be unique even when generated rapidly.

### How many items are in the built-in database?

The plugin includes 4,000+ items, quests, traders, and more from the base SPT game.

### Can I export the built-in database?

The database files are included in the plugin resources. However, they're optimized for the plugin's use. For raw SPT data, use the official SPT server files.

### Does the plugin support custom SPT mods?

Yes! Add any mod items to a `.sptids` file and they'll be recognized just like vanilla items.

## Performance

### Will the plugin slow down my IDE?

No. The plugin is optimized for performance with:
- Efficient caching
- Async operations
- Minimal memory footprint

### How many custom items can I add?

The plugin has been tested with 10,000+ custom items without issues. For best performance with very large files, split them into multiple smaller files.

### Does it work with large projects?

Yes! The plugin scales well with project size and doesn't impact overall IDE performance.

## Troubleshooting

### IDs aren't being highlighted. Why?

Common causes:
- ID is not exactly 24 hex characters
- ID not in database or `.sptids` files
- File type not supported

See [Troubleshooting](Troubleshooting) for detailed solutions.

### Tooltips aren't showing. What should I do?

Check:
- Quick documentation on hover is enabled (**Settings → Editor → Code Editing**)
- Plugin is enabled (**Settings → Plugins**)
- Try a known ID like `54cb50c76803fa8b248b4571` (Prapor)

### My .sptids file isn't loading. Help!

Verify:
- Filename is exactly `.sptids` (with dot)
- File is valid JSON ([validate here](https://jsonlint.com))
- File is in project directory
- Check **Tools → SPT ID Highlighter: Show Diagnostics**

### The keyboard shortcut doesn't work. Why?

Check:
- Shortcut is assigned (**Settings → Keymap → Generate MongoDB ObjectId**)
- No conflicts with other actions
- Editor window has focus

## Development

### Is the plugin open source?

Yes! The source code is available on [GitHub](https://github.com/madmanbeavisx/spt-id-highlighter).

### Can I contribute?

Absolutely! See the [Contributing](Contributing) guide for details on:
- Reporting bugs
- Requesting features
- Submitting pull requests
- Updating translations

### How do I report a bug?

[Open an issue on GitHub](https://github.com/madmanbeavisx/spt-id-highlighter/issues/new) with:
- Description of the problem
- Steps to reproduce
- IDE and plugin version
- Relevant logs

### Can I request a feature?

Yes! [Open a feature request](https://github.com/madmanbeavisx/spt-id-highlighter/issues/new) on GitHub.

### How often is the plugin updated?

Updates are released as needed for:
- Bug fixes
- New features
- SPT database updates
- IDE compatibility

## Compatibility

### Does it work with the latest SPT version?

The plugin is updated regularly to stay current with SPT releases. Check [releases](https://github.com/madmanbeavisx/spt-id-highlighter/releases) for the latest version.

### What if I'm using an older SPT version?

The plugin works with all SPT versions. Add any missing items to a `.sptids` file.

### Does it work with SPT mods?

Yes! The plugin works with any SPT setup. Add mod items to `.sptids` files for full support.

### Can I use it for non-SPT projects?

While designed for SPT, the plugin will work with any project using MongoDB ObjectIDs. However, tooltips will only show for known SPT items or items in `.sptids` files.

## Comparison with Other Tools

### How is this different from looking up IDs manually?

SPT ID Highlighter provides:
- Instant tooltips on hover (no need to search)
- Visual highlighting of known IDs
- Works offline
- Integrated into your IDE
- MongoDB ID generator

### Can I still use SPT wiki/documentation?

Yes! The plugin includes links to wiki pages for more details. It's meant to complement, not replace, external documentation.

### Does this replace .sptids files?

No! The plugin *uses* `.sptids` files as a way to add custom items. It enhances your workflow by providing tooltips for items defined in these files.

## Tips & Best Practices

### What's the best way to organize .sptids files?

Recommended structure:
```
project/
├── .sptids              # Traders and main quests
├── quests/
│   └── .sptids          # Additional quests
└── items/
    └── .sptids          # Custom items
```

### Should I commit .sptids files to git?

Yes! `.sptids` files are part of your mod's definition and should be version controlled.

### How do I share custom items with others?

Simply share your `.sptids` file. Anyone with the plugin can use it by placing it in their project.

### Any tips for creating quests?

1. Generate all IDs first (quest, conditions, rewards)
2. Add to `.sptids` file with descriptive names
3. Use in your quest JSON
4. Hover to verify everything is linked correctly

## Getting Help

### Where can I get more help?

1. Check this [FAQ](FAQ)
2. Read [Troubleshooting](Troubleshooting)
3. Review [Getting Started](Getting-Started)
4. [Open an issue](https://github.com/madmanbeavisx/spt-id-highlighter/issues) on GitHub

### Is there a community Discord/forum?

For SPT general help, check the [SPT community forums](https://dev.sp-tarkov.com/). For plugin-specific issues, use [GitHub Issues](https://github.com/madmanbeavisx/spt-id-highlighter/issues).

### How can I support the project?

- ⭐ Star the [GitHub repository](https://github.com/madmanbeavisx/spt-id-highlighter)
- 🐛 Report bugs
- 💡 Suggest features
- 📝 Improve documentation
- 🔧 Contribute code
- 📢 Share with other SPT modders

## Future Plans

### What features are planned?

Upcoming features:
- Quick navigation to item definitions
- Code completion for SPT IDs
- .sptids file validation and linting
- Auto-import from SPT server database
- Tooltip theme customization

### Can I suggest a feature?

Yes! [Open a feature request](https://github.com/madmanbeavisx/spt-id-highlighter/issues/new) on GitHub.

### When will [feature] be added?

Check the [GitHub Issues](https://github.com/madmanbeavisx/spt-id-highlighter/issues) page for feature status and roadmap.

---

**Question not answered?** [Ask on GitHub](https://github.com/madmanbeavisx/spt-id-highlighter/issues/new)!
