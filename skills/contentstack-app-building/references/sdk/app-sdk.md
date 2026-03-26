# Contentstack App SDK Reference

Complete API reference for `@contentstack/app-sdk` — the SDK for building Contentstack marketplace apps that run inside the CMS UI.

## Installation

```bash
npm install @contentstack/app-sdk
```

## Initialization

```typescript
import ContentstackAppSDK from "@contentstack/app-sdk";

const sdk = await ContentstackAppSDK.init();
```

`init()` returns `Promise<ContentstackAppSDK>`. Must be called inside a component mounted within a Contentstack UI location iframe.

### SDK Properties

| Property | Type | Description |
|----------|------|-------------|
| `location` | `UILocation` | Access to all UI location objects |
| `region` | `string` | Contentstack region: `"NA"`, `"EU"`, `"AU"` |
| `version` | `number` | Current installed app version |

### SDK Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `getConfig()` | `Promise<{ configuration, serverConfiguration }>` | Get app installation configuration |

---

## UI Locations

Each app registers for one or more UI locations. After `init()`, access the active location via `sdk.location.<LocationName>`. Only one location is active at a time.

### Location Availability

| Location | Route | Available Objects |
|----------|-------|-------------------|
| `CustomField` | `/custom-field` | Stack, Frame, Field, Entry, fieldConfig |
| `SidebarWidget` | `/entry-sidebar` | Entry, Stack |
| `AppConfigWidget` | `/app-configuration` | Stack, installation |
| `DashboardWidget` | `/stack-dashboard` | Stack, Frame |
| `FullPage` | `/full-page` | Stack |
| `GlobalFullPageLocation` | `/global-full-page` | currentOrganization |
| `AssetSidebarWidget` | `/asset-sidebar` | currentAsset |
| `FieldModifierLocation` | `/field-modifier` | Entry, Stack, Frame, Field |
| `ContentTypeSidebarWidget` | `/content-type-sidebar` | currentContentType |
| `RTELocation` | — | Entry |

---

## CustomField Location

Used to create custom input fields in content types.

```typescript
const customField = sdk.location.CustomField;
```

### Available Objects

- `customField.field` — [Field object](#field-object)
- `customField.entry` — [Entry object](#entry-object)
- `customField.frame` — [Frame object](#frame-object)
- `customField.stack` — [Stack object](#stack-object)
- `customField.fieldConfig` — Field configuration (type, settings from content type builder)

### Example: Custom Field

```typescript
const sdk = await ContentstackAppSDK.init();
const customField = sdk.location.CustomField;

// Read current field value
const value = await customField.field.getData();

// Update field value
await customField.field.setData({ key: "value" });

// Set iframe height
await customField.frame.updateHeight(450);

// Listen for changes
customField.field.onChange((data) => {
  console.log("Field data changed:", data);
});
```

---

## SidebarWidget Location

Adds a panel to the entry editor sidebar.

```typescript
const sidebar = sdk.location.SidebarWidget;
```

### Available Objects

- `sidebar.entry` — [Entry object](#entry-object)
- `sidebar.stack` — [Stack object](#stack-object)

### Example: Entry Sidebar

```typescript
const sdk = await ContentstackAppSDK.init();
const sidebar = sdk.location.SidebarWidget;

// Get entry data
const entryData = sidebar.entry.getData();
const contentType = sidebar.entry.content_type;
const locale = sidebar.entry.locale;

// Listen for entry saves
sidebar.entry.onSave(() => {
  console.log("Entry saved");
});

// Get a specific field and update it
const field = sidebar.entry.getField("title");
await field.setData("New Title");
```

---

## AppConfigWidget Location

The app configuration/settings page shown when installing or configuring the app.

```typescript
const appConfig = sdk.location.AppConfigWidget;
```

### Available Objects

- `appConfig.stack` — [Stack object](#stack-object)
- `appConfig.installation` — Installation data manager

### Installation API

| Method | Returns | Description |
|--------|---------|-------------|
| `getInstallationData()` | `Promise<{ configuration, serverConfiguration }>` | Get saved installation config |
| `setInstallationData(data)` | `Promise<void>` | Save installation config |
| `setValidity(isValid)` | `void` | Enable/disable the Save button |

### Example: App Configuration

```typescript
const sdk = await ContentstackAppSDK.init();
const appConfig = sdk.location.AppConfigWidget;

// Read existing configuration
const { configuration, serverConfiguration } = await appConfig.installation.getInstallationData();

// Save configuration
await appConfig.installation.setInstallationData({
  configuration: {
    apiKey: "stack-api-key",
    region: "NA",
  },
  serverConfiguration: {
    secretToken: "server-only-secret",
  },
});

// Control Save button state
appConfig.installation.setValidity(true);  // enable Save
appConfig.installation.setValidity(false); // disable Save
```

**Important:** `configuration` is readable by the frontend app. `serverConfiguration` is only accessible server-side (webhooks, serverless functions). Store secrets in `serverConfiguration`.

---

## DashboardWidget Location

Adds a widget to the stack dashboard.

```typescript
const dashboard = sdk.location.DashboardWidget;
```

### Available Objects

- `dashboard.stack` — [Stack object](#stack-object)
- `dashboard.frame` — [Frame object](#frame-object)

### Example: Dashboard Widget

```typescript
const sdk = await ContentstackAppSDK.init();
const dashboard = sdk.location.DashboardWidget;

// Disable auto-resizing for fixed-height dashboard
dashboard.frame.disableAutoResizing();
await dashboard.frame.updateHeight(722);

// Enable resize button (user can maximize/minimize)
dashboard.frame.enableResizing();

// Listen for resize events
dashboard.frame.onDashboardResize((isMaximized) => {
  console.log("Dashboard maximized:", isMaximized);
});
```

---

## FullPage Location

A full-page app within a stack.

```typescript
const fullPage = sdk.location.FullPage;
```

### Available Objects

- `fullPage.stack` — [Stack object](#stack-object)

---

## GlobalFullPageLocation

An organization-level full-page app (not scoped to a single stack).

```typescript
const globalPage = sdk.location.GlobalFullPageLocation;
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `currentOrganization` | `{ name: string, uid: string }` | Current organization details |

---

## AssetSidebarWidget Location

Adds a panel to the asset editor sidebar.

```typescript
const assetSidebar = sdk.location.AssetSidebarWidget;
```

### Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `getData()` | `Promise<object>` | Get current asset data (title, URL, etc.) |
| `setData(asset)` | `Promise<void>` | Update asset data |
| `syncAsset()` | `Promise<void>` | Sync asset state with parent window |
| `updateWidth(width)` | `Promise<void>` | Update sidebar widget width (pixels) |
| `replaceAsset(file)` | `Promise<void>` | Replace current asset with new file |

### Events

| Event | Callback Signature | Description |
|-------|-------------------|-------------|
| `onSave(cb)` | `() => void` | Asset saved |
| `onChange(cb)` | `() => void` | Asset changed |
| `onPublish(cb)` | `() => void` | Asset published |
| `onUnPublish(cb)` | `() => void` | Asset unpublished |

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `currentAsset` | `object` | Current asset object |

---

## ContentTypeSidebarWidget Location

Adds a panel to the content type builder sidebar.

```typescript
const ctSidebar = sdk.location.ContentTypeSidebarWidget;
```

### Properties & Methods

| API | Returns | Description |
|-----|---------|-------------|
| `currentContentType` | `object` | Current content type object |
| `getData()` | `Promise<{ title, schema }>` | Content type data |
| `onSave(cb)` | `void` | Listen for content type save |

---

## RTELocation

Access to entry data from within a Rich Text Editor plugin.

```typescript
const rte = sdk.location.RTELocation;
```

### Available Objects

- `rte.entry` — [Entry object](#entry-object)

### RTE Plugin Registration

```typescript
import { rtePlugin } from "@contentstack/app-sdk";

rtePlugin("my-plugin-id", {
  title: "My Plugin",
  icon: "https://example.com/icon.svg",
  render: (rte) => { /* render logic */ },
});
```

---

## Stack Object

Available at most locations. Provides methods to query stack data.

```typescript
const stack = sdk.location.CustomField.stack;
// or sdk.location.SidebarWidget.stack, etc.
```

### Methods

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `getData()` | — | `object` | Current stack data |
| `getAllStacks(orgUid?, params?)` | `orgUid`: string, `params`: object | `Promise<object[]>` | All stacks in org |
| `getContentType(uid, params?)` | `uid`: string | `Promise<object>` | Single content type |
| `getContentTypes(query?, params?)` | `query`: object | `Promise<object[]>` | All content types |
| `getEntries(contentType, params?)` | `contentType`: string | `Promise<object[]>` | Entries by content type |
| `getAssets(query?, params?)` | `query`: object | `Promise<object[]>` | Stack assets |
| `getGlobalField(uid, params?)` | `uid`: string | `Promise<object>` | Single global field |
| `getGlobalFields(query?, params?)` | `query`: object | `Promise<object[]>` | All global fields |
| `getReleases(query?, params?)` | `query`: object | `Promise<object[]>` | All releases |
| `getPublishes(query?, params?)` | `query`: object | `Promise<object[]>` | Publish queue |
| `getEnvironment(name, params?)` | `name`: string | `Promise<object>` | Single environment |
| `getEnvironments(query?, params?)` | `query`: object | `Promise<object[]>` | All environments |
| `getLocale(name)` | `name`: string | `Promise<object>` | Single locale |
| `getLocales()` | — | `Promise<object[]>` | All locales |
| `getWorkflow(uid, params?)` | `uid`: string | `Promise<object>` | Single workflow |
| `getWorkflows(query?, params?)` | `query`: object | `Promise<object[]>` | All workflows |
| `getAllBranches()` | — | `Promise<object[]>` | All branches |
| `getCurrentBranch()` | — | `Promise<object>` | Current branch |
| `getVariantById(variant_uid)` | `variant_uid`: string | `Promise<object>` | Variant group |
| `getManagementTokens()` | — | `Promise<object[]>` | All management tokens |
| `search(queries, apiKey?)` | `queries`: `{ type, limit, ... }` | `Promise<object>` | Search results |

### Example: Fetching Content Types

```typescript
const stack = sdk.location.SidebarWidget.stack;

// Get all content types
const contentTypes = await stack.getContentTypes();

// Get a specific content type
const blogPost = await stack.getContentType("blog_post");

// Get entries for a content type
const entries = await stack.getEntries("blog_post", {
  query: { locale: "en-us" },
});

// Search across the stack
const results = await stack.search({
  type: "entry",
  limit: 10,
  query: "search term",
});
```

---

## Entry Object

Available at CustomField, SidebarWidget, FieldModifierLocation, RTELocation.

```typescript
const entry = sdk.location.SidebarWidget.entry;
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `content_type` | `{ title: string, uid: string }` | Entry's content type |
| `locale` | `string` | Entry's locale |

### Methods

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `getData()` | — | `object` | Saved entry data |
| `getDraftData()` | — | `Promise<object>` | Unsaved/draft entry data |
| `getField(uid, options?)` | `uid`: string, `options`: `{ useUnsavedSchema?: boolean }` | `Field` | Get a field object |
| `getPropertySafely(obj, key)` | `obj`: object, `key`: string | `unknown` | Safe property access |

### Events

| Event | Callback Signature | Description |
|-------|-------------------|-------------|
| `onSave(cb)` | `() => void` | Entry saved |
| `onChange(cb)` | `(unresolvedEntry, resolvedEntry) => void` | Entry data changed |
| `onPublish(cb)` | `() => void` | Entry published |
| `onUnPublish(cb)` | `() => void` | Entry unpublished |

### Example: Monitoring Entry Changes

```typescript
const entry = sdk.location.SidebarWidget.entry;

// Get current saved data
const savedData = entry.getData();
console.log("Title:", savedData.title);

// Get unsaved draft data
const draftData = await entry.getDraftData();

// Listen for changes (fires on every field edit)
entry.onChange((unresolvedEntry, resolvedEntry) => {
  console.log("Entry changed:", unresolvedEntry);
});

// Update a specific field
const titleField = entry.getField("title");
await titleField.setData("Updated Title");
```

---

## Field Object

Available at CustomField and FieldModifierLocation, or via `entry.getField(uid)`.

```typescript
const field = sdk.location.CustomField.field;
// or: const field = entry.getField("field_uid");
```

### Properties

| Property | Type | Description |
|----------|------|-------------|
| `uid` | `string` | Field unique identifier |
| `data_type` | `string` | Field data type (text, number, reference, etc.) |
| `schema` | `object` | Full field schema definition |

### Methods

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `getData(options?)` | `options`: `{ resolved?: boolean }` | `Promise<unknown>` | Get field value |
| `setData(data)` | `data`: any | `Promise<void>` | Set field value |
| `setFocus()` | — | `void` | Mark field as focused (presence indicator) |
| `onChange(cb)` | `cb`: `(data) => void` | `void` | Listen for programmatic data changes |

### Example: Custom Field Data

```typescript
const field = sdk.location.CustomField.field;

// Read current value
const value = await field.getData();

// Read resolved value (references expanded)
const resolved = await field.getData({ resolved: true });

// Update value
await field.setData({ color: "#ff0000", label: "Red" });

// Listen for external changes
field.onChange((newData) => {
  console.log("Field updated externally:", newData);
});
```

---

## Frame Object

Controls the app's iframe dimensions. Available at CustomField, DashboardWidget, FieldModifierLocation.

```typescript
const frame = sdk.location.CustomField.frame;
```

### Methods

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `updateHeight(height?)` | `height`: number (pixels) | `Promise<void>` | Set iframe height |
| `updateDimension(dimension?)` | `{ height?: number, width?: number }` | `Promise<void>` | Set height and width |
| `enableAutoResizing()` | — | `void` | Auto-adjust height to content |
| `disableAutoResizing()` | — | `void` | Disable auto-height |
| `enableResizing()` | — | `void` | Show resize button (Dashboard) |
| `onDashboardResize(cb)` | `cb`: `(isMaximized: boolean) => void` | `void` | Dashboard resize event |
| `enablePaddingTop()` | — | `void` | Add top padding |
| `disablePaddingTop()` | — | `void` | Remove top padding |
| `closeModal()` | — | `void` | Close app modal |

### Example: Frame Sizing

```typescript
// Fixed height for custom field
await sdk.location.CustomField.frame.updateHeight(450);

// Fixed dimensions for field modifier
await sdk.location.FieldModifierLocation.frame.updateDimension({
  height: 380,
  width: 520,
});

// Auto-resize for dynamic content
sdk.location.CustomField.frame.enableAutoResizing();

// Dashboard with resize support
const dashboard = sdk.location.DashboardWidget;
dashboard.frame.disableAutoResizing();
await dashboard.frame.updateHeight(722);
dashboard.frame.enableResizing();
dashboard.frame.onDashboardResize((isMaximized) => {
  // Adjust layout when user maximizes/minimizes
});
```

---

## Store Object

Key-value persistence scoped to the app installation. Use for storing app state that persists across sessions.

```typescript
const store = sdk.store;
```

### Methods

| Method | Parameters | Returns | Description |
|--------|-----------|---------|-------------|
| `get(key)` | `key`: string | `Promise<unknown>` | Get value by key |
| `set(key, value)` | `key`: string, `value`: any | `Promise<void>` | Set key-value pair |
| `getAll()` | — | `Promise<object>` | Get all stored data |
| `remove(key)` | `key`: string | `Promise<void>` | Delete by key |
| `clear()` | — | `Promise<void>` | Clear all stored data |

### Example: Persistent Storage

```typescript
// Save user preferences
await sdk.store.set("theme", "dark");
await sdk.store.set("lastVisited", Date.now());

// Read preferences
const theme = await sdk.store.get("theme");

// Get everything
const allData = await sdk.store.getAll();

// Clean up
await sdk.store.remove("lastVisited");
await sdk.store.clear();
```
