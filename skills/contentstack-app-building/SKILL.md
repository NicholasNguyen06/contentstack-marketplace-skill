---
name: contentstack-app-building
description: >-
  Comprehensive guide for building Contentstack marketplace apps. Covers the
  App SDK (initialization, UI locations, Stack/Entry/Field/Frame/Store APIs),
  Venus UI component library (115+ React components with props), provider/hook
  architecture patterns, and real-world code examples. Use when building any
  Contentstack app, creating custom fields, sidebar widgets, dashboard widgets,
  full-page apps, app configuration pages, asset sidebars, field modifiers,
  or content type sidebars.
license: MIT
metadata:
  author: nick
  version: "1.0"
---

# Contentstack App Building Documentation for AI Agents

Comprehensive, AI-optimized documentation for building Contentstack marketplace apps. This skill contains ~4,000 lines across 4 reference files.

**STOP. Do not read all reference files.** Use the routing table below to read ONLY the 1-2 files relevant to your current task.

## Routing Table

Match your task to the right file(s). Read the minimum set needed.

| Task | Read this file | Lines |
|------|---------------|-------|
| Use any App SDK API (init, locations, Stack, Entry, Field, Frame, Store) | [app-sdk.md](references/sdk/app-sdk.md) | ~450 |
| Use Venus UI components (Button, Table, Modal, Select, etc.) | [venus-components.md](references/components/venus-components.md) | ~700 |
| Understand app architecture (providers, hooks, routing, contexts) | [architecture.md](references/patterns/architecture.md) | ~450 |
| See working code examples for common app types | [practical-examples.md](references/examples/practical-examples.md) | ~450 |

## Common Task Combinations

| Scenario | Files to read (in order) |
|----------|------------------------|
| **New custom field** | app-sdk.md (CustomField section), venus-components.md, architecture.md |
| **New sidebar widget** | app-sdk.md (SidebarWidget section), venus-components.md |
| **New dashboard widget** | app-sdk.md (DashboardWidget section), venus-components.md |
| **New full-page app** | app-sdk.md (FullPage section), venus-components.md |
| **App configuration page** | app-sdk.md (AppConfigWidget section), venus-components.md |
| **Quick code pattern** | practical-examples.md (usually enough on its own) |
| **Set up project from scratch** | architecture.md, then app-sdk.md |
| **Add a Venus component** | venus-components.md only |

## Decision Helpers

### Which UI Location?

| Need | Location | Route |
|------|----------|-------|
| Custom input in content type editor | `CustomField` | `/custom-field` |
| Panel in entry editor sidebar | `SidebarWidget` | `/entry-sidebar` |
| App settings/configuration page | `AppConfigWidget` | `/app-configuration` |
| Widget on stack dashboard | `DashboardWidget` | `/stack-dashboard` |
| Full page within a stack | `FullPage` | `/full-page` |
| Organization-level full page | `GlobalFullPageLocation` | `/global-full-page` |
| Panel in asset editor sidebar | `AssetSidebarWidget` | `/asset-sidebar` |
| Transform/modify field data | `FieldModifierLocation` | `/field-modifier` |
| Panel in content type builder | `ContentTypeSidebarWidget` | `/content-type-sidebar` |

### Which SDK Objects Are Available?

| Location | Stack | Entry | Field | Frame | Installation |
|----------|-------|-------|-------|-------|-------------|
| CustomField | yes | yes | yes | yes | no |
| SidebarWidget | yes | yes | no | no | no |
| AppConfigWidget | yes | no | no | no | yes |
| DashboardWidget | yes | no | no | yes | no |
| FullPage | yes | no | no | no | no |
| FieldModifierLocation | yes | yes | yes | yes | no |
| AssetSidebarWidget | no | no | no | no | no |

### Which Provider to Wrap Routes With?

| Location | Provider | What it provides |
|----------|----------|-----------------|
| `/custom-field` | `CustomFieldExtensionProvider` | `customField`, `setFieldData`, `loading` |
| `/entry-sidebar` | `EntrySidebarExtensionProvider` | `entryData`, `loading` |
| `/app-configuration` | `AppConfigurationExtensionProvider` | `installationData`, `setInstallationData`, `loading` |
| All others | None needed | Use `useAppSdk()` directly |

### Which Hook?

| Need | Hook |
|------|------|
| Raw SDK instance | `useAppSdk()` |
| Active location name & object | `useAppLocation()` |
| Custom field data & setter | `useCustomField()` |
| Entry data (sidebar) | `useEntry()` |
| Installation/config data | `useInstallationData()` |
| Iframe frame controls | `useFrame()` |
| Any SDK property by path | `useSdkDataByPath(path, default)` |

## Quick Start: Minimal App

```typescript
// main.tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { BrowserRouter } from "react-router-dom";
import App from "./containers/App/App";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </React.StrictMode>
);
```

```typescript
// App.tsx — wrap everything in MarketplaceAppProvider
import { MarketplaceAppProvider } from "../../common/providers/MarketplaceAppProvider";
import { Routes, Route } from "react-router-dom";

function App() {
  return (
    <MarketplaceAppProvider>
      <Routes>
        <Route path="/custom-field" element={<MyCustomField />} />
        <Route path="/entry-sidebar" element={<MySidebar />} />
        <Route path="/app-configuration" element={<MyConfig />} />
      </Routes>
    </MarketplaceAppProvider>
  );
}
```

```typescript
// Simplest possible component using the SDK directly
import ContentstackAppSDK from "@contentstack/app-sdk";
import { useEffect, useState } from "react";

function MySidebar() {
  const [entry, setEntry] = useState(null);

  useEffect(() => {
    ContentstackAppSDK.init().then((sdk) => {
      const sidebar = sdk.location.SidebarWidget;
      setEntry(sidebar.entry.getData());
    });
  }, []);

  if (!entry) return <div>Loading...</div>;
  return <div>Entry: {entry.title}</div>;
}
```

## Key Dependencies

```json
{
  "@contentstack/app-sdk": "^2.0.0",
  "@contentstack/venus-components": "^3.0.0",
  "react": "^18.0.0",
  "react-router-dom": "^6.0.0"
}
```

**Always import Venus CSS:**
```typescript
import "@contentstack/venus-components/build/main.css";
```

## Security Rules

- **NEVER** ask for or hardcode API keys, tokens, or secrets
- Always use `process.env.*` or `sdk.getConfig()` for credentials
- Store secrets in `serverConfiguration` (not `configuration`) when using `setInstallationData`
- Never expose management tokens in frontend code

## Red Flags

- Don't skip the `MarketplaceAppProvider` — it handles SDK init and token validation
- Don't access `sdk.location.CustomField` at the `/entry-sidebar` route — only one location is active
- Don't forget to set iframe height — custom fields and dashboards need explicit height
- Don't use `entry.getData()` when you need unsaved changes — use `entry.getDraftData()`
- Don't modify entry system keys (uid, _version, _metadata, etc.) — filter them out
- Always import `@contentstack/venus-components/build/main.css` when using Venus components

## Reference Directory

| Directory | Contents |
|-----------|----------|
| `references/sdk/` | App SDK API reference (init, locations, Stack, Entry, Field, Frame, Store) |
| `references/components/` | Venus UI component library (115+ components with props) |
| `references/patterns/` | Architecture patterns (providers, hooks, routing, contexts) |
| `references/examples/` | Working code examples for common app types |
