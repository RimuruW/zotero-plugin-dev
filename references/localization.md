# Localization with Fluent

## File Structure

```
addon/locale/
├── en-US/addon.ftl
├── zh-CN/addon.ftl
└── fr-FR/addon.ftl
```

## Fluent Syntax (.ftl files)

```fluent
# addon/locale/en-US/addon.ftl
myplugin-menu-label = My Plugin Menu
myplugin-section-header =
    .label = My Section

myplugin-welcome = Welcome, { $name }!

myplugin-item-count =
    { $count ->
        [one] { $count } item
       *[other] { $count } items
    }
```

## Using in Code

### Load Fluent file in window

```typescript
window.MozXULElement.insertFTLIfNeeded("myplugin.ftl");
```

### Set localization on element

```typescript
document.l10n.setAttributes(element, "myplugin-welcome", { name: "User" });
```

### Get formatted string

```typescript
const msg = await document.l10n.formatValue("myplugin-welcome", {
  name: "User",
});
```

### Outside window context

```typescript
const l10n = new Localization(["myplugin.ftl"]);
const caption = await l10n.formatValue("myplugin-menu-label");
```
