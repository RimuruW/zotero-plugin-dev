# Preferences

## Default Preferences (prefs.js)

```javascript
pref("extensions.myplugin.enabled", true);
pref("extensions.myplugin.apiKey", "");
pref("extensions.myplugin.maxItems", 100);
```

## Working with Preferences

```typescript
// Get preference (global=true for custom plugin keys)
const enabled = Zotero.Prefs.get("extensions.myplugin.enabled", true);

// Set preference
Zotero.Prefs.set("extensions.myplugin.maxItems", 200, true);

// Observe preference changes
const observerID = Zotero.Prefs.registerObserver(
  "extensions.myplugin.enabled",
  (value) => {
    Zotero.debug(`Enabled changed to: ${value}`);
  },
  true,
);

// Unregister observer
Zotero.Prefs.unregisterObserver(observerID);
```

## Preference Pane (preferences.xhtml)

```xml
<linkset>
    <html:link rel="localization" href="myplugin.ftl"/>
</linkset>

<vbox>
    <groupbox>
        <label><html:h2>Settings</html:h2></label>
        <checkbox preference="extensions.myplugin.enabled"
                  data-l10n-id="myplugin-pref-enabled"/>
        <html:input type="number"
                    preference="extensions.myplugin.maxItems"/>
    </groupbox>
</vbox>
```

## Registering Preference Pane

```typescript
Zotero.PreferencePanes.register({
  pluginID: config.addonID,
  src: "content/preferences.xhtml",
  scripts: ["content/scripts/preferences.js"],
});
```
