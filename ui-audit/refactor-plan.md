# Refactor Plan — HRYantra Design System
> Execution order. Do NOT skip phases. Do NOT build Phase 3 before Phase 1 is done.

---

## 📌 GROUND RULES

1. **One component at a time** — don't jump between components
2. **Test immediately** — replace one real usage per component before moving on
3. **Never hardcode colors** — always use a token
4. **Commit per component** — one PR per atom extraction
5. **Don't break existing pages** — migrate incrementally, not all at once

---

## 🥇 PHASE 1 — FOUNDATION
**Target: `packages/ui/src/tokens/` + core atoms**
**Est. time: 2–3 days**
**Must be complete before Phase 2**

---

### TASK 1.1 — Design Tokens

**File:** `packages/ui/src/tokens/colors.ts`

Current Issues:
- No semantic color scale — raw hex values scattered 40+ times
- `#10b981` used as success AND primary — no differentiation
- No warning/danger/info palette defined anywhere

Refactor Plan:
```ts
export const colors = {
  brand: {
    green: '#10b981',
    'green-dark': '#059669',
    navy: '#0f1729',
    'navy-light': '#152040',
  },
  semantic: {
    success: { DEFAULT: '#10b981', light: '#d1fae5', dark: '#059669', text: '#065f46' },
    warning: { DEFAULT: '#f59e0b', light: '#fef3c7', dark: '#d97706', text: '#92400e' },
    danger:  { DEFAULT: '#ef4444', light: '#fee2e2', dark: '#dc2626', text: '#7f1d1d' },
    info:    { DEFAULT: '#3b82f6', light: '#dbeafe', dark: '#2563eb', text: '#1e3a8a' },
  },
  neutral: {
    50:  '#f8fafc',
    100: '#f1f5f9',
    200: '#e2e8f0',
    300: '#cbd5e1',
    400: '#94a3b8',
    500: '#64748b',
    600: '#475569',
    700: '#334155',
    800: '#1e293b',
    900: '#0f172b',
  },
}
```

Priority: 🔴 CRITICAL
Action: CREATE `packages/ui/src/tokens/colors.ts` + update `tailwind.config.ts`

---

**File:** `packages/ui/src/tokens/typography.ts`

Current Issues:
- Type scale uses raw px (`text-[13px]`, `text-[12px]`, `text-[11px]`, `text-[10px]`)
- No named type tokens — impossible to scan for "what size is a label?"

Refactor Plan:
```ts
export const fontSize = {
  'micro':   ['10px', { lineHeight: '14px', fontWeight: '700' }],  // stat labels
  'caption': ['11px', { lineHeight: '16px', fontWeight: '600' }],  // table sub-text
  'label':   ['12px', { lineHeight: '16px', fontWeight: '700' }],  // form labels
  'body-sm': ['13px', { lineHeight: '20px', fontWeight: '500' }],  // table cells
  'body':    ['14px', { lineHeight: '20px', fontWeight: '400' }],  // default body
  'heading': ['28px', { lineHeight: '36px', fontWeight: '700' }],  // page H1
}
```

Priority: 🟡 HIGH
Action: ADD to `tailwind.config.ts` `theme.extend.fontSize`

---

**File:** `packages/ui/src/tokens/radius.ts`

Current Issues:
- Status badges use 3 different radii: `rounded`, `rounded-md`, `rounded-full`
- Buttons use `rounded-lg`, modals use `rounded-xl` — OK but not documented

Refactor Plan:
```ts
export const borderRadius = {
  badge: '4px',      // rounded — flat badge
  button: '8px',     // rounded-lg
  input: '8px',      // rounded-lg
  card: '12px',      // rounded-xl
  modal: '12px',     // rounded-xl
  pill: '9999px',    // rounded-full — count bubbles only
}
```

Priority: 🟠 MEDIUM
Action: Document + ADD to tailwind config

---

### TASK 1.2 — Button Component

**File:** `packages/ui/src/atoms/Button.tsx`

Current Issues:
- `ui/button.tsx` exists (CVA-based, good structure) — but 0% used in pages
- Raw `<button>` with inline Tailwind everywhere
- No `loading` state — spinner manually assembled in each usage
- Inconsistent padding (h-10 vs py-2 vs py-1.5)

Refactor Plan:
- Extend existing `ui/button.tsx` with `loading` prop
- Add size `md` = `h-10 px-5` (replace ad-hoc padding)
- Add `toggle` variant (for format picker buttons)
- Wire into Topbar "Run Payroll" first → validate → then migrate all modals

After:
```tsx
// Topbar CTA  
<Button variant="default" size="md" asChild>
  <Link href="/payroll-run"><Play className="size-3.5 fill-white" /> Run Payroll</Link>
</Button>

// Modal footer
<Button variant="outline" onClick={onClose}>Cancel</Button>
<Button variant="default" loading={isLoading} onClick={handleSave}>Save</Button>

// Destructive
<Button variant="destructive" loading={isDeleting}>Delete</Button>
```

Priority: 🔴 CRITICAL
Action: Extend + wire immediately

---

### TASK 1.3 — Spinner Atom

**File:** `packages/ui/src/atoms/Spinner.tsx`

Current Issues:
- `<span className="w-4 h-4 border-2 border-white/30 border-t-white rounded-full animate-spin" />`
- Duplicated 8 times, always inside a button

Refactor Plan:
- Pure component, no state
- Props: `size: 'xs' | 'sm' | 'md'`, `color: 'white' | 'brand' | 'muted'`
- Used internally by `Button[loading]` — also exportable

Priority: 🔴 CRITICAL (prerequisite for Button loading state)
Action: CREATE — trivial, do first

---

### TASK 1.4 — StatusBadge + SeverityBadge

**File:** `packages/ui/src/atoms/StatusBadge.tsx`

Current Issues:
- 15+ inline conditional class strings — scattered across tables, drawers, topbar
- Status uses different hex values in different files (minor inconsistency)

Refactor Plan:
```tsx
// StatusBadge — for entity state
<StatusBadge status="Active" />    // → green pill
<StatusBadge status="Inactive" />  // → gray pill
<StatusBadge status="On Leave" />  // → amber pill

// SeverityBadge — for alerts/risks
<SeverityBadge level="High" />     // → red
<SeverityBadge level="Medium" />   // → amber
<SeverityBadge level="Low" />      // → blue
<SeverityBadge level="Critical" /> // → dark red
```

Priority: 🔴 CRITICAL — fixes inconsistency across entire app
Action: CREATE both — simple CVA components

---

## 🥈 PHASE 2 — CORE SYSTEM
**Target: Form system, Modal, Drawer, Table**
**Est. time: 3–4 days**
**Prerequisite: Phase 1 complete**

---

### TASK 2.1 — FormField + FormGrid

**File:** `packages/ui/src/molecules/FormField.tsx`

Current Issues:
- `label + input + error` pattern duplicated 20+ times
- Required asterisk (`<span className="text-red-500">*</span>`) assembled manually
- No error display pattern — most forms use `alert()` instead

Refactor Plan:
```tsx
<FormField label="Legal Full Name" required error={errors.name}>
  <Input type="text" placeholder="e.g. Alex Sterling" />
</FormField>

<FormGrid cols={2}>
  <FormField label="Corporate Email" required>
    <Input type="email" />
  </FormField>
  <FormField label="Primary Country" required>
    <Select options={countries} />
  </FormField>
</FormGrid>
```

Priority: 🟡 HIGH
Action: CREATE — then migrate EmployeeModal immediately (clearest test case)

---

### TASK 2.2 — ModalWrapper

**File:** `packages/ui/src/molecules/ModalWrapper.tsx`

Current Issues:
- 12 modals each build their own 40-line overlay+panel+header+footer
- No escape key handling
- No scroll lock
- `max-w` hardcoded differently each time

Refactor Plan:
```tsx
<ModalWrapper
  open={open}
  onClose={onClose}
  title="Onboard New Employee"
  size="lg"                     // sm | md | lg | xl
  footer={
    <>
      <Button variant="outline" onClick={onClose}>Cancel</Button>
      <Button loading={saving} onClick={handleSave}>Save</Button>
    </>
  }
>
  {/* form content */}
</ModalWrapper>
```

Priority: 🔴 CRITICAL
Action: CREATE → migrate EmployeeModal → then all others

---

### TASK 2.3 — ConfirmDialog

**File:** `packages/ui/src/molecules/ConfirmDialog.tsx`

Current Issues:
- `DeleteConfirmModal` in SalaryModals is specific to salary deletion
- Same pattern needed everywhere (logout confirm, override confirm, payroll run confirm)

Refactor Plan:
```tsx
<ConfirmDialog
  open={open}
  onClose={onClose}
  onConfirm={handleDelete}
  variant="destructive"
  title="Delete Template?"
  description="This action cannot be undone. 89 employees will lose their salary structure."
  confirmLabel="Delete"
  loading={isDeleting}
/>
```

Priority: 🟡 HIGH
Action: CREATE + replace SalaryModals.DeleteConfirmModal

---

### TASK 2.4 — DrawerWrapper

**File:** `packages/ui/src/molecules/DrawerWrapper.tsx`

Current Issues:
- 4 drawers each build 50+ lines of slide panel scaffold
- Width inconsistent: `w-[450px]` (Anomaly) vs `max-w-3xl` (Profile) — mix of px and max-w

Refactor Plan:
```tsx
<DrawerWrapper
  open={open}
  onClose={onClose}
  title="Employee Profile"
  size="lg"                   // sm=450px | md=600px | lg=800px
  header={<TabsNav tabs={tabs} ... />}
  footer={<Button onClick={onEdit}>Edit Profile</Button>}
>
  {/* content */}
</DrawerWrapper>
```

Priority: 🔴 CRITICAL
Action: CREATE using Shadcn `ui/sheet.tsx` as primitive → migrate all 4 drawers

---

### TASK 2.5 — DataTable (Full Rewrite)

**File:** `packages/ui/src/data/DataTable.tsx`

Current Issues:
- Current version renders rows only — no sort, no selection, no states
- Dashboard, profile drawer, attendance all build raw `<table>` independently
- No `EmptyState`, no `SkeletonRow`

Refactor Plan:
```tsx
<DataTable
  columns={COLS}
  data={data}
  loading={isLoading}
  selectable
  sortable
  onRowClick={openProfile}
  emptyState={<EmptyState title="No employees" cta={<Button>Add</Button>} />}
  footer={
    <Pagination
      total={total}
      page={page}
      perPage={perPage}
      onPageChange={setPage}
    />
  }
/>
```

Sub-tasks:
1. `DataTable.tsx` — full rewrite with sort + selection + loading prop
2. `SkeletonRow.tsx` — animated pulse, accepts `cols` count
3. `EmptyState.tsx` — icon + title + description + optional action
4. `Pagination.tsx` — promote from `employees/PaginationComponent.tsx`

Priority: 🔴 CRITICAL
Action: Full rewrite — most impactful single change in the whole system

---

### TASK 2.6 — Input (Extended)

**File:** `packages/ui/src/atoms/Input.tsx`

Current Issues:
- `ui/input.tsx` exists but height is `h-8` — too short for forms (need `h-10`)
- No `leftIcon`/`rightIcon` slot for search inputs

Refactor Plan:
- Extend existing `ui/input.tsx` with `size: 'sm' | 'md'` variant (h-8 | h-10)
- Add `leftIcon`, `rightIcon` slots
- Fix focus ring to match brand: `focus:border-[#10b981] focus:ring-2 focus:ring-[#10b981]/20`

Priority: 🟡 HIGH
Action: Extend — replace all raw `<input>` in FilterBar + Topbar first

---

### TASK 2.7 — TabsNav

**File:** `packages/ui/src/molecules/TabsNav.tsx`

Current Issues:
- 3 manual tab UIs — each with their own `useState` + `border-b-2` className logic

Refactor Plan:
```tsx
<TabsNav
  tabs={[
    { id: 'overview', label: 'Overview' },
    { id: 'salary', label: 'Salary Details' },
  ]}
  activeTab={activeTab}
  onChange={setActiveTab}
/>
```

Priority: 🟠 MEDIUM
Action: CREATE — migrate EmployeeProfileDrawer tabs

---

## 🥉 PHASE 3 — ADVANCED PATTERNS
**Target: FilterBar, DataTableLayout, FileUpload, Notification system**
**Est. time: 2–3 days**
**Prerequisite: Phase 2 complete**

---

### TASK 3.1 — FilterBar (Generic)

**File:** `packages/ui/src/molecules/FilterBar.tsx`

Current Issues:
- Hardcoded to Employee filters (Country, Risk Level, Status options)
- Not usable for Attendance, Salary, or Reports pages

Refactor Plan:
```tsx
type FilterConfig = {
  key: string
  label: string
  options: string[]
}

<FilterBar
  filters={filters}
  onFiltersChange={setFilters}
  filterConfig={[
    { key: 'country', label: 'Country', options: ['USA', 'UK', 'India'] },
    { key: 'status', label: 'Status', options: ['Active', 'Inactive'] },
  ]}
  searchPlaceholder="Search by name, ID..."
  onSearch={setSearch}
  actions={<Button onClick={onExport}>Export</Button>}
/>
```

Priority: 🟡 HIGH
Action: Generalize — currently tightly coupled to Employee data

---

### TASK 3.2 — ActionDropdown (Generic)

**File:** `packages/ui/src/molecules/ActionDropdown.tsx`

Current Issues:
- Hardcoded: View Profile, Edit Employee, Mark Active/Inactive, Delete
- Can't reuse for Salary templates or Attendance records

Refactor Plan:
```tsx
type ActionItem = {
  label: string
  icon: LucideIcon
  onClick: () => void
  variant?: 'default' | 'destructive'
}

<ActionDropdown
  actions={[
    { label: 'View Profile', icon: User, onClick: () => openDrawer(row) },
    { label: 'Edit', icon: Edit3, onClick: () => openEdit(row) },
    { label: 'Delete', icon: Trash2, onClick: () => confirmDelete(row), variant: 'destructive' },
  ]}
/>
```

Priority: 🟡 HIGH
Action: Generalize + replace employees/ActionDropdown

---

### TASK 3.3 — FileUpload

**File:** `packages/ui/src/molecules/FileUpload.tsx`

Current Issues:
- Drag zone with `border-dashed` + `UploadCloud` built 3 times
- CSV preview only in salary version — employee version simpler

Refactor Plan:
```tsx
<FileUpload
  accept=".csv,.xlsx"
  maxSizeMB={10}
  onFile={handleFile}
  preview={selectedFile ? { name: selectedFile.name, size: selectedFile.size } : null}
  onRemove={() => setSelectedFile(null)}
/>
```

Priority: 🟠 MEDIUM
Action: CREATE → replace both import modals

---

### TASK 3.4 — DataTableLayout Pattern

**File:** `packages/ui/src/patterns/DataTableLayout.tsx`

Current Issues:
- FilterBar + DataTable + Pagination assembled differently on each page

Refactor Plan:
```tsx
<DataTableLayout
  filterBar={<FilterBar ... />}
  table={<DataTable ... />}
/>
// Handles spacing, border, overflow as a unit
```

Priority: 🟠 MEDIUM
Action: CREATE after FilterBar and DataTable are both done

---

### TASK 3.5 — PageHeader

**File:** `packages/ui/src/layout/PageHeader.tsx`

Current Issues:
- Every page has its own `<h1>` + description + actions — no consistent layout

Refactor Plan:
```tsx
<PageHeader
  title="Employees"
  description="Manage your global workforce roster."
  actions={
    <>
      <Button variant="outline" onClick={openImport}>Import</Button>
      <Button onClick={openAdd}>Add Employee</Button>
    </>
  }
/>
```

Priority: 🟠 MEDIUM
Action: CREATE + apply to all 8 module pages

---

### TASK 3.6 — SectionCard

**File:** `packages/ui/src/molecules/SectionCard.tsx`

Current Issues:
- 20+ instances of `bg-white rounded-xl border border-gray-200 p-5 shadow-sm`
- Section title style also duplicated

Refactor Plan:
```tsx
<SectionCard title="Personal Info" className="...">
  {children}
</SectionCard>
// Renders: white bg + border + rounded-xl + shadow-sm + optional titled header
```

Priority: 🟠 MEDIUM
Action: CREATE + migrate EmployeeProfileDrawer cards first

---

## 🎨 PHASE 4 — CLEANUP & STANDARDIZATION
**Target: Wire tokens into Tailwind, kill remaining inline colors**
**Est. time: 1–2 days**

- [ ] Update `tailwind.config.ts` with full semantic token palette
- [ ] Replace all `text-[#10b981]` with `text-brand-green`
- [ ] Replace all `bg-[#f8fafc]` with `bg-neutral-50`
- [ ] Replace all `border-[#e2e8f0]` with `border-neutral-200`  
- [ ] Standardize badge border radius — pick `rounded` and apply everywhere
- [ ] Move `PaginationComponent` from `employees/` to `ui/Pagination.tsx`
- [ ] Move `RiskIndicator` from `employees/` to `ui/data/RiskIndicator.tsx`
- [ ] Delete `employees/ExportModal.tsx` — replace with generic version
- [ ] Delete `salary/SalaryModals.tsx` ExportModal + ImportModal — use generic versions

---

## 📊 EFFORT SUMMARY

| Task | Priority | Effort | Phase |
|------|----------|--------|-------|
| Design Tokens (colors) | 🔴 P1 | 1h | 1 |
| Spinner atom | 🔴 P1 | 30m | 1 |
| StatusBadge + SeverityBadge | 🔴 P1 | 1h | 1 |
| Button (extend + wire) | 🔴 P1 | 2h | 1 |
| ModalWrapper | 🔴 P1 | 2h | 2 |
| DrawerWrapper | 🔴 P1 | 2h | 2 |
| DataTable (full rewrite) | 🔴 P1 | 4h | 2 |
| FormField + FormGrid | 🟡 P2 | 2h | 2 |
| Input (extend) | 🟡 P2 | 1h | 2 |
| ConfirmDialog | 🟡 P2 | 1h | 2 |
| TabsNav | 🟡 P2 | 1h | 2 |
| FilterBar (generic) | 🟡 P2 | 2h | 3 |
| ActionDropdown (generic) | 🟡 P2 | 1h | 3 |
| FileUpload | 🟠 P3 | 2h | 3 |
| PageHeader | 🟠 P3 | 1h | 3 |
| SectionCard | 🟠 P3 | 1h | 3 |
| DataTableLayout | 🟠 P3 | 1h | 3 |
| Tailwind token cleanup | 🟢 P4 | 2h | 4 |
