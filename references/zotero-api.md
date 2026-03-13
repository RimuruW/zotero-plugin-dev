# Zotero API Reference

## Table of Contents
- [Items](#items)
- [Collections](#collections)
- [Search](#search)
- [File Operations](#file-operations)
- [Attachments](#attachments)
- [Tags](#tags)
- [Library](#library)

## Items

```typescript
// Get item by ID
const item = Zotero.Items.get(itemID);

// Get multiple items
const items = Zotero.Items.get([id1, id2, id3]);

// Get selected items in main pane
const selected = ZoteroPane.getSelectedItems();

// Read fields
const title = item.getField("title");
const creators = item.getCreators();
const itemType = item.itemTypeID;

// Modify fields
item.setField("title", "New Title");
item.setCreators([{ firstName: "John", lastName: "Doe", creatorType: "author" }]);
await item.saveTx();

// Create new item
const newItem = new Zotero.Item("journalArticle");
newItem.setField("title", "My Article");
newItem.libraryID = Zotero.Libraries.userLibraryID;
await newItem.saveTx();

// Delete item
await item.eraseTx();

// Check item type
if (item.isRegularItem()) { /* not attachment/note */ }
if (item.isAttachment()) { /* is attachment */ }
if (item.isNote()) { /* is note */ }
```

## Collections

```typescript
// Get collection
const collection = Zotero.Collections.get(collectionID);

// Get child items
const items = collection.getChildItems();

// Get child collections
const subCollections = collection.getChildCollections();

// Add item to collection
collection.addItem(item.id);
await collection.saveTx();

// Create new collection
const newCollection = new Zotero.Collection();
newCollection.name = "My Collection";
newCollection.libraryID = Zotero.Libraries.userLibraryID;
await newCollection.saveTx();

// Get currently selected collection
const selected = ZoteroPane.getSelectedCollection();
```

## Search

```typescript
// Basic search
const search = new Zotero.Search();
search.libraryID = Zotero.Libraries.userLibraryID;
search.addCondition("title", "contains", "keyword");
search.addCondition("itemType", "is", "journalArticle");
const ids = await search.search();
const items = await Zotero.Items.getAsync(ids);

// Quick search (like search bar)
const ids = await Zotero.Search.search({
  libraryID: Zotero.Libraries.userLibraryID,
  query: "search term",
});
```

## File Operations

```typescript
// Read file contents
const contents = await Zotero.File.getContentsAsync(filePath);

// Write file contents
await Zotero.File.putContentsAsync(filePath, contents);

// Get data directory
const dataDir = Zotero.DataDirectory.dir;

// Get storage directory for attachment
const storagePath = Zotero.Attachments.getStorageDirectory(attachment).path;

// Check if file exists
const exists = await IOUtils.exists(filePath);
```

## Attachments

```typescript
// Get attachment file path
const path = await item.getFilePathAsync();

// Get parent item of attachment
const parent = Zotero.Items.get(attachment.parentItemID);

// Get all attachments of item
const attachments = item.getAttachments();
const attachmentItems = Zotero.Items.get(attachments);

// Import attachment
const attachmentID = await Zotero.Attachments.importFromFile({
  file: filePath,
  parentItemID: parentItem.id,
});

// Link attachment
const attachmentID = await Zotero.Attachments.linkFromFile({
  file: filePath,
  parentItemID: parentItem.id,
});
```

## Tags

```typescript
// Get item tags
const tags = item.getTags(); // [{tag: "name", type: 0}, ...]

// Add tag
item.addTag("myTag");
await item.saveTx();

// Remove tag
item.removeTag("myTag");
await item.saveTx();

// Check if item has tag
const hasTag = item.hasTag("myTag");
```

## Library

```typescript
// Get user library ID
const userLibraryID = Zotero.Libraries.userLibraryID;

// Get all libraries
const libraries = Zotero.Libraries.getAll();

// Get library by ID
const library = Zotero.Libraries.get(libraryID);

// Check library type
if (library.libraryType === "user") { /* user library */ }
if (library.libraryType === "group") { /* group library */ }
```
