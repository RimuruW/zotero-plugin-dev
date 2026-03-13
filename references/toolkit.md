# zotero-plugin-toolkit Utilities

The toolkit provides simplified APIs for common operations. For UI components (menus, dialogs), see `ui-components.md`.

## Setup

```typescript
import { ZoteroToolkit } from "zotero-plugin-toolkit";

const ztoolkit = new ZoteroToolkit();
```

## UI Element Creation

```typescript
// Create element with auto-cleanup tracking
ztoolkit.UI.appendElement({
  tag: "button",
  id: "myplugin-btn",
  namespace: "html",
  attributes: { label: "Click me" },
  listeners: [{ type: "click", listener: () => {} }],
}, parentElement);
```

## Keyboard Shortcuts

```typescript
ztoolkit.Keyboard.register(
  (ev, options) => {
    // Handle shortcut
  },
  {
    id: "myplugin-shortcut",
    key: "M",
    modifiers: "accel,shift", // accel = Cmd on Mac, Ctrl on Windows
  }
);
```

## Progress Windows

```typescript
const progress = new ztoolkit.ProgressWindow("Processing")
  .createLine({ text: "Loading...", progress: 0 })
  .show();

// Update progress
progress.changeLine({ text: "50% done", progress: 50 });

// Close when done
progress.close();
```

## Clipboard

```typescript
// Copy text to clipboard
ztoolkit.Clipboard.copyText("text to copy");

// Copy rich text (HTML)
ztoolkit.Clipboard.copyRichText("<b>Bold</b> text");
```

## File Picker

```typescript
// Open file picker
const path = await ztoolkit.FilePicker.open("open", "Select File", {
  filters: [["PDF Files", "*.pdf"]],
});

// Save file picker
const savePath = await ztoolkit.FilePicker.open("save", "Save As", {
  defaultString: "output.txt",
});
```

## Wait Utilities

```typescript
// Wait for reader to be ready
await ztoolkit.Wait.waitForReader(reader);

// Wait for condition
await ztoolkit.Wait.waitUntil(
  () => someCondition,
  1000,  // check interval (ms)
  30000  // timeout (ms)
);
```

## Patch (Monkey Patching)

```typescript
// Patch existing method
ztoolkit.Patch.patch(
  Zotero.Items,
  "get",
  "MyPlugin",
  (original) => function(id) {
    Zotero.debug("Items.get called with: " + id);
    return original.apply(this, arguments);
  }
);

// Unpatch
ztoolkit.Patch.unpatch(Zotero.Items, "get", "MyPlugin");
```

## Cleanup

```typescript
// Cleanup all registered elements, shortcuts, patches (call in shutdown)
ztoolkit.unregisterAll();
```
