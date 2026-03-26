# Venus Components Reference

Complete reference for `@contentstack/venus-components` — the official Contentstack UI component library used in marketplace apps.

## Installation & Setup

```bash
npm install @contentstack/venus-components
```

**Required CSS import** (once, in your root component or entry point):

```typescript
import "@contentstack/venus-components/build/main.css";
```

**Design tokens** (optional):

```typescript
// JavaScript
import { TokenName } from "@contentstack/venus-components/build/variables.js";

// CSS
@import "@contentstack/venus-components/build/variables.css";

// SCSS
@import "@contentstack/venus-components/build/variables.scss";
```

---

## Form / Input Components

### Button

```tsx
import { Button } from "@contentstack/venus-components";

<Button buttonType="primary" onClick={handleClick}>Save</Button>
<Button buttonType="secondary" isLoading={loading} disabled={!valid}>Submit</Button>
<Button buttonType="danger" icon="Delete" onlyIcon />
<Button buttonType="outline" size="small" isFullWidth>Full Width</Button>
```

| Prop | Type | Values |
|------|------|--------|
| `buttonType` | string | `"primary"`, `"secondary"`, `"tertiary"`, `"tertiary-outline"`, `"outline"`, `"success"`, `"danger"`, `"warning"`, `"light"`, `"control"`, `"delete"`, `"bulk-delete"`, `"outline-delete"`, `"outline-success"`, `"white"`, `"link"`, `"destructive"` |
| `size` | string | `"small"`, `"regular"` |
| `icon` | string | Icon name (see Icons section) |
| `iconAlignment` | string | `"left"`, `"right"`, `"both"` |
| `onlyIcon` | boolean | Render icon-only button |
| `isLoading` | boolean | Show loading spinner |
| `disabled` | boolean | Disable button |
| `isFullWidth` | boolean | Full-width button |
| `isRounded` | boolean | Rounded corners |
| `href` | string | Render as link |
| `type` | string | `"button"`, `"submit"`, `"reset"` |

### ButtonGroup

```tsx
import { ButtonGroup } from "@contentstack/venus-components";

<ButtonGroup>
  <Button buttonType="primary">Save</Button>
  <Button buttonType="secondary">Cancel</Button>
</ButtonGroup>
```

### TextInput

```tsx
import { TextInput } from "@contentstack/venus-components";

<TextInput
  name="apiKey"
  value={apiKey}
  onChange={(e) => setApiKey(e.target.value)}
  placeholder="Enter API key"
  width="large"
  error={hasError}
  maxLength={100}
  showCharacterCount
/>
```

| Prop | Type | Values |
|------|------|--------|
| `width` | string | `"small"`, `"medium"`, `"large"`, `"x-large"`, `"full"` |
| `type` | string | HTML input type |
| `error` | boolean | Show error state |
| `maxLength` | number | Max characters |
| `showCharacterCount` | boolean | Show character count |
| `canShowPassword` | boolean | Toggle password visibility |
| `suffix` | ReactNode | Suffix element |
| `isReadOnly` | boolean | Read-only mode |
| `autoComplete` | string | HTML autocomplete |

### Textarea

```tsx
import { Textarea } from "@contentstack/venus-components";

<Textarea
  value={description}
  onChange={(e) => setDescription(e.target.value)}
  width="full"
  rows={5}
  maxLength={500}
  showCharacterCount
  error={hasError}
/>
```

| Prop | Type | Values |
|------|------|--------|
| `width` | string | Same as TextInput |
| `rows` | number | Visible rows |
| `maxLength` | number | Max characters |
| `showCharacterCount` | boolean | Show count |
| `error` | boolean | Error state |
| `disabled` | boolean | Disabled |
| `textDirection` | string | `"ltr"`, `"rtl"`, `"auto"` |
| `isReadOnly` | boolean | Read-only |

### Checkbox

```tsx
import { Checkbox } from "@contentstack/venus-components";

<Checkbox
  label="Enable feature"
  checked={enabled}
  onChange={(e) => setEnabled(e.target.checked)}
/>
<Checkbox label="Select all" indeterminate={someSelected} />
```

| Prop | Type | Description |
|------|------|-------------|
| `checked` | boolean | Checked state |
| `indeterminate` | boolean | Indeterminate state |
| `label` | string | Label text |
| `disabled` | boolean | Disabled |
| `isButton` | boolean | Button style |
| `isLabelFullWidth` | boolean | Full-width label |

### Radio

```tsx
import { Radio } from "@contentstack/venus-components";

<Radio label="Option A" checked={value === "a"} onChange={() => setValue("a")} />
<Radio label="Option B" checked={value === "b"} onChange={() => setValue("b")} />
```

| Prop | Type | Values |
|------|------|--------|
| `checked` | boolean | Selected state |
| `label` | string | Label text |
| `disabled` | boolean | Disabled |
| `radioDisplayType` | string | `"inline-block"`, `"block"` |

### Select

```tsx
import { Select } from "@contentstack/venus-components";

<Select
  options={[
    { label: "US", value: "us" },
    { label: "EU", value: "eu" },
    { label: "AU", value: "au" },
  ]}
  value={{ label: "US", value: "us" }}
  onChange={(selected) => setRegion(selected)}
  placeholder="Select region"
  isSearchable
/>

// Multi-select
<Select options={options} value={selected} onChange={setSelected} isMulti />

// Nested options
<Select options={nestedOptions} isNested />
```

| Prop | Type | Description |
|------|------|-------------|
| `options` | `{ label, value }[]` | Options array |
| `value` | object or array | Selected value(s) |
| `onChange` | function | Change handler |
| `isMulti` | boolean | Multi-select mode |
| `isSearchable` | boolean | Enable search |
| `isClearable` | boolean | Show clear button |
| `isDisabled` | boolean | Disabled |
| `placeholder` | string | Placeholder text |
| `menuPlacement` | string | Dropdown position |
| `isNested` | boolean | Nested options |
| `showCount` | boolean | Show selected count |
| `hasAddOption` | boolean | Allow adding new options |
| `error` | boolean | Error state |
| `type` | string | `"primary"`, `"secondary"` |

### AsyncSelect

Same props as Select, but loads options asynchronously.

### ToggleSwitch

```tsx
import { ToggleSwitch } from "@contentstack/venus-components";

<ToggleSwitch
  label="Dark mode"
  checked={darkMode}
  onChange={() => setDarkMode(!darkMode)}
  labelPosition="right"
/>
```

| Prop | Type | Values |
|------|------|--------|
| `checked` | boolean | On/off state |
| `defaultChecked` | boolean | Default state |
| `disabled` | boolean | Disabled |
| `label` | string | Label text |
| `labelPosition` | string | `"left"`, `"right"`, `"top"`, `"bottom"` |

### Field & FieldLabel

Wraps form inputs with label, help text, and required indicator.

```tsx
import { Field, FieldLabel } from "@contentstack/venus-components";

<Field labelText="API Key" required helpText="Found in stack settings">
  <TextInput name="apiKey" value={apiKey} onChange={handleChange} />
</Field>

// Or use FieldLabel separately
<FieldLabel htmlFor="apiKey" required error={hasError} helpText="Required field">
  API Key
</FieldLabel>
<TextInput id="apiKey" name="apiKey" value={apiKey} onChange={handleChange} />
```

### Search

```tsx
import { Search } from "@contentstack/venus-components";

<Search
  width="full"
  placeholder="Search entries..."
  onChange={(value) => setSearchTerm(value)}
  debounceSearch={300}
  onClear={() => setSearchTerm("")}
/>
```

| Prop | Type | Values |
|------|------|--------|
| `width` | string | `"small"`, `"medium"`, `"large"`, `"full"`, `"auto"` |
| `debounceSearch` | number | Debounce in ms |
| `dynamicInput` | boolean | Dynamic width |
| `onClear` | function | Clear callback |

### ColorPicker

```tsx
import { ColorPicker } from "@contentstack/venus-components";

<ColorPicker value={color} onChange={(newColor) => setColor(newColor)} />
```

### DatePicker / TimePicker / DateTimePicker

```tsx
import { DatePicker, TimePicker, DateTimePicker } from "@contentstack/venus-components";

<DatePicker initialDate={new Date()} formatType="MMMM DD, YYYY" onChange={setDate} />
<TimePicker value={time} onChange={setTime} />
<DateTimePicker initialDate={new Date()} onChange={setDateTime} withFooter />
```

### TagEditor / EditableTags

```tsx
import { EditableTags } from "@contentstack/venus-components";

<EditableTags tags={tags} onChange={(newTags) => setTags(newTags)} />
```

---

## Layout Components

### PageLayout

```tsx
import { PageLayout } from "@contentstack/venus-components";

<PageLayout
  type="list"
  header={<PageHeader title={{ label: "My App" }} />}
  content={<div>Main content</div>}
  leftSidebar={<nav>Sidebar</nav>}
/>
```

| Prop | Type | Description |
|------|------|-------------|
| `type` | string | Layout type |
| `header` | ReactNode | Header area |
| `content` | ReactNode | Main content |
| `leftSidebar` | ReactNode | Left sidebar |
| `rightSidebar` | ReactNode | Right sidebar |
| `footer` | ReactNode | Footer area |
| `mode` | string | `"compact"`, `"fullscreen"` |

### PageHeader

```tsx
import { PageHeader } from "@contentstack/venus-components";

<PageHeader
  title={{
    label: "My App",
    component: <Icon icon="Settings" />,
  }}
  content={{ component: <p>Description text</p> }}
  actions={[
    { label: "Save", type: "primary", onClick: handleSave },
  ]}
/>
```

### Box

```tsx
import { Box } from "@contentstack/venus-components";

<Box padding="20px" margin="10px 0">
  <p>Content inside box</p>
</Box>
```

### Grid

```tsx
import { Grid } from "@contentstack/venus-components";

<Grid columns="1fr 1fr 1fr" columnGap="20px" rowGap="10px">
  <div>Col 1</div>
  <div>Col 2</div>
  <div>Col 3</div>
</Grid>
```

### Line (Separator)

```tsx
import { Line } from "@contentstack/venus-components";

<Line type="solid" />
<Line type="dashed" />
```

---

## Typography

### Heading

```tsx
import { Heading } from "@contentstack/venus-components";

<Heading tagName="h1" text="Page Title" />
<Heading tagName="h3" text="Section Title" />
```

| Prop | Values |
|------|--------|
| `tagName` | `"h0"`, `"h1"`, `"h2"`, `"h3"`, `"h4"`, `"h5"`, `"h6"` |

### Paragraph

```tsx
import { Paragraph } from "@contentstack/venus-components";

<Paragraph text="Body text" variant="p1" />
<Paragraph text="Small text" variant="p3" variantStyle="bold" />
```

| Prop | Values |
|------|--------|
| `variant` | `"p1"`, `"p2"`, `"p3"` |
| `variantStyle` | `"regular"`, `"bold"` |

### Link

```tsx
import { Link } from "@contentstack/venus-components";

<Link href="https://example.com" type="external" target="_blank">
  Documentation
</Link>
```

---

## Data Display

### Table

```tsx
import { Table } from "@contentstack/venus-components";

const columns = [
  { Header: "Title", accessor: "title" },
  { Header: "Status", accessor: "status" },
  {
    Header: "Actions",
    accessor: "actions",
    Cell: ({ row }) => <Button buttonType="link" onClick={() => edit(row)}>Edit</Button>,
  },
];

<Table
  columns={columns}
  data={entries}
  uniqueKey="uid"
  totalCounts={entries.length}
  loading={isLoading}
  canPaginate
  isRowSelect
  onRowClick={(row) => console.log(row)}
  fetchTableData={(params) => fetchEntries(params)}
/>
```

| Prop | Type | Description |
|------|------|-------------|
| `columns` | array | Column definitions: `{ Header, accessor, Cell?, disableSortBy?, default? }` |
| `data` | array | Table data |
| `uniqueKey` | string | Unique row identifier field |
| `totalCounts` | number | Total row count |
| `loading` | boolean | Loading state |
| `canPaginate` | boolean | Enable pagination |
| `isRowSelect` | boolean | Row selection |
| `onRowClick` | function | Row click handler |
| `initialSortBy` | array | Default sort |
| `fetchTableData` | function | Data fetch callback |
| `columnSelector` | boolean | Column visibility toggle |

### InfiniteScrollTable

Same API as Table but with infinite scroll instead of pagination.

### Tag / Tags

```tsx
import { Tag, Tags } from "@contentstack/venus-components";

<Tags tags={["Published", "English"]} />
<Tag>Custom Tag</Tag>
```

### EntryReferenceDetails

```tsx
import { EntryReferenceDetails } from "@contentstack/venus-components";

<EntryReferenceDetails
  title="Blog Post Title"
  contentType="blog_post"
  onEdit={() => handleEdit()}
  onDelete={() => handleDelete()}
  onViewNestedEntries={() => handleViewNested()}
/>
```

### Avatar

```tsx
import { Avatar } from "@contentstack/venus-components";

<Avatar
  avatars={[{ firstName: "John", lastName: "Doe", email: "john@example.com" }]}
  type="text"
  size="small"
/>
```

| Prop | Values |
|------|--------|
| `type` | `"text"`, `"image"` |
| `size` | `"x-small"`, `"small"`, `"large"`, `"x-large"` |

### EmptyState

```tsx
import { EmptyState } from "@contentstack/venus-components";

<EmptyState
  type="primary"
  heading="No entries found"
  description="Create your first entry to get started."
  actions={[
    { label: "Create Entry", onClick: handleCreate, type: "primary" },
  ]}
  forPage="fullPage"
/>
```

| Prop | Values |
|------|--------|
| `type` | `"primary"`, `"secondary"`, `"tertiary"` |
| `forPage` | `"card"`, `"list"`, `"fullPage"`, `"empty"`, `"search"` |

---

## Navigation

### Tabs

```tsx
import { Tabs } from "@contentstack/venus-components";

<Tabs
  tabInfo={[
    { id: "general", componentTitle: "General", componentData: <GeneralTab /> },
    { id: "advanced", componentTitle: "Advanced", componentData: <AdvancedTab /> },
    { id: "disabled", componentTitle: "Disabled", disabled: true },
  ]}
  activeTab="general"
  type="primary"
/>
```

| Prop | Type | Values |
|------|------|--------|
| `tabInfo` | array | `{ id, componentTitle?, componentData?, disabled?, callBack? }[]` |
| `activeTab` | string | Active tab ID |
| `type` | string | `"primary"`, `"secondary"`, `"tertiary"` |

### Breadcrumb

```tsx
import { Breadcrumb } from "@contentstack/venus-components";

<Breadcrumb
  breadcrumbItems={[
    { name: "Home", action: () => navigate("/") },
    { name: "Settings", action: () => navigate("/settings") },
    { name: "API Keys" },
  ]}
/>
```

### Accordion

```tsx
import { Accordion } from "@contentstack/venus-components";

<Accordion title="Advanced Settings" isAccordionOpen={false}>
  <div>Collapsible content here</div>
</Accordion>
```

| Prop | Type | Description |
|------|------|-------------|
| `title` | string/ReactNode | Accordion header |
| `isAccordionOpen` | boolean | Open/closed state |
| `renderExpanded` | boolean | Render content only when open |
| `noChevron` | boolean | Hide chevron icon |
| `actions` | ReactNode | Header action buttons |
| `errorMessage` | string | Error display |

---

## Feedback / Overlays

### cbModal (Imperative Modal)

```tsx
import { cbModal } from "@contentstack/venus-components";

const { closeModal, update } = cbModal({
  component: (props) => (
    <div>
      <ModalHeader title="Confirm Action" closeModal={props.closeModal} />
      <ModalBody>
        <Paragraph text="Are you sure?" />
      </ModalBody>
      <ModalFooter>
        <ButtonGroup>
          <Button buttonType="secondary" onClick={props.closeModal}>Cancel</Button>
          <Button buttonType="primary" onClick={() => { handleConfirm(); props.closeModal(); }}>
            Confirm
          </Button>
        </ButtonGroup>
      </ModalFooter>
    </div>
  ),
  modalProps: {
    size: "small",
    shouldCloseOnEscape: true,
    shouldCloseOnOverlayClick: false,
  },
});
```

| Modal Size | Description |
|-----------|-------------|
| `"tiny"` | Very small dialog |
| `"xsmall"` | Extra small |
| `"small"` | Small dialog |
| `"medium"` | Medium dialog |
| `"large"` | Large dialog |
| `"max"` | Full-screen modal |

### ModalHeader / ModalBody / ModalFooter

```tsx
import { ModalHeader, ModalBody, ModalFooter } from "@contentstack/venus-components";

<ModalHeader title="Modal Title" closeModal={closeModal} />
<ModalBody><p>Content</p></ModalBody>
<ModalFooter>
  <Button buttonType="primary" onClick={handleSave}>Save</Button>
</ModalFooter>
```

### Tooltip

```tsx
import { Tooltip } from "@contentstack/venus-components";

<Tooltip content="Helpful information" position="top" showArrow>
  <Button buttonType="secondary">Hover me</Button>
</Tooltip>
```

| Prop | Type | Values |
|------|------|--------|
| `content` | string/ReactNode | Tooltip content |
| `position` | string | `"top"`, `"bottom"`, `"left"`, `"right"` |
| `showArrow` | boolean | Show arrow |
| `variantType` | string | `"dark"`, `"light"`, `"menuIcon"`, `"basic"` |
| `type` | string | `"primary"`, `"secondary"`, `"dynamic"` |

### ActionTooltip

```tsx
import { ActionTooltip } from "@contentstack/venus-components";

<ActionTooltip
  list={[
    { label: "Edit", action: handleEdit },
    { label: "Delete", action: handleDelete },
  ]}
>
  <Icon icon="MoreHorizontal" />
</ActionTooltip>
```

### Notification (Toast)

```tsx
import { Notification, clearAllNotifications } from "@contentstack/venus-components";

// Show notification
Notification({
  notificationContent: {
    text: "Entry saved successfully",
  },
  type: "success",
});

// Error notification
Notification({
  notificationContent: {
    text: "Failed to save",
    description: "Check your network connection",
  },
  type: "error",
});

// Clear all
clearAllNotifications();
```

| Type Values | Description |
|-------------|-------------|
| `"success"` | Green success toast |
| `"error"` | Red error toast |
| `"warning"` | Yellow warning toast |
| `"info"` | Blue info toast |

### Info

```tsx
import { Info } from "@contentstack/venus-components";

<Info content="This feature is in beta" type="warning" dismissable />
<Info content="Configuration saved" type="success" />
```

| Prop | Values |
|------|--------|
| `type` | `"light"`, `"dark"`, `"success"`, `"warning"`, `"attention"` |
| `dismissable` | boolean |

### Popover

```tsx
import { Popover } from "@contentstack/venus-components";

<Popover
  isOpen={isOpen}
  onClose={() => setIsOpen(false)}
  anchorRef={buttonRef}
  hasHeader
  headerTitle="Options"
  dismissOnClickOutside
  dismissOnEscapeKey
>
  <div>Popover content</div>
</Popover>
```

### ValidationMessage

```tsx
import { ValidationMessage } from "@contentstack/venus-components";

<ValidationMessage>This field is required</ValidationMessage>
```

---

## Dropdown

### Dropdown

```tsx
import { Dropdown } from "@contentstack/venus-components";

<Dropdown
  list={[
    { label: "Edit", action: handleEdit },
    { label: "Duplicate", action: handleDuplicate },
    { label: "Delete", action: handleDelete, disable: !canDelete },
  ]}
  type="click"
  withArrow
  closeAfterSelect
>
  <Button buttonType="secondary" icon="ChevronDown" iconAlignment="right">
    Actions
  </Button>
</Dropdown>
```

| Prop | Type | Values |
|------|------|--------|
| `list` | array | `{ label, action?, default?, value?, disable? }[]` |
| `type` | string | `"click"`, `"hover"`, `"select"` |
| `withSearch` | boolean | Searchable dropdown |
| `withArrow` | boolean | Show dropdown arrow |
| `closeAfterSelect` | boolean | Close on selection |
| `isMultiCheck` | boolean | Multi-select checkboxes |
| `highlightActive` | boolean | Highlight active item |
| `isDisabled` | boolean | Disabled state |

---

## Loading / Skeleton

### AsyncLoader

```tsx
import { AsyncLoader } from "@contentstack/venus-components";

<AsyncLoader />
```

### SkeletonTile

```tsx
import { SkeletonTile } from "@contentstack/venus-components";

<SkeletonTile numberOfTiles={3} tileHeight={20} tileWidth={200} tileBottomSpace={10} />
```

### FullPageLoader

```tsx
import { FullPageLoader } from "@contentstack/venus-components";

<FullPageLoader resourceName="entries" />
```

### ProgressBar

```tsx
import { ProgressBar } from "@contentstack/venus-components";

<ProgressBar percentage={75} type="bar" color="#6c5ce7" height={8} />
<ProgressBar percentage={50} type="circle" radius={40} stroke={4} />
```

---

## Utility Components

### Icon

```tsx
import { Icon } from "@contentstack/venus-components";

<Icon icon="Settings" size="small" />
<Icon icon="Delete" size="large" fill="red" />
<Icon icon="CheckCircle" hover hoverType="primary" />
```

| Prop | Type | Values |
|------|------|--------|
| `icon` | string | Icon name (see common names below) |
| `size` | string | `"original"`, `"tiny"`, `"small"`, `"medium"`, `"large"` |
| `active` | boolean | Active state |
| `hover` | boolean | Hover effect |
| `shadow` | boolean | Shadow effect |
| `fill` | string | Fill color |
| `stroke` | string | Stroke color |
| `disabled` | boolean | Disabled |

**Common icon names:**

- **General:** Home, Search, Filter, Setting, Settings, Save, Edit, Delete, Copy, Refresh, Close, Plus, Check, Help, Email, Upload, Download, Export, Import, Expand, Compress, Fullscreen, Minimize, Undo, Redo
- **Navigation:** ArrowDown, ArrowUp, ArrowRight, LeftArrow, RightArrow, BackArrow, CaretDown, CaretRight, ChevronDown, ChevronUp, ChevronRight, MoreHorizontal
- **Content:** Entries, Document, Image, File, Folder, Code, Link, Assets, Stacks, Dashboard, Language, Reference, ContentModel
- **Status:** CheckCircle, WarningBold, InformationCircle, Error, Success, Warning, Lock, Eye, EyeClose
- **Actions:** Publish, Unpublish, Deploy, Clone, Move, Duplicate, Rename, Create, Remove, Add

### ClipBoard

```tsx
import { ClipBoard } from "@contentstack/venus-components";

<ClipBoard copyText="text-to-copy" copyLabel="Copy to clipboard" position="top" />
```

### DragDropFile

```tsx
import { DragDropFile } from "@contentstack/venus-components";

<DragDropFile onDrop={(files) => handleFiles(files)} />
```

---

## Asset/Entry Picker Modals (Imperative)

```tsx
import { openChooseAssetModal, openEntryPickerModal } from "@contentstack/venus-components";

// Open asset chooser
openChooseAssetModal({
  onSelect: (assets) => handleAssetSelect(assets),
});

// Open entry picker
openEntryPickerModal({
  onSelect: (entries) => handleEntrySelect(entries),
});
```

---

## Charts

```tsx
import { BarGraph, PieChart, LineGraph, StackedBarGraph } from "@contentstack/venus-components";

<BarGraph data={barData} />
<PieChart data={pieData} />
<LineGraph data={lineData} />
<StackedBarGraph data={stackedData} />
```

---

## Storybook

Browse all components interactively at: https://venus-storybook.contentstack.com
