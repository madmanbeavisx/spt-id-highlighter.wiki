# Configuration

Learn how to customize SPT ID Highlighter to fit your workflow.

## Settings Location

Access plugin settings via:

**Windows/Linux:** `File → Settings → Tools → SPT ID Highlighter`
**macOS:** `IntelliJ IDEA → Preferences → Tools → SPT ID Highlighter`

Or use the shortcut: `Ctrl+Alt+S` (Windows/Linux) or `Cmd+,` (macOS), then navigate to **Tools → SPT ID Highlighter**.

## Language Settings

### Changing the Display Language

The plugin supports 17 languages for item tooltips. To change the language:

1. Open **Settings → Tools → SPT ID Highlighter**
2. Select your preferred language from the dropdown
3. Click **Apply** and **OK**
4. Hover over any ID to see tooltips in the new language

### Available Languages

| Language | Code | Native Name |
|----------|------|-------------|
| English | `en` | English |
| Russian | `ru` | Русский |
| German | `ge` | Deutsch |
| French | `fr` | Français |
| Spanish | `es` | Español |
| Spanish (Mexico) | `es-mx` | Español (México) |
| Polish | `pl` | Polski |
| Czech | `cz` | Čeština |
| Italian | `it` | Italiano |
| Japanese | `jp` | 日本語 |
| Korean | `kr` | 한국어 |
| Portuguese | `po` | Português |
| Romanian | `ro` | Română |
| Slovak | `sk` | Slovenčina |
| Turkish | `tu` | Türkçe |
| Hungarian | `hu` | Magyar |
| Chinese | `ch` | 中文 |

### Language Fallback

If an item doesn't have a translation in your selected language, the plugin will:
1. Try English (`en`) as fallback
2. Show the item ID if no translation exists

## Keyboard Shortcuts

### View Current Shortcuts

1. Go to **Settings → Keymap**
2. Search for "SPT ID Highlighter" or "MongoDB"
3. Expand **Plugins → SPT ID Highlighter**

### Customize Shortcuts

To change the MongoDB ID generator shortcut:

1. Go to **Settings → Keymap**
2. Search for "Generate MongoDB ObjectId"
3. Right-click on the action
4. Select **Add Keyboard Shortcut** or **Remove** existing shortcuts
5. Press your desired key combination
6. Click **OK**

**Default Shortcut:**
- Windows/Linux: `Ctrl+Shift+Alt+W`
- macOS: `Cmd+Shift+Alt+W`

**Suggested Alternatives:**
- `Ctrl+Alt+G` (Generate)
- `Ctrl+Shift+M` (MongoDB)
- `Alt+Insert` (like other generators)

### Resolving Shortcut Conflicts

If your shortcut conflicts with another action:

1. IntelliJ will show a warning when assigning
2. Choose "Leave" to keep both (not recommended)
3. Choose "Remove" to remove the conflicting shortcut
4. Or choose a different shortcut combination

## .sptids File Configuration

### File Loading Behavior

The plugin automatically:
- Scans your project for `.sptids` files on startup
- Reloads files when they change
- Merges custom items with the built-in database

### File Location

`.sptids` files can be placed:
- ✅ Project root directory
- ✅ Any subdirectory
- ✅ Multiple files in different locations
- ❌ Outside the project directory

### File Encoding

`.sptids` files should be:
- **Encoding:** UTF-8 (with or without BOM)
- **Line Endings:** LF (`\n`) or CRLF (`\r\n`)
- **Format:** Valid JSON

## Diagnostics

### Show Diagnostics

Access diagnostics via **Tools → SPT ID Highlighter: Show Diagnostics**

The diagnostics panel shows:
- Number of base items loaded
- Number of custom items from `.sptids` files
- Current language setting
- List of loaded `.sptids` files with paths

**Example Output:**
```
SPT ID Highlighter Diagnostics
===============================

Items loaded: 4,195
Custom items loaded: 47
Language: en

Loaded .sptids files:
- C:\Projects\MySPTMod\.sptids (42 items)
- C:\Projects\MySPTMod\quests\.sptids (5 items)
```

### Viewing Logs

For detailed error messages:

1. Go to **Help → Diagnostic Tools → Show Log in Explorer**
2. Open `idea.log` (most recent log file)
3. Search for "SPT" or "sptids" to find relevant entries

**Common Log Messages:**
```
INFO - SptDataService - Loading SPT data for language: en
INFO - SptDataService - Loaded 4195 base items
INFO - SptidsFileListener - Loaded 42 custom items from .sptids file
ERROR - SptidsFileListener - Failed to parse .sptids file: Unexpected token
```

## Performance Settings

The plugin is optimized for performance and doesn't require manual configuration. However, if you experience issues:

### Reducing Memory Usage

If you have a very large `.sptids` file (10,000+ items):
1. Split into multiple smaller files
2. Place them in subdirectories
3. Each file will be loaded separately

### Cache Management

The plugin caches item data for fast lookups. To clear the cache:
1. Restart your IDE
2. Or reload the project: **File → Invalidate Caches / Restart**

## Project-Specific Settings

Currently, settings are global (IDE-level) and not project-specific. This means:
- Language setting applies to all projects
- Keyboard shortcuts are the same across projects
- `.sptids` files are loaded per-project

## IDE Theme Integration

The plugin automatically adapts to your IDE theme:
- Tooltip styling matches your theme
- Highlighting uses standard IDE colors
- Links use theme-appropriate colors

No configuration needed!

## Advanced Configuration

### Custom Data Sources

Currently, the plugin supports:
- Built-in SPT database (bundled with plugin)
- Custom `.sptids` files

**Coming soon:**
- Import from SPT server database
- Custom data source URLs

### Excluded Directories

`.sptids` files in these directories are ignored:
- `node_modules/`
- `.git/`
- `build/`
- `dist/`
- IDE-excluded folders

To force inclusion, add the `.sptids` file outside these directories.

## Troubleshooting Configuration Issues

### Settings Not Saving

**Problem:** Language changes don't persist
**Solution:**
1. Click **Apply** before **OK**
2. Check that settings file is writable
3. Try **File → Invalidate Caches / Restart**

### Custom Items Not Loading

**Problem:** `.sptids` file not recognized
**Solution:**
1. Verify filename is exactly `.sptids` (with dot)
2. Check file is in project directory
3. Validate JSON syntax at [jsonlint.com](https://jsonlint.com)
4. Check logs for error messages
5. Use **Tools → SPT ID Highlighter: Show Diagnostics**

### Shortcut Not Working

**Problem:** Keyboard shortcut doesn't trigger
**Solution:**
1. Verify in **Settings → Keymap**
2. Check for conflicts with other plugins
3. Ensure editor window has focus
4. Try reassigning to a different key combination

## Resetting to Defaults

To reset all settings to defaults:

1. Close your IDE
2. Navigate to IDE config directory:
   - **Windows:** `%APPDATA%\JetBrains\<IDE><Version>\options`
   - **Linux:** `~/.config/JetBrains/<IDE><Version>/options`
   - **macOS:** `~/Library/Application Support/JetBrains/<IDE><Version>/options`
3. Delete `spt-id-highlighter.xml`
4. Restart your IDE

**Warning:** This will reset all plugin settings including custom keymaps.

## Export/Import Settings

To share settings across machines:

1. Go to **File → Manage IDE Settings → Export Settings**
2. Check **SPT ID Highlighter**
3. Choose export location
4. On other machine: **File → Manage IDE Settings → Import Settings**

## See Also

- [Getting Started](Getting-Started) - Initial setup
- [.sptids File Format Guide](.sptids-File-Format-Guide) - Custom item configuration
- [Troubleshooting](Troubleshooting) - Problem solving
- [FAQ](FAQ) - Common questions
