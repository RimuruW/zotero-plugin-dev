---
name: zotero-plugin-dev
description: |
  Zotero 7 plugin development with bootstrapped architecture, TypeScript, and zotero-plugin-toolkit.
  Use when: (1) Creating new Zotero plugins from template, (2) Adding UI components (menus, columns,
  item pane sections, dialogs), (3) Handling lifecycle events (startup/shutdown/window hooks),
  (4) Working with Zotero APIs (items, collections, notifier, preferences), (5) Implementing
  PDF reader integrations, (6) Adding localization with Fluent (.ftl), (7) Debugging Zotero plugins.
  Triggers: "zotero plugin", "zotero addon", "zotero 7", "bootstrap.js", "zotero-plugin-toolkit",
  "Zotero.ItemTreeManager", "Zotero.ItemPaneManager", "Zotero.Notifier", "Zotero.Prefs", "XUL", "XHTML".
---

# Zotero 7 Plugin Development Skill

## Overview

Zotero 7 is based on Firefox 115 (Mozilla platform upgrade from Firefox 60). Plugins use a **bootstrapped architecture** that allows enable/disable without restart. Key technologies:

- **manifest.json**: WebExtension-style manifest
- **bootstrap.js**: Lifecycle and window hooks
- **TypeScript**: Recommended via zotero-plugin-template
- **Fluent (.ftl)**: Localization system
- **zotero-plugin-toolkit**: Utility library for modern development

## Quick Start with Template

```bash
# 1. Use GitHub template: https://github.com/windingwind/zotero-plugin-template
git clone https://github.com/YOUR_USERNAME/YOUR_PLUGIN_NAME.git
cd YOUR_PLUGIN_NAME

# 2. Install dependencies and configure
npm install
cp .env.example .env
# Edit package.json: name, version, description, config.addonID
# Edit .env: ZOTERO_BIN, ZOTERO_PROFILE

# 3. Development
npm start      # Hot reload development
npm run build  # Production build (.xpi)
npm run release # Version bump and release
```

## Project Structure

```
plugin-root/
├── addon/
│   ├── bootstrap.js          # Entry point called by Zotero
│   ├── manifest.json          # Plugin metadata
│   ├── prefs.js               # Default preferences
│   ├── content/
│   │   ├── icons/             # Plugin icons
│   │   ├── preferences.xhtml  # Preferences UI
│   │   └── zoteroPane.css     # Styles
│   └── locale/
│       ├── en-US/addon.ftl    # English localization
│       └── zh-CN/addon.ftl    # Chinese localization
├── src/
│   ├── index.ts               # Bootstrap entry
│   ├── addon.ts               # Main Addon class
│   ├── hooks.ts               # Lifecycle hooks
│   ├── modules/               # Feature modules
│   └── utils/
│       ├── ztoolkit.ts        # Toolkit instance
│       └── locale.ts          # Localization utilities
├── typings/global.d.ts        # TypeScript definitions
└── package.json               # NPM config & plugin metadata
```

## manifest.json

```json
{
  "manifest_version": 2,
  "name": "My Plugin",
  "version": "1.0.0",
  "description": "Plugin description",
  "author": "Your Name",
  "icons": {
    "48": "content/icons/favicon.png",
    "96": "content/icons/favicon@2x.png"
  },
  "applications": {
    "zotero": {
      "id": "myplugin@yourdomain.org",
      "update_url": "https://your-domain.com/updates.json",
      "strict_min_version": "7.0",
      "strict_max_version": "7.1.*"
    }
  }
}
```

## updates.json (Update Manifest)

For plugin distribution, create an update manifest:

```json
{
  "addons": {
    "myplugin@yourdomain.org": {
      "updates": [
        {
          "version": "1.0.0",
          "update_link": "https://your-domain.com/myplugin-1.0.0.xpi",
          "update_hash": "sha256:abc123...",
          "applications": { "zotero": { "strict_min_version": "7.0" } }
        }
      ]
    }
  }
}
```

Generate hash: `shasum -a 256 myplugin.xpi`

## bootstrap.js (Lifecycle Entry)

```javascript
var chromeHandle;

async function startup({ id, version, rootURI }, reason) {
  await Zotero.initializationPromise;

  // Register chrome resources
  var aomStartup = Cc["@mozilla.org/addons/addon-manager-startup;1"]
    .getService(Ci.amIAddonManagerStartup);
  var manifestURI = Services.io.newURI(rootURI + "manifest.json");
  chromeHandle = aomStartup.registerChrome(manifestURI, [
    ["content", "myplugin", "content/"],
  ]);

  // Load and initialize plugin
  Services.scriptloader.loadSubScript(rootURI + "content/scripts/index.js");
  Zotero.MyPlugin.hooks.onStartup();
}

function shutdown({ id, version, rootURI }, reason) {
  if (reason === APP_SHUTDOWN) return;
  Zotero.MyPlugin.hooks.onShutdown();
  chromeHandle?.destruct();
  chromeHandle = null;
}

function onMainWindowLoad({ window }) {
  Zotero.MyPlugin.hooks.onMainWindowLoad(window);
}

function onMainWindowUnload({ window }) {
  Zotero.MyPlugin.hooks.onMainWindowUnload(window);
}

function install(data, reason) {}
function uninstall(data, reason) {}
```

## Lifecycle Hooks Pattern

```typescript
// src/hooks.ts
export default {
  async onStartup() {
    // Initialize for all existing windows
    await Promise.all(
      Zotero.getMainWindows().map((win) => onMainWindowLoad(win)),
    );

    // Register notifier, preferences, shortcuts
    Zotero.Notifier.registerObserver(observer, ["item", "tab"], "myPlugin");
    Zotero.PreferencePanes.register({ pluginID, src, scripts });
    ztoolkit.Keyboard.register(callback, { id, key, modifiers });
  },

  onMainWindowLoad(win: Window) {
    // Add UI elements: stylesheets, menus, etc.
    win.MozXULElement.insertFTLIfNeeded("myplugin.ftl");
    ztoolkit.Menu.register("item", { ... });
  },

  onMainWindowUnload(win: Window) {
    ztoolkit.unregisterAll();
  },

  onShutdown() {
    ztoolkit.unregisterAll();
    addon.data.alive = false;
    delete Zotero[config.addonInstance];
  },

  onNotify(event: string, type: string, ids: number[], extraData: object) {
    // Handle item/collection/file events
  },
};
```

## Debugging

```bash
# Start Zotero with debugging
/path/to/zotero -ZoteroDebugText -jsconsole -purgecaches
```

```typescript
Zotero.debug("My debug message");
Zotero.getMainWindow().console.log("DevTools visible");
// Tools -> Developer -> Run JavaScript
```

## Important Notes

### Browser Storage NOT Supported
```typescript
// NEVER use these - will fail
localStorage.setItem("key", "value");
sessionStorage.setItem("key", "value");

// Use Zotero.Prefs instead
Zotero.Prefs.set("extensions.myplugin.data", value, true);
```

### Global Variables Available
- In bootstrap.js: `Zotero`, `Services`, `Cc`, `Ci`, `APP_STARTUP`, `APP_SHUTDOWN`, etc.
- In plugin code: `Zotero`, `ZoteroPane`, `Zotero_Tabs`, `window`, `document`, `rootURI`, `addon`, `ztoolkit`

### Window Lifecycle
Main windows can open/close multiple times (especially on macOS). Always:
1. Register UI in `onMainWindowLoad()`
2. Cleanup in `onMainWindowUnload()`
3. Track elements for cleanup

### Common Pitfalls

- **Use `registerColumns` (plural)** - Not `registerColumn`. Returns the actual `dataKey`.
- **Always `await Zotero.initializationPromise`** in `startup()` before accessing Zotero APIs.
- **Check `win.ZoteroPane`** existence before adding UI to windows.
- **Track all DOM elements with IDs** for cleanup - use an array to store element IDs.
- **Prefix all l10n IDs** with plugin name to avoid conflicts (e.g., `myplugin-menu-label`).
- **Use `?.remove()` pattern** for safe element removal in cleanup.
- **Never skip cleanup on `APP_SHUTDOWN`** - still cleanup `chromeHandle`.

---

## Detailed References

For specific implementation details, read the appropriate reference file:

| Topic | Reference File | When to Read |
|-------|----------------|--------------|
| UI Components | `references/ui-components.md` | Adding menus, columns, pane sections, dialogs, PDF reader events |
| Zotero API | `references/zotero-api.md` | Working with items, collections, search, files, attachments, tags |
| Localization | `references/localization.md` | Implementing multi-language support with Fluent |
| Preferences | `references/preferences.md` | Adding plugin settings and preference panes |
| Notifications | `references/notifier.md` | Responding to item/collection/file changes |
| Toolkit | `references/toolkit.md` | Shortcuts, progress windows, clipboard, file picker, patching |

---

## Resources

- **Official Template**: https://github.com/windingwind/zotero-plugin-template
- **Plugin Toolkit**: https://github.com/windingwind/zotero-plugin-toolkit
- **Toolkit Docs**: https://windingwind.github.io/zotero-plugin-toolkit/
- **Zotero Types**: https://github.com/windingwind/zotero-types
- **Zotero Source**: https://github.com/zotero/zotero
- **Sample Plugin**: https://github.com/zotero/make-it-red
- **Developer Forum**: https://groups.google.com/g/zotero-dev
- **Fluent Syntax**: https://projectfluent.org/fluent/guide/
