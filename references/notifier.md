# Notification System

## Registering Observer

```typescript
const observerID = Zotero.Notifier.registerObserver(
  {
    notify: (event, type, ids, extraData) => {
      if (type === "item") {
        switch (event) {
          case "add":
            handleItemsAdded(ids);
            break;
          case "modify":
            handleItemsModified(ids);
            break;
          case "delete":
            handleItemsDeleted(ids);
            break;
        }
      }
    },
  },
  ["item", "collection", "file"],
  "myPlugin",
);

// Unregister in shutdown
Zotero.Notifier.unregisterObserver(observerID);
```

## Available Events

`add`, `modify`, `delete`, `move`, `remove`, `trash`, `select`, `open`, `close`

## Available Types

`collection`, `search`, `item`, `file`, `collection-item`, `item-tag`, `tag`, `setting`, `group`, `trash`, `feed`, `feedItem`, `tab`
