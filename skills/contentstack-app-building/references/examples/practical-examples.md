# Practical Examples

Real-world code patterns for common Contentstack marketplace app scenarios.

---

## Example 1: Entry Sidebar — Save/Load Draft

A sidebar widget that saves the current entry's draft state as a JSON asset for later restoration.

```typescript
import React, { useEffect, useState } from "react";
import ContentstackAppSDK from "@contentstack/app-sdk";
import { Button, Info, Icon, Notification } from "@contentstack/venus-components";
import "@contentstack/venus-components/build/main.css";

interface DraftConfig {
  apiKey: string;
  authorization: string;
  baseUrl: string;
}

function EntrySidebar() {
  const [sdk, setSdk] = useState(null);
  const [config, setConfig] = useState<DraftConfig | null>(null);
  const [saving, setSaving] = useState(false);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    ContentstackAppSDK.init().then(async (sdkInstance) => {
      setSdk(sdkInstance);
      const appConfig = (await sdkInstance.getConfig()).configuration;
      setConfig({
        apiKey: appConfig?.apiKey,
        authorization: appConfig?.authorization,
        baseUrl: appConfig?.baseUrl || "https://api.contentstack.io",
      });
    });
  }, []);

  const sidebar = sdk?.location?.SidebarWidget;
  const entry = sidebar?.entry;

  const handleSaveDraft = async () => {
    if (!entry || !config) return;
    setSaving(true);
    try {
      const draftData = await entry.getDraftData?.() ?? entry.getData();
      // Upload draft as JSON asset via CMA
      const formData = new FormData();
      const blob = new Blob([JSON.stringify(draftData)], { type: "application/json" });
      formData.append("asset[upload]", blob, `draft-${entry.getData().uid}.json`);
      formData.append("asset[title]", `Draft: ${entry.content_type.title}`);

      await fetch(`${config.baseUrl}/v3/assets`, {
        method: "POST",
        headers: {
          api_key: config.apiKey,
          authorization: config.authorization,
        },
        body: formData,
      });

      Notification({ notificationContent: { text: "Draft saved" }, type: "success" });
    } catch (err) {
      Notification({ notificationContent: { text: "Failed to save draft" }, type: "error" });
    } finally {
      setSaving(false);
    }
  };

  const handleLoadDraft = async () => {
    // Load draft JSON from asset and apply to entry fields
    setLoading(true);
    try {
      const draftData = await fetchDraftFromAsset(config, entry.getData().uid);
      const fields = Object.keys(draftData).filter(
        (key) => !ENTRY_SYSTEM_KEYS.has(key)
      );
      for (const fieldUid of fields) {
        const field = entry.getField(fieldUid);
        if (field?.setData) await field.setData(draftData[fieldUid]);
      }
      Notification({ notificationContent: { text: "Draft loaded" }, type: "success" });
    } catch (err) {
      Notification({ notificationContent: { text: "Failed to load draft" }, type: "error" });
    } finally {
      setLoading(false);
    }
  };

  if (!sdk) return <div>Loading...</div>;

  return (
    <div style={{ padding: 16 }}>
      <Info content="Save your work-in-progress without creating a new version." type="light" />
      <div style={{ marginTop: 16, display: "flex", gap: 8 }}>
        <Button buttonType="primary" onClick={handleSaveDraft} isLoading={saving}>
          Save Draft
        </Button>
        <Button buttonType="secondary" onClick={handleLoadDraft} isLoading={loading}>
          Load Draft
        </Button>
      </div>
    </div>
  );
}

export default EntrySidebar;
```

---

## Example 2: Custom Field — Color Picker with JSON Data

A custom field that stores a color value as structured JSON data.

```typescript
import React, { useEffect, useState } from "react";
import ContentstackAppSDK from "@contentstack/app-sdk";
import { ColorPicker, TextInput, FieldLabel } from "@contentstack/venus-components";
import "@contentstack/venus-components/build/main.css";

function CustomColorField() {
  const [sdk, setSdk] = useState(null);
  const [color, setColor] = useState("#000000");
  const [label, setLabel] = useState("");

  useEffect(() => {
    ContentstackAppSDK.init().then(async (sdkInstance) => {
      setSdk(sdkInstance);
      const field = sdkInstance.location.CustomField?.field;
      await sdkInstance.location.CustomField?.frame?.updateHeight(200);

      if (field) {
        const existing = await field.getData();
        if (existing) {
          setColor(existing.color || "#000000");
          setLabel(existing.label || "");
        }
      }
    });
  }, []);

  const updateField = (newColor: string, newLabel: string) => {
    const field = sdk?.location?.CustomField?.field;
    if (field) {
      field.setData({ color: newColor, label: newLabel });
    }
  };

  const handleColorChange = (newColor: string) => {
    setColor(newColor);
    updateField(newColor, label);
  };

  const handleLabelChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setLabel(e.target.value);
    updateField(color, e.target.value);
  };

  if (!sdk) return <div>Loading...</div>;

  return (
    <div style={{ padding: 12 }}>
      <FieldLabel htmlFor="colorLabel">Color Label</FieldLabel>
      <TextInput name="colorLabel" value={label} onChange={handleLabelChange} width="full" />
      <div style={{ marginTop: 12 }}>
        <FieldLabel>Color</FieldLabel>
        <ColorPicker value={color} onChange={handleColorChange} />
      </div>
      <div
        style={{
          marginTop: 12,
          width: 40,
          height: 40,
          borderRadius: 4,
          backgroundColor: color,
          border: "1px solid #ccc",
        }}
      />
    </div>
  );
}

export default CustomColorField;
```

---

## Example 3: App Configuration — API Credentials Form

A configuration page that validates and saves API credentials.

```typescript
import React, { useEffect, useRef, useState } from "react";
import ContentstackAppSDK from "@contentstack/app-sdk";
import {
  Button,
  TextInput,
  Select,
  FieldLabel,
  Field,
  Info,
  Notification,
  Line,
  Heading,
  Checkbox,
} from "@contentstack/venus-components";
import "@contentstack/venus-components/build/main.css";

const REGION_OPTIONS = [
  { label: "North America", value: "NA" },
  { label: "Europe", value: "EU" },
  { label: "Australia", value: "AU" },
];

function AppConfiguration() {
  const installationRef = useRef(null);
  const [apiKey, setApiKey] = useState("");
  const [token, setToken] = useState("");
  const [region, setRegion] = useState(REGION_OPTIONS[0]);
  const [useCustomUrl, setUseCustomUrl] = useState(false);
  const [customUrl, setCustomUrl] = useState("");
  const [errors, setErrors] = useState({});

  useEffect(() => {
    ContentstackAppSDK.init().then(async (sdk) => {
      const appConfig = sdk.location.AppConfigWidget;
      installationRef.current = appConfig.installation;

      const { configuration } = await appConfig.installation.getInstallationData();
      if (configuration) {
        setApiKey(configuration.apiKey || "");
        setToken(configuration.authorization || "");
        setRegion(
          REGION_OPTIONS.find((r) => r.value === configuration.region) || REGION_OPTIONS[0]
        );
        setUseCustomUrl(!!configuration.useCustomUrl);
        setCustomUrl(configuration.customApiUrl || "");
      }
    });
  }, []);

  // Validate and control Save button
  useEffect(() => {
    const isValid = apiKey.trim().length > 0 && token.trim().length > 0;
    installationRef.current?.setValidity(isValid);

    // Auto-save configuration whenever it changes
    if (installationRef.current && isValid) {
      installationRef.current.setInstallationData({
        configuration: {
          apiKey: apiKey.trim(),
          authorization: token.trim(),
          region: region.value,
          useCustomUrl,
          customApiUrl: useCustomUrl ? customUrl.trim() : "",
        },
        serverConfiguration: {},
      });
    }
  }, [apiKey, token, region, useCustomUrl, customUrl]);

  return (
    <div style={{ maxWidth: 600, margin: "0 auto", padding: 24 }}>
      <Heading tagName="h2" text="App Configuration" />
      <Line type="solid" />

      <div style={{ marginTop: 16 }}>
        <Field labelText="Stack API Key" required>
          <TextInput
            name="apiKey"
            value={apiKey}
            onChange={(e) => setApiKey(e.target.value)}
            placeholder="Enter your stack API key"
            width="full"
            error={!!errors.apiKey}
          />
        </Field>
      </div>

      <div style={{ marginTop: 16 }}>
        <Field labelText="Management Token" required>
          <TextInput
            name="token"
            value={token}
            onChange={(e) => setToken(e.target.value)}
            placeholder="Enter management token"
            width="full"
            type="password"
            canShowPassword
          />
        </Field>
      </div>

      <div style={{ marginTop: 16 }}>
        <FieldLabel>Region</FieldLabel>
        <Select
          options={REGION_OPTIONS}
          value={region}
          onChange={(selected) => setRegion(selected)}
        />
      </div>

      <div style={{ marginTop: 16 }}>
        <Checkbox
          label="Use custom API URL"
          checked={useCustomUrl}
          onChange={(e) => setUseCustomUrl(e.target.checked)}
        />
      </div>

      {useCustomUrl && (
        <div style={{ marginTop: 8 }}>
          <Field labelText="Custom API URL">
            <TextInput
              name="customUrl"
              value={customUrl}
              onChange={(e) => setCustomUrl(e.target.value)}
              placeholder="https://api.example.com"
              width="full"
            />
          </Field>
        </div>
      )}

      <div style={{ marginTop: 24 }}>
        <Info
          content="Configuration is saved automatically. Click the Save button in the top bar to finish."
          type="light"
        />
      </div>
    </div>
  );
}

export default AppConfiguration;
```

---

## Example 4: Dashboard Widget — Content Overview

A dashboard widget that shows entry counts per content type.

```typescript
import React, { useEffect, useState } from "react";
import ContentstackAppSDK from "@contentstack/app-sdk";
import {
  Table,
  Heading,
  AsyncLoader,
  BarGraph,
  Tabs,
} from "@contentstack/venus-components";
import "@contentstack/venus-components/build/main.css";

function StackDashboard() {
  const [sdk, setSdk] = useState(null);
  const [contentTypes, setContentTypes] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    ContentstackAppSDK.init().then(async (sdkInstance) => {
      setSdk(sdkInstance);
      const dashboard = sdkInstance.location.DashboardWidget;

      // Configure frame
      dashboard.frame.disableAutoResizing();
      await dashboard.frame.updateHeight(500);
      dashboard.frame.enableResizing();

      // Fetch content types
      const stack = dashboard.stack;
      const types = await stack.getContentTypes();

      // Get entry count per type
      const withCounts = await Promise.all(
        types.content_types.map(async (ct) => {
          const entries = await stack.getEntries(ct.uid);
          return {
            uid: ct.uid,
            title: ct.title,
            count: entries.entries?.length || 0,
          };
        })
      );

      setContentTypes(withCounts);
      setLoading(false);
    });
  }, []);

  if (loading) return <AsyncLoader />;

  const columns = [
    { Header: "Content Type", accessor: "title" },
    { Header: "Entries", accessor: "count" },
  ];

  return (
    <div style={{ padding: 16 }}>
      <Heading tagName="h3" text="Content Overview" />
      <Tabs
        tabInfo={[
          {
            id: "table",
            componentTitle: "Table View",
            componentData: (
              <Table
                columns={columns}
                data={contentTypes}
                uniqueKey="uid"
                totalCounts={contentTypes.length}
              />
            ),
          },
          {
            id: "chart",
            componentTitle: "Chart View",
            componentData: <BarGraph data={contentTypes} />,
          },
        ]}
        activeTab="table"
        type="secondary"
      />
    </div>
  );
}

export default StackDashboard;
```

---

## Example 5: Custom Reference Field with Modal Picker

A custom field that stores references to entries from another content type, using a modal picker.

```typescript
import React, { useEffect, useRef, useState } from "react";
import ContentstackAppSDK from "@contentstack/app-sdk";
import {
  Button,
  cbModal,
  ModalHeader,
  ModalBody,
  ModalFooter,
  Select,
  Table,
  EntryReferenceDetails,
  EmptyState,
  Notification,
} from "@contentstack/venus-components";
import "@contentstack/venus-components/build/main.css";

function CustomReferenceField() {
  const [sdk, setSdk] = useState(null);
  const [references, setReferences] = useState([]);
  const stackRef = useRef(null);

  useEffect(() => {
    ContentstackAppSDK.init().then(async (sdkInstance) => {
      setSdk(sdkInstance);
      const customField = sdkInstance.location.CustomField;
      await customField.frame.updateHeight(400);

      stackRef.current = customField.stack;
      const existing = await customField.field.getData();
      if (existing?.references) setReferences(existing.references);
    });
  }, []);

  const saveReferences = (refs) => {
    setReferences(refs);
    sdk?.location?.CustomField?.field?.setData({ references: refs });
  };

  const handleAdd = () => {
    cbModal({
      component: (props) => (
        <EntryPickerModal
          stack={stackRef.current}
          existing={references}
          onSave={(selected) => {
            saveReferences([...references, ...selected]);
            props.closeModal();
          }}
          closeModal={props.closeModal}
        />
      ),
      modalProps: { size: "large" },
    });
  };

  const handleRemove = (uid) => {
    saveReferences(references.filter((r) => r.uid !== uid));
  };

  if (!sdk) return <div>Loading...</div>;

  return (
    <div style={{ padding: 12 }}>
      {references.length === 0 ? (
        <EmptyState
          type="secondary"
          heading="No references"
          description="Add entries from other content types."
          actions={[{ label: "Add Reference", onClick: handleAdd, type: "primary" }]}
          forPage="card"
        />
      ) : (
        <>
          {references.map((ref) => (
            <EntryReferenceDetails
              key={ref.uid}
              title={ref.title}
              contentType={ref.content_type}
              onDelete={() => handleRemove(ref.uid)}
            />
          ))}
          <Button buttonType="secondary" icon="Plus" onClick={handleAdd}>
            Add More
          </Button>
        </>
      )}
    </div>
  );
}

function EntryPickerModal({ stack, existing, onSave, closeModal }) {
  const [contentTypes, setContentTypes] = useState([]);
  const [selectedType, setSelectedType] = useState(null);
  const [entries, setEntries] = useState([]);
  const [selected, setSelected] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    stack.getContentTypes().then((result) => {
      const options = result.content_types.map((ct) => ({
        label: ct.title,
        value: ct.uid,
      }));
      setContentTypes(options);
    });
  }, []);

  useEffect(() => {
    if (!selectedType) return;
    setLoading(true);
    stack.getEntries(selectedType.value).then((result) => {
      const existingUids = new Set(existing.map((r) => r.uid));
      setEntries(
        (result.entries || []).filter((e) => !existingUids.has(e.uid))
      );
      setLoading(false);
    });
  }, [selectedType]);

  const columns = [
    { Header: "Title", accessor: "title" },
    { Header: "UID", accessor: "uid" },
  ];

  return (
    <>
      <ModalHeader title="Select Entries" closeModal={closeModal} />
      <ModalBody>
        <Select
          options={contentTypes}
          value={selectedType}
          onChange={setSelectedType}
          placeholder="Select content type..."
          isSearchable
        />
        {selectedType && (
          <div style={{ marginTop: 16 }}>
            <Table
              columns={columns}
              data={entries}
              uniqueKey="uid"
              totalCounts={entries.length}
              loading={loading}
              isRowSelect
              onRowClick={(row) => {
                setSelected((prev) =>
                  prev.find((s) => s.uid === row.uid)
                    ? prev.filter((s) => s.uid !== row.uid)
                    : [...prev, { uid: row.uid, title: row.title, content_type: selectedType.value }]
                );
              }}
            />
          </div>
        )}
      </ModalBody>
      <ModalFooter>
        <Button buttonType="secondary" onClick={closeModal}>Cancel</Button>
        <Button
          buttonType="primary"
          onClick={() => onSave(selected)}
          disabled={selected.length === 0}
        >
          Add {selected.length} {selected.length === 1 ? "Entry" : "Entries"}
        </Button>
      </ModalFooter>
    </>
  );
}

export default CustomReferenceField;
```

---

## Example 6: Full Page App — Entry Search

```typescript
import React, { useEffect, useState } from "react";
import ContentstackAppSDK from "@contentstack/app-sdk";
import {
  PageLayout,
  PageHeader,
  Search,
  Table,
  AsyncLoader,
} from "@contentstack/venus-components";
import "@contentstack/venus-components/build/main.css";

function FullPage() {
  const [sdk, setSdk] = useState(null);
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    ContentstackAppSDK.init().then(setSdk);
  }, []);

  const handleSearch = async (query) => {
    if (!query || !sdk) return;
    setLoading(true);
    const stack = sdk.location.FullPage.stack;
    const searchResults = await stack.search({
      type: "entry",
      limit: 20,
      query,
    });
    setResults(searchResults.entries || []);
    setLoading(false);
  };

  const columns = [
    { Header: "Title", accessor: "title" },
    { Header: "Content Type", accessor: "content_type_uid" },
    { Header: "Updated", accessor: "updated_at" },
  ];

  return (
    <PageLayout
      type="list"
      header={
        <PageHeader
          title={{ label: "Entry Search" }}
          content={{
            component: (
              <Search
                width="large"
                placeholder="Search entries..."
                onChange={handleSearch}
                debounceSearch={400}
              />
            ),
          }}
        />
      }
      content={
        loading ? (
          <AsyncLoader />
        ) : (
          <Table
            columns={columns}
            data={results}
            uniqueKey="uid"
            totalCounts={results.length}
          />
        )
      }
    />
  );
}

export default FullPage;
```
