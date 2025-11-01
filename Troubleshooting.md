Common issues and their solutions for SPT ID Highlighter.

## IDs Not Being Highlighted

### Problem: MongoDB IDs in my code aren't being highlighted

**Possible Causes:**
1. ID is not exactly 24 hexadecimal characters
2. ID is not in the built-in database or `.sptids` files
3. File type not supported
4. Plugin not properly installed

**Solutions:**

**Check ID Format:**
```javascript
// ✅ Valid - 24 hex characters
"54cb50c76803fa8b248b4571"

// ❌ Invalid - too short
"54cb50c7680"

// ❌ Invalid - contains non-hex characters
"54cb50c76803fa8b248b456g"
```

**Verify ID exists:**
1. Check if ID is in SPT database
2. Add to `.sptids` file if custom
3. Use **Tools → SPT ID Highlighter: Show Diagnostics** to verify item count

**Check file type:**
- Plugin works in: `.ts`, `.tsx`, `.js`, `.jsx`, `.json`, `.txt`
- Verify your file extension is supported

**Reinstall plugin:**
1. Go to **Settings → Plugins**
2. Uninstall SPT ID Highlighter
3. Restart IDE
4. Reinstall from Marketplace

## Tooltips Not Appearing

### Problem: Hovering over IDs doesn't show tooltips

**Solutions:**

**Enable Quick Documentation:**
1. Go to **Settings → Editor → Code Editing**
2. Ensure "Show quick documentation on hover" is enabled
3. Adjust hover delay if needed (default: 500ms)

**Check Documentation Provider:**
1. Go to **Settings → Editor → General → Code Completion**
2. Ensure "Show documentation popup" is checked

**Verify Plugin is Active:**
1. Check **Settings → Plugins**
2. Ensure SPT ID Highlighter is enabled (checkbox checked)
3. Restart IDE if you just enabled it

**Test with Known ID:**
Try hovering over a well-known ID like `"54cb50c76803fa8b248b4571"` (Prapor)

## Custom Items (.sptids) Issues

### Problem: My .sptids file isn't being loaded

**Solutions:**

**Verify Filename:**
- Must be exactly `.sptids` (with the leading dot)
- Not `sptids.json` or `items.sptids`

**Check File Location:**
- Must be inside your project directory
- Not in excluded folders (node_modules, .git, build, dist)

**Validate JSON Syntax:**
1. Copy file contents
2. Paste into [jsonlint.com](https://jsonlint.com)
3. Fix any reported errors

**Common JSON Errors:**
```json
// ❌ Trailing comma
{
  "id1": { ... },
  "id2": { ... },  // Remove this comma!
}

// ✅ No trailing comma
{
  "id1": { ... },
  "id2": { ... }
}
```

**Check Logs:**
1. **Help → Diagnostic Tools → Show Log in Explorer**
2. Open `idea.log`
3. Search for "sptids" or "Failed to load"
4. Look for error messages

**Verify Loading:**
1. **Tools → SPT ID Highlighter: Show Diagnostics**
2. Check "Custom items loaded" count
3. See list of loaded `.sptids` files

### Problem: Some items from .sptids work, others don't

**Solutions:**

**Check Required Fields:**
Every item must have:
- `Name` (required)
- `ShortName` (required)
- `Type` (required)

```json
// ❌ Missing required fields
{
  "672419a8d4f7b3c2e8a91f23": {
    "en": {
      "Name": "My Quest"
      // Missing ShortName and Type!
    }
  }
}

// ✅ All required fields
{
  "672419a8d4f7b3c2e8a91f23": {
    "en": {
      "Name": "My Quest",
      "ShortName": "My Quest",
      "Type": "QUEST"
    }
  }
}
```

**Verify Field Capitalization:**
Field names are case-sensitive:
```json
// ❌ Wrong case
"type": "quest"

// ✅ Correct case
"Type": "QUEST"
```

## MongoDB ID Generator Issues

### Problem: Keyboard shortcut doesn't work

**Solutions:**

**Check Keybinding:**
1. **Settings → Keymap**
2. Search for "Generate MongoDB ObjectId"
3. Verify shortcut is assigned
4. Check for conflicts

**Resolve Conflicts:**
If another action uses the same shortcut:
1. Right-click the action in Keymap
2. Select "Add Keyboard Shortcut"
3. Choose a different combination

**Verify Editor Focus:**
- Ensure an editor window is focused (not project view or terminal)
- Click inside an editor before trying the shortcut

**Try Alternative:**
Right-click in editor → **Generate MongoDB ObjectId**

### Problem: Generating wrong number of IDs

**Solution:**

**For Single ID:**
- Ensure no text is selected
- Place cursor where you want the ID

**For Multiple IDs:**
- Select the entire lines (including newlines)
- Count should match number of lines selected

**Confirmation Dialog:**
If generating more than 10, you'll see a confirmation. This is normal.

## Language/Translation Issues

### Problem: Tooltips showing wrong language

**Solutions:**

**Change Language:**
1. **Settings → Tools → SPT ID Highlighter**
2. Select correct language
3. Click **Apply** and **OK**

**Verify Language Setting:**
**Tools → SPT ID Highlighter: Show Diagnostics** shows current language

**Check Item Has Translation:**
Not all custom items have all languages. If missing, plugin falls back to English.

### Problem: Custom items not showing in my language

**Solution:**

Add your language to `.sptids` file:
```json
{
  "672419a8d4f7b3c2e8a91f23": {
    "en": {
      "Name": "My Quest",
      "ShortName": "Quest",
      "Type": "QUEST"
    },
    "ru": {
      "Name": "Мой квест",
      "ShortName": "Квест",
      "Type": "QUEST"
    }
  }
}
```

## Performance Issues

### Problem: IDE becomes slow with plugin enabled

**Solutions:**

**Split Large .sptids Files:**
If you have 10,000+ items in one file:
1. Split into multiple smaller files
2. Organize by type (quests, items, traders)

**Check File Count:**
Too many `.sptids` files can slow down loading:
- Recommended: 1-5 files
- If more: consolidate related items

**Disable Plugin Temporarily:**
1. **Settings → Plugins**
2. Uncheck SPT ID Highlighter
3. Restart IDE
4. Test performance

**Clear Caches:**
1. **File → Invalidate Caches / Restart**
2. Select "Invalidate and Restart"

## Installation Issues

### Problem: Plugin won't install from Marketplace

**Solutions:**

**Check IDE Version:**
- Plugin requires version 2024.1 or later
- Update your IDE if older

**Manual Installation:**
1. Download from [GitHub Releases](https://github.com/MadManBeavis/spt-id-highlighter/releases)
2. **Settings → Plugins → ⚙️ → Install Plugin from Disk**
3. Select downloaded `.zip` file

**Clear Plugin Cache:**
1. Close IDE
2. Delete plugin cache directory
3. Restart IDE
4. Reinstall

### Problem: Plugin installed but not appearing

**Solutions:**

**Verify Installation:**
1. **Settings → Plugins**
2. Search for "SPT ID Highlighter"
3. Ensure checkbox is checked (enabled)

**Restart IDE:**
Sometimes requires a restart to fully load

**Check Logs:**
1. **Help → Show Log in Explorer**
2. Look for plugin loading errors

## Error Messages

### "Failed to load .sptids file"

**Cause:** Invalid JSON syntax in `.sptids` file

**Solution:**
1. Check logs for specific error
2. Validate JSON at [jsonlint.com](https://jsonlint.com)
3. Fix syntax errors
4. Save file and reload project

### "Invalid MongoDB ObjectID format"

**Cause:** ID is not 24 hexadecimal characters

**Solution:**
- Use the ID generator: `Ctrl+Shift+Alt+W`
- Or verify ID manually: must be exactly 24 characters (0-9, a-f)

### "Cannot find .sptids file"

**Cause:** File moved or deleted

**Solution:**
1. Verify file exists in project directory
2. Check file hasn't been excluded
3. Reload project: **File → Reload All from Disk**

## Getting Help

### Check Diagnostics

**Tools → SPT ID Highlighter: Show Diagnostics**

Provides:
- Item counts
- Loaded files
- Current configuration

### View Logs

**Help → Diagnostic Tools → Show Log in Explorer**

Search for:
- "SPT" - General plugin messages
- "sptids" - .sptids file loading
- "ERROR" - Error messages

### Report an Issue

If problems persist:

1. Gather information:
   - IDE version and type (Rider, IntelliJ, etc.)
   - Plugin version
   - Error messages from logs
   - Example `.sptids` file (if applicable)

2. [Open an issue on GitHub](https://github.com/MadManBeavis/spt-id-highlighter/issues/new)

3. Include:
   - Description of problem
   - Steps to reproduce
   - Expected vs actual behavior
   - Logs and diagnostics

## Common Questions

### Q: Why aren't vanilla SPT IDs highlighted?

**A:** Known IDs are highlighted. Unknown IDs might be:
- From a newer SPT version
- From mods
- Custom IDs

Add them to `.sptids` file to enable highlighting.

### Q: Can I use the plugin offline?

**A:** Yes! The plugin works completely offline. All data is bundled with the plugin.

### Q: How often is the built-in database updated?

**A:** The database is updated with each plugin release. Check [releases](https://github.com/MadManBeavis/spt-id-highlighter/releases) for update frequency.

### Q: Can I contribute to the database?

**A:** Yes! See [Contributing](Contributing) guide.

## Still Having Issues?

1. Check [FAQ](FAQ) for more common questions
2. Review [Getting Started](Getting-Started) guide
3. [Open an issue](https://github.com/MadManBeavis/spt-id-highlighter/issues) on GitHub
4. Join SPT community forums for general SPT help

## See Also

- [Configuration](Configuration) - Customize settings
- [.sptids File Format](SPTIDS-File-Format) - File format reference
- [FAQ](FAQ) - Frequently asked questions
- [Getting Started](Getting-Started) - Basic setup
