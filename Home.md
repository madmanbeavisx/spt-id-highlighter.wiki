# SPT ID Highlighter Wiki

Welcome to the SPT ID Highlighter wiki! This plugin provides intelligent highlighting and documentation for SPT (Single Player Tarkov) item, quest, and trader IDs in JetBrains IDEs.

## Quick Links

- **[Getting Started](Getting-Started)** - Installation and first steps
- **[Features](Features)** - Complete feature overview
- **[.sptids File Format Guide](.sptids-File-Format-Guide)** - Custom item definition guide
- **[MongoDB ID Generator](Mongo-ID-Generator)** - Generate valid IDs instantly
- **[Configuration](Configuration)** - Customize the plugin
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

## Overview

SPT ID Highlighter is a JetBrains IDE plugin that enhances your SPT modding workflow by:

- 🔍 **Automatically detecting** and highlighting MongoDB ObjectIDs
- 📖 **Displaying rich tooltips** with item, quest, and trader information
- 🎯 **Supporting custom items** via `.sptids` files
- 🌍 **Multi-language support** for 17 languages
- ⚡ **Generating MongoDB IDs** with a simple keyboard shortcut

## Supported IDEs

- JetBrains Rider
- IntelliJ IDEA
- WebStorm
- PhpStorm
- PyCharm
- Any JetBrains IDE (version 2024.1+)

## Supported File Types

The plugin works with:
- TypeScript (`.ts`)
- JavaScript (`.js`)
- JSON (`.json`)
- And more!

## Quick Example

Hover over any SPT ID to see information:

```typescript
const prapor = "54cb50c76803fa8b248b4571"  // Hover to see: Prapor - Trader
```

Define custom items:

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

## Community

- [Report Issues](https://github.com/madmanbeavisx/spt-id-highlighter/issues)
- [Request Features](https://github.com/madmanbeavisx/spt-id-highlighter/issues/new)
- [View Changelog](https://github.com/madmanbeavisx/spt-id-highlighter/releases)

## Contributing

Contributions are welcome! Please see our [Contributing Guide](Contributing) for details.

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/madmanbeavisx/spt-id-highlighter/blob/master/LICENSE) file for details.
