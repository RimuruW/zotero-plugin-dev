# Zotero 7 Plugin Development Skill 🚀

A specialized **Skill** designed for AI coding assistants to provide expert guidance and deep domain knowledge in Zotero 7 plugin development.

## 🌟 Overview

Zotero 7 introduced significant architecture shifts, moving to a bootstrapped system based on Firefox 115. This skill empowers your AI assistant with the specific knowledge required to navigate these changes, ensuring high-quality, maintainable, and modern plugin development.

Based on best practices from the Zotero developer community, this skill covers the entire development lifecycle—from project initialization to advanced UI patching and API orchestration.

## 🛠️ Installation

### Recommended

The easiest way to install and manage this skill is using the [skills](https://skills.sh/) package manager.

```bash
# Install globally for all supported agents
npx skills add RimuruW/zotero-plugin-dev
```

### Manual Installation

If you prefer to install it manually into a specific agent's directory:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/RimuruW/zotero-plugin-dev.git ~/.agents/skills/zotero-plugin-dev
```

## 📖 How to Use

Once installed, the skill is automatically activated whenever you discuss Zotero development. You don't need to do anything special; simply use natural language.

**Trigger Keywords:**
`zotero plugin`, `zotero 7`, `bootstrap.js`, `zotero-plugin-toolkit`, `XUL`.

**Example Prompts:**
- *"How do I register a new menu item in Zotero 7?"*
- *"Help me migrate a legacy plugin to the bootstrapped architecture."*
- *"Create a TypeScript snippet to listen for item selection changes."*
- *"Explain how to use Fluent for localization in Zotero."*

## ✨ Key Knowledge Areas

| Area | Key Concepts |
|---|---|
| **Lifecycle** | `startup`, `shutdown`, `install`, `uninstall`, `MainWindowLoad` |
| **API** | `Zotero.Items`, `Zotero.Notifier`, `Zotero.Prefs`, `Zotero.Search` |
| **UI** | `XUL`, `XHTML`, `FTL`, Menu registering, Item Pane sections |
| **Tools** | `zotero-plugin-toolkit`, `zotero-plugin-template`, `zotero-types` |
| **Legacy** | Chrome registration, `manifest.json` (v2), Prefs migration |

## 📚 Detailed References

This skill includes comprehensive guides in the `references/` directory:

| Topic | Description | Code Example |
|---|---|---|
| **[Zotero API](references/zotero-api.md)** | Items, Collections, Tags, Search | `Zotero.Items.get(itemID)` |
| **[UI Components](references/ui-components.md)** | Menus, Columns, Reader Events | `ztoolkit.Menu.register(...)` |
| **[Toolkit](references/toolkit.md)** | Progress windows, Shortcuts | `ztoolkit.Keyboard.register(...)` |
| **[Localization](references/localization.md)** | Fluent (.ftl), Multi-language | `insertFTLIfNeeded(...)` |
| **[Preferences](references/preferences.md)** | Pref panes, Default preferences | `Zotero.PreferencePanes.register(...)` |
| **[Notifier](references/notifier.md)** | Event observers, Library monitoring | `Zotero.Notifier.registerObserver(...)` |

## 💻 Code Example (Skill-Enhanced)

Instead of generic boilerplate, this skill encourages idiomatic Zotero 7 code:

**Before (Guess/Legacy):**
```javascript
// Generic approach or legacy method
document.getElementById('zotero-itemmenu').appendChild(menuItem);
```

**After (Skill-Enhanced):**
```typescript
// Modern, idiomatic approach using zotero-plugin-toolkit
ztoolkit.Menu.register("item", {
  tag: "menuitem",
  label: "My Plugin Action",
  onCommand: () => {
    const selectedItems = ZoteroPane.getSelectedItems();
    // Logic here...
  },
});
```
