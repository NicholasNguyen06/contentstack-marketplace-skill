# App Architecture & Patterns

Proven patterns for building Contentstack marketplace apps, derived from the official boilerplate.

## Project Structure

```
src/
├── main.tsx                          # Entry point (BrowserRouter wraps App)
├── index.css                         # Global styles
├── custom.d.ts                       # TypeScript declarations
├── common/
│   ├── providers/                    # React context providers
│   │   ├── MarketplaceAppProvider.tsx # Root SDK provider
│   │   ├── AppConfigurationExtensionProvider.tsx
│   │   ├── CustomFieldExtensionProvider.tsx
│   │   └── EntrySidebarExtensionProvider.tsx
│   ├── contexts/                     # React contexts
│   │   ├── marketplaceContext.ts
│   │   ├── appConfigurationExtensionContext.ts
│   │   ├── customFieldExtensionContext.ts
│   │   └── entrySidebarExtensionContext.ts
│   ├── hooks/                        # Custom hooks
│   │   ├── useAppSdk.tsx
│   │   ├── useAppLocation.ts
│   │   ├── useAppConfig.ts
│   │   ├── useCustomField.tsx
│   │   ├── useEntry.tsx
│   │   ├── useInstallationData.tsx
│   │   ├── useFrame.ts
│   │   └── useSdkDataByPath.ts
│   ├── types/
│   │   └── types.ts
│   └── utils/
├── containers/                       # Route components (one per UI location)
│   ├── App/App.tsx                   # Router with all routes
│   ├── AppConfiguration/
│   ├── CustomField/
│   ├── SidebarWidget/
│   ├── DashboardWidget/
│   ├── FullPage/
│   ├── GlobalFullPage/
│   ├── AssetSidebarWidget/
│   ├── FieldModifier/
│   └── ContentTypeSidebar/
└── components/                       # Shared components
    ├── ErrorBoundary.tsx
    └── AppFailed.tsx
```

---

## Provider Hierarchy

The app uses nested React Context providers. The root provider initializes the SDK; location-specific providers handle data for each UI location.

```
BrowserRouter
  └── App
      └── ErrorBoundary
          └── MarketplaceAppProvider          ← SDK init + token validation
              └── Routes
                  ├── /custom-field
                  │   └── CustomFieldExtensionProvider   ← field.getData/setData
                  │       └── CustomFieldComponent
                  ├── /entry-sidebar
                  │   └── EntrySidebarExtensionProvider  ← entry.getData
                  │       └── EntrySidebarComponent
                  ├── /app-configuration
                  │   └── AppConfigurationExtensionProvider ← installation data
                  │       └── AppConfigurationComponent
                  └── /stack-dashboard                    ← no extra provider needed
                      └── StackDashboardComponent
```

---

## Root Provider: MarketplaceAppProvider

Initializes the SDK, validates the app token, and provides the SDK instance to the entire app.

```typescript
import React, { useEffect, useState } from "react";
import ContentstackAppSDK from "@contentstack/app-sdk";
import { isNull } from "lodash";
import { MarketplaceAppContext } from "../contexts/marketplaceContext";

type ProviderProps = { children?: React.ReactNode };

export const MarketplaceAppProvider: React.FC<ProviderProps> = ({ children }) => {
  const [failed, setFailed] = useState(false);
  const [appSdk, setAppSdk] = useState(null);
  const [appConfig, setConfig] = useState(null);

  useEffect(() => {
    ContentstackAppSDK.init()
      .then(async (sdk) => {
        setAppSdk(sdk);

        // Configure iframe dimensions per location
        sdk.location.DashboardWidget?.frame?.disableAutoResizing();
        await sdk.location.DashboardWidget?.frame?.updateHeight?.(722);
        await sdk.location.CustomField?.frame?.updateHeight?.(450);
        sdk.location.FieldModifierLocation?.frame?.disableAutoResizing();
        await sdk.location.FieldModifierLocation?.frame?.updateDimension({
          height: 380,
          width: 520,
        });

        const appConfig = await sdk.getConfig();
        setConfig(appConfig);
      })
      .catch(() => setFailed(true));
  }, []);

  if (!failed && isNull(appSdk)) return <div>Loading...</div>;
  if (failed) return <AppFailed />;

  return (
    <MarketplaceAppContext.Provider value={{ appSdk, appConfig }}>
      {children}
    </MarketplaceAppContext.Provider>
  );
};
```

**Key points:**
- SDK initialization is async — show loading state until ready
- Configure frame dimensions immediately after init (before rendering location components)
- Use optional chaining — only the active location exists; others are `undefined`

---

## Location-Specific Providers

### CustomFieldExtensionProvider

Manages the custom field's data (read/write).

```typescript
import { useCallback, useEffect, useState } from "react";
import { isEmpty } from "lodash";
import { useAppLocation } from "../hooks/useAppLocation";

export const CustomFieldExtensionProvider = ({ children }) => {
  const [customField, setCustomField] = useState(null);
  const [loading, setLoading] = useState(false);
  const { location } = useAppLocation();

  useEffect(() => {
    (async () => {
      if (isEmpty(customField) && location && "field" in location) {
        setLoading(true);
        const fieldData = await location.field.getData();
        setCustomField(fieldData);
        setLoading(false);
      }
    })();
  }, [location, customField]);

  const setFieldData = useCallback(
    async (data) => {
      setLoading(true);
      if (location && "field" in location) {
        location.field.setData(data);
      }
      setCustomField(data);
      setLoading(false);
    },
    [location]
  );

  return (
    <CustomFieldExtensionContext.Provider value={{ customField, setFieldData, loading }}>
      {children}
    </CustomFieldExtensionContext.Provider>
  );
};
```

### EntrySidebarExtensionProvider

Provides read-only entry data for sidebar widgets.

```typescript
export const EntrySidebarExtensionProvider = ({ children }) => {
  const [entryData, setEntry] = useState({});
  const [loading, setLoading] = useState(false);
  const { location } = useAppLocation();

  useEffect(() => {
    (async () => {
      if (!isEmpty(entryData) || isNull(location)) return;
      setLoading(true);
      if ("entry" in location) {
        const entry = location.entry?.getData();
        if (entry) setEntry(entry);
      }
      setLoading(false);
    })();
  }, [entryData, location]);

  return (
    <EntrySidebarExtensionContext.Provider value={{ entryData, loading }}>
      {children}
    </EntrySidebarExtensionContext.Provider>
  );
};
```

### AppConfigurationExtensionProvider

Manages installation/configuration data for the app settings page.

```typescript
export const AppConfigurationExtensionProvider = ({ children }) => {
  const [installationData, setInstallation] = useState({
    configuration: {},
    serverConfiguration: {},
  });
  const [loading, setLoading] = useState(true);
  const { location } = useAppLocation();

  useEffect(() => {
    if (location && !("installation" in location)) return;
    location?.installation
      .getInstallationData()
      .then((data) => {
        setInstallation(data);
        setLoading(false);
      });
  }, [location]);

  const setInstallationData = useCallback(
    async (data) => {
      const newData = {
        configuration: { ...installationData.configuration, ...data.configuration },
        serverConfiguration: { ...installationData.serverConfiguration, ...data.serverConfiguration },
      };
      if (location && !("installation" in location)) return;
      await location?.installation.setInstallationData(newData);
      setInstallation(newData);
    },
    [location, installationData]
  );

  return (
    <AppConfigurationExtensionContext.Provider
      value={{ installationData, setInstallationData, loading }}
    >
      {children}
    </AppConfigurationExtensionContext.Provider>
  );
};
```

---

## Hooks

### useAppSdk — Access SDK instance

```typescript
import { useContext } from "react";
import { MarketplaceAppContext } from "../contexts/marketplaceContext";

export const useAppSdk = () => {
  const { appSdk } = useContext(MarketplaceAppContext);
  return appSdk;
};
```

### useAppLocation — Detect active UI location

```typescript
import { useAppSdk } from "./useAppSdk";
import { get, isEmpty, keys } from "lodash";
import { useMemo } from "react";

export const useAppLocation = () => {
  const appSdk = useAppSdk();
  const locations = useMemo(() => keys(appSdk?.location), [appSdk]);

  const { locationName, location } = useMemo(() => {
    for (const loc of locations) {
      if (!isEmpty(get(appSdk, `location.${loc}`, undefined))) {
        return {
          locationName: loc,
          location: get(appSdk?.location, loc),
        };
      }
    }
    return { location: null, locationName: "" };
  }, [locations, appSdk]);

  return { locationName, location };
};
```

### useCustomField — Read/write custom field data

```typescript
export const useCustomField = () => {
  const { customField, setFieldData, loading } = useContext(CustomFieldExtensionContext);
  return { customField, setFieldData, loading };
};
```

### useEntry — Read entry data (sidebar)

```typescript
export const useEntry = () => {
  const { entryData, loading } = useContext(EntrySidebarExtensionContext);
  return { entryData, loading };
};
```

### useInstallationData — Read/write app configuration

```typescript
export const useInstallationData = () => {
  const { installationData, setInstallationData, loading } = useContext(
    AppConfigurationExtensionContext
  );
  return { installationData, setInstallationData, loading };
};
```

### useFrame — Access iframe controls

```typescript
export const useFrame = () => {
  const { locationName } = useAppLocation();
  const availableFrameLocations = ["CustomField", "DashboardWidget"];

  if (!availableFrameLocations.includes(locationName)) {
    throw new Error(`useFrame hook cannot be used at ${locationName} location`);
  }

  return useSdkDataByPath(`location.${locationName}`, null);
};
```

### useSdkDataByPath — Generic SDK data access

```typescript
import { useAppSdk } from "./useAppSdk";
import { get } from "lodash";

export const useSdkDataByPath = (path, defaultValue) => {
  const appSdk = useAppSdk();
  return get(appSdk, path, defaultValue);
};
```

---

## Routing (App.tsx)

Each UI location maps to a route. Components are lazy-loaded. Location-specific providers wrap the appropriate routes.

```typescript
import React, { Suspense } from "react";
import { Route, Routes } from "react-router-dom";
import { MarketplaceAppProvider } from "../../common/providers/MarketplaceAppProvider";
import { CustomFieldExtensionProvider } from "../../common/providers/CustomFieldExtensionProvider";
import { EntrySidebarExtensionProvider } from "../../common/providers/EntrySidebarExtensionProvider";
import { AppConfigurationExtensionProvider } from "../../common/providers/AppConfigurationExtensionProvider";

const CustomFieldExtension = React.lazy(() => import("../CustomField/CustomField"));
const EntrySidebarExtension = React.lazy(() => import("../SidebarWidget/EntrySidebar"));
const AppConfigurationExtension = React.lazy(() => import("../AppConfiguration/AppConfiguration"));
const StackDashboardExtension = React.lazy(() => import("../DashboardWidget/StackDashboard"));
const FullPageExtension = React.lazy(() => import("../FullPage/FullPage"));

function App() {
  return (
    <ErrorBoundary>
      <MarketplaceAppProvider>
        <Routes>
          <Route path="/" element={<DefaultPage />} />
          <Route
            path="/custom-field"
            element={
              <Suspense>
                <CustomFieldExtensionProvider>
                  <CustomFieldExtension />
                </CustomFieldExtensionProvider>
              </Suspense>
            }
          />
          <Route
            path="/entry-sidebar"
            element={
              <Suspense>
                <EntrySidebarExtensionProvider>
                  <EntrySidebarExtension />
                </EntrySidebarExtensionProvider>
              </Suspense>
            }
          />
          <Route
            path="/app-configuration"
            element={
              <Suspense>
                <AppConfigurationExtensionProvider>
                  <AppConfigurationExtension />
                </AppConfigurationExtensionProvider>
              </Suspense>
            }
          />
          <Route
            path="/stack-dashboard"
            element={
              <Suspense>
                <StackDashboardExtension />
              </Suspense>
            }
          />
          <Route
            path="/full-page"
            element={
              <Suspense>
                <FullPageExtension />
              </Suspense>
            }
          />
          <Route path="*" element={<PageNotFound />} />
        </Routes>
      </MarketplaceAppProvider>
    </ErrorBoundary>
  );
}
```

**Pattern:** Routes that need location-specific data get wrapped in the corresponding provider. Routes that only need the base SDK (FullPage, Dashboard) don't need an extra provider.

---

## Entry System Keys

When iterating over entry data, skip system keys that shouldn't be modified:

```typescript
export const ENTRY_SYSTEM_KEYS = new Set([
  "uid", "_version", "_metadata", "content_type", "locale",
  "created_at", "updated_at", "created_by", "updated_by",
  "_in_progress", "tags", "_version_name", "version_name",
  "_workflow", "_embedded_items", "publish_details", "_rules", "ACL",
]);

// Filter user-defined fields
const userFields = Object.keys(entryData).filter(
  (key) => !ENTRY_SYSTEM_KEYS.has(key)
);
```

---

## Applying Data to Entry Fields via SDK

When you need to programmatically update entry fields (e.g., loading a draft, importing data):

```typescript
async function applyEntryDataViaSdk(sdk, payload) {
  const sidebar = sdk?.location?.SidebarWidget;
  const entry = sidebar?.entry;
  if (!entry || typeof entry.getField !== "function") {
    throw new Error("Use this from the Entry edit page.");
  }

  const data = (payload?.entry ?? payload);
  const keys = Object.keys(data).filter((key) => !ENTRY_SYSTEM_KEYS.has(key));

  const promises = [];
  for (const key of keys) {
    const field = entry.getField(key);
    if (field && typeof field.setData === "function") {
      promises.push(Promise.resolve(field.setData(data[key])));
    }
  }
  await Promise.all(promises);
}
```

---

## TypeScript Declarations (custom.d.ts)

```typescript
declare module "*.svg" {
  const src: string;
  export default src;
}

interface Window {
  iframeRef: HTMLDivElement | null;
  postRobot: unknown;
}
```

---

## Common Patterns

### Pattern: Direct SDK Access (No Provider)

For simpler components, you can skip the provider pattern and access the SDK directly:

```typescript
import ContentstackAppSDK from "@contentstack/app-sdk";
import { useEffect, useState } from "react";

function MyComponent() {
  const [sdk, setSdk] = useState(null);

  useEffect(() => {
    ContentstackAppSDK.init().then((sdkInstance) => {
      setSdk(sdkInstance);
    });
  }, []);

  if (!sdk) return <div>Loading...</div>;

  const sidebar = sdk.location.SidebarWidget;
  // ... use sidebar.entry, sidebar.stack, etc.
}
```

### Pattern: Ref-Based State for WebSocket/Real-Time

When dealing with callbacks that need current state (WebSockets, intervals, SDK event handlers), use refs to avoid stale closures:

```typescript
const sdkRef = useRef(null);
const previousDataRef = useRef({});
const pendingChangesRef = useRef({});

// Debounced function in a ref survives re-renders
const emitChangesRef = useRef(
  debounce(() => {
    const changes = { ...pendingChangesRef.current };
    pendingChangesRef.current = {};
    socket.emit("update", changes);
  }, 500)
);

// Use refs in callbacks to always get current values
entry.onChange((updatedEntry) => {
  for (const field in updatedEntry) {
    if (!isEqual(previousDataRef.current[field], updatedEntry[field])) {
      pendingChangesRef.current[field] = updatedEntry[field];
      emitChangesRef.current();
    }
  }
});
```

### Pattern: App Configuration Form

```typescript
function AppConfiguration() {
  const [config, setConfig] = useState({ apiKey: "", region: "NA" });
  const installationRef = useRef(null);

  useEffect(() => {
    ContentstackAppSDK.init().then(async (sdk) => {
      const appConfig = sdk.location.AppConfigWidget;
      installationRef.current = appConfig.installation;

      const { configuration } = await appConfig.installation.getInstallationData();
      setConfig({
        apiKey: configuration.apiKey || "",
        region: configuration.region || "NA",
      });
    });
  }, []);

  const handleSave = async () => {
    await installationRef.current.setInstallationData({
      configuration: config,
      serverConfiguration: { /* server-only secrets */ },
    });
  };

  // The Save button in the Contentstack UI is controlled by:
  installationRef.current?.setValidity(isFormValid);
}
```
