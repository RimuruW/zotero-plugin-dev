# UI Components Reference

## Table of Contents
- [Adding Menu Items](#adding-menu-items)
- [Item Tree Columns](#item-tree-columns)
- [Item Pane Sections](#item-pane-sections)
- [Item Pane Info Rows](#item-pane-info-rows)
- [Creating Dialogs](#creating-dialogs)
- [PDF Reader Events](#pdf-reader-events)

## Adding Menu Items

### Right-click context menu

```typescript
ztoolkit.Menu.register("item", {
  tag: "menuitem",
  id: "myplugin-item-menu",
  label: getString("menuitem-label"),
  commandListener: (ev) => handleMenuClick(),
  icon: menuIcon,
});
```

### Menu with submenu

```typescript
ztoolkit.Menu.register("item", {
  tag: "menu",
  id: "myplugin-submenu",
  label: "My Submenu",
  children: [
    {
      tag: "menuitem",
      label: "Option 1",
      commandListener: () => option1(),
    },
    {
      tag: "menuseparator",
    },
    {
      tag: "menuitem",
      label: "Option 2",
      commandListener: () => option2(),
    },
  ],
});
```

## Item Tree Columns

```typescript
await Zotero.ItemTreeManager.registerColumns({
  pluginID: config.addonID,
  dataKey: "myColumn",
  label: "My Column",
  dataProvider: (item: Zotero.Item, dataKey: string) => {
    return item.getField("title").length.toString();
  },
  iconPath: "chrome://myplugin/content/icons/column.png",
});
```

## Item Pane Sections

```typescript
Zotero.ItemPaneManager.registerSection({
  paneID: "myplugin-section",
  pluginID: config.addonID,
  header: {
    l10nID: "myplugin-section-header",
    icon: "chrome://myplugin/content/icons/section.svg",
  },
  sidenav: {
    l10nID: "myplugin-section-sidenav",
    icon: "chrome://myplugin/content/icons/sidenav.svg",
  },
  onRender: ({ body, item, editable, tabType }) => {
    body.textContent = `Item ID: ${item?.id}`;
  },
});
```

## Item Pane Info Rows

```typescript
Zotero.ItemPaneManager.registerInfoRow({
  rowID: "myplugin-info-row",
  pluginID: config.addonID,
  label: { l10nID: "myplugin-row-label" },
  position: "afterCreators",
  editable: true,
  onGetData: ({ item }) => item.getField("title"),
  onSetData: ({ item, value }) => {
    item.setField("title", value);
    item.saveTx();
  },
});
```

## Creating Dialogs

```typescript
const dialog = new ztoolkit.Dialog(2, 1)
  .addCell(0, 0, {
    tag: "label",
    properties: { value: "Enter value:" },
  })
  .addCell(1, 0, {
    tag: "input",
    id: "dialog-input",
    attributes: { type: "text" },
  })
  .addButton("Confirm", "confirm")
  .addButton("Cancel", "cancel")
  .setDialogData({ inputValue: "" })
  .open("Dialog Title");

await dialog.dialogData.unloadLock?.promise;
if (dialog.dialogData._lastButtonId === "confirm") {
  const value = dialog.dialogData.inputValue;
}
```

## PDF Reader Events

### Text selection popup

```typescript
Zotero.Reader.registerEventListener(
  "renderTextSelectionPopup",
  (event) => {
    const { reader, doc, params, append } = event;
    const container = doc.createElement("div");
    container.textContent = "Custom action";
    container.addEventListener("click", () => {
      // Handle click
    });
    append(container);
  },
  config.addonID,
);
```

### Annotation context menu

```typescript
Zotero.Reader.registerEventListener(
  "createAnnotationContextMenu",
  (event) => {
    const { reader, params, append } = event;
    append({
      label: "My Action",
      onCommand() {
        const annotationIds = params.ids;
        // Handle annotation action
      },
    });
  },
  config.addonID,
);
```
