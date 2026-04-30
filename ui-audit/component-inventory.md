# Component Inventory — HRYantra Payroll
> Single source of truth. Updated as extraction progresses.
> Status: 🔴 Not Started | 🟡 In Progress | ✅ Done

---

## 1. BUTTON

**Status:** 🟡 In Progress

**Found In:**
- Every page — Dashboard quick actions, Topbar "Run Payroll" CTA
- All modals — Cancel / Save / Confirm / Back / Next footer buttons
- Employees — Export Data, Filter dropdowns, ActionDropdown triggers
- Salary — Import/Export buttons, template actions
- FilterBar — Format selector toggle buttons (xlsx/csv/pdf)

**Variants Found:**
| Variant | Example | Where |
|---------|---------|-------|
| Primary (green filled) | "Run Payroll", "Finalize & Submit", "Confirm Import" | Topbar, all modal footers |
| Secondary (outlined) | "Back", "Cancel", "Save Draft" | Modal back/cancel |
| Destructive (red) | "Delete Irreversibly", "Terminate Session" | Delete modals, Profile menu |
| Ghost (no border) | "Download Template", "Documentation Schema" | Modal helper links |
| Icon only | `MoreHorizontal` trigger, modal close X | ActionDropdown, all modals |
| Toggle (selected/unselected) | xlsx/csv/pdf format picker | ExportModal |

**Sizes Found:**
- `h-10 px-4` → Standard (most buttons)
- `h-8 px-4` → Compact (sidebar items, badge area)  
- `py-1.5 px-4` → Topbar CTA "Run Payroll"
- `p-1` / `p-2` → Icon-only close buttons

**Current Issues:**
- ❌ Raw `<button>` used everywhere — `ui/button.tsx` is 100% unused in actual pages
- ❌ Padding inconsistent (`h-10` vs `py-2` vs `py-1.5`) across similar contexts
- ❌ Green color hardcoded as `#10b981`, `bg-emerald-600`, `bg-[#0ea370]` — 3 different values
- ❌ No `loading` state on raw buttons — spinner manually placed inside each
- ❌ Disabled state inconsistently applied (`disabled:opacity-50` missing on some)

**Action:**
- Use existing `ui/button.tsx` (CVA-based) — add `loading` prop + correct sizes
- Wire into ALL pages replacing raw `<button>` tags
- Add `toggle` variant for format picker pattern

---

## 2. INPUT

**Status:** 🔴 Not Started

**Found In:**
- Topbar — Global search bar
- FilterBar — Employee name/ID search
- EmployeeModal — All form fields (name, email, bank account etc.)
- SalaryModals — AssignPersonnelModal search
- AttendanceModals — search/filter inputs
- All form drawers (SalaryBuilderDrawer, EmployeeFormDrawer)

**Variants Found:**
| Variant | Example | Where |
|---------|---------|-------|
| Default text | Name, Email, Bank account fields | Modal forms |
| Search (with left icon) | Topbar search, FilterBar search, modal search | Topbar, Filter, AssignPersonnel |
| Password (with toggle) | Not present yet — needed for Settings/Auth | Future |
| Number | Salary amounts, percentages | SalaryBuilder |
| Date | Joining date field | EmployeeModal |
| Textarea | Not present — needed for notes/descriptions | Future |

**Current Issues:**
- ❌ `ui/input.tsx` exists but never used — raw `<input>` everywhere
- ❌ Height inconsistent: `h-10`, `h-8`, `py-1.5 pl-9 pr-4` — no standard height
- ❌ Focus ring inconsistent: `focus:border-[#10b981]` vs `focus:ring-2 focus:ring-[#10b981]/20` 
- ❌ Search icon positioning done differently each time (absolute left-3 vs left-9)
- ❌ Placeholder color: `placeholder:text-gray-400` vs `placeholder:text-[#94a3b8]`

**Standard to Set:**
```
Height: h-10 (standard forms), h-9 (compact/filter)
Border: border-[#e2e8f0] → focus: border-[#10b981]
Focus ring: ring-2 ring-[#10b981]/20
Placeholder: text-[#94a3b8]
Icon slot: left or right, consistent padding
```

**Action:**
- Extend `ui/input.tsx` with `leftIcon`, `rightIcon` props and `size` variant
- Replace all raw `<input>` with `<Input>` from `/ui`

---

## 3. TABLE (DataTable)

**Status:** 🟡 In Progress (shell exists, missing critical features)

**Found In:**
- Employees page — main employee roster table
- Salary page — templates table
- Attendance page — anomaly/log tables
- Dashboard — Recent Activity table
- EmployeeProfileDrawer — Payslips tab, Attendance tab (inline raw `<table>`)
- Reports & Analytics — multiple data tables

**Variants Found:**
| Type | Features | Where |
|------|----------|-------|
| Full CRUD table | Filter + Pagination + Actions col + Row click | Employees, Salary |
| Read-only table | No selection, no actions | Dashboard activity, Payslips |
| Inline mini-table | Inside a drawer/card, no separate filter | Profile Drawer tabs |

**Current Issues:**
- ❌ `ui/DataTable.tsx` exists but is incomplete — no sort, no selection, no empty state, no skeleton
- ❌ Dashboard uses a raw `<table>` entirely separate from DataTable
- ❌ EmployeeProfileDrawer builds 2 more raw `<table>` elements inline
- ❌ Pagination (`PaginationComponent`) lives in `employees/` — not shared
- ❌ No loading skeleton — data appears instantly or not at all
- ❌ No empty state component — custom text drops inline ("No directory entities match parameters")
- ❌ Sort arrows missing entirely

**Required Props API:**
```tsx
<DataTable
  columns={[
    { key: 'name', label: 'Name', sortable: true, render: (val, row) => <...> },
    { key: 'status', label: 'Status', render: (val) => <StatusBadge status={val} /> },
  ]}
  data={employees}
  loading={isLoading}
  emptyState={{ title: 'No employees', description: 'Add one to get started' }}
  selectable
  onRowClick={(row) => openDrawer(row)}
  footer={<Pagination ... />}
/>
```

**Action:**
- Rewrite `ui/DataTable.tsx` with sorting, selection, loading skeleton, empty state
- Move `PaginationComponent` to `ui/Pagination.tsx`
- Create `ui/EmptyState.tsx`
- Create `ui/SkeletonRow.tsx`

---

## 4. MODAL

**Status:** 🔴 Not Started (8 separate implementations)

**Found In:**
- `employees/EmployeeModal.tsx` — Multi-step onboarding modal
- `employees/ImportModal.tsx` — File upload modal
- `employees/ExportModal.tsx` — Export format modal
- `employees/OverrideModal.tsx` — Override confirmation
- `employees/PayrollBreakdownModal.tsx` — Payroll detail
- `employees/RunPayrollModal.tsx` — Run payroll confirm
- `salary/SalaryModals.tsx` — 4 more modals (Export, Import, Delete, Assign)
- `attendance/AttendanceModals.tsx` — Additional modals

**Total Count: 12+ modal instances** — all built from scratch with identical scaffold

**Shared Structure (duplicated 12 times):**
```
fixed inset-0 z-50 bg-black/50 backdrop-blur-sm   ← overlay (identical)
  bg-white rounded-xl shadow-xl w-full max-w-[X]   ← panel
    px-6 py-4 border-b — Header + Title + X close  ← header (identical)
    p-6 or px-8 py-6   — Body content              ← varies
    px-6 py-4 border-t bg-[#f8fafc] — Footer       ← footer (identical)
```

**Sizes Used:**
- `max-w-sm` — Confirm/delete dialogs
- `max-w-md` — Export, simple forms
- `max-w-lg` — Import with preview
- `max-w-2xl` — Employee onboarding form

**Current Issues:**
- ❌ 12 files each build their own overlay, panel, header, footer — ~40 lines each
- ❌ `ui/dialog.tsx` exists (Shadcn Dialog) but is completely unused
- ❌ No escape key close handler
- ❌ No focus trap
- ❌ Overflow handling inconsistent (`overflow-hidden` vs `max-h-[90vh]` vs no limit)
- ❌ Footer `bg-[#f8fafc]` sometimes missing

**Action:**
- Create `ui/ModalWrapper.tsx` with `size`, `title`, `footer`, `onClose` props
- Create `ui/ConfirmDialog.tsx` (wraps ModalWrapper for delete/confirm patterns)
- Migrate all 12 modals to use the wrapper — delete duplicate scaffold code
- Wire escape key + body scroll lock

---

## 5. CARD (SectionCard)

**Status:** 🔴 Not Started

**Found In:**
- EmployeeProfileDrawer — "Personal Info", "Job Info", "Bank Info", "Earnings Breakdown" cards
- Dashboard — "Payroll Readiness", "Recent Trace Log", "Approaching Limits" panels
- Salary — template item cards
- Attendance — stat mini-cards (4-col grid)
- All pages — white bg + border + rounded-xl + shadow-sm + p-5 pattern

**Count: 20+ card instances**

**Variants Found:**
| Type | Structure | Where |
|------|-----------|-------|
| Section card with title | Header with border-b + body | Profile Drawer, all detail pages |
| KPI mini-card | Icon + label + value | Dashboard KPIs, Attendance stats |
| Stat card (with trend) | `ui/StatCard.tsx` | Module overview pages |
| Alert card | Colored border + icon | Alert sections |
| Plain wrapper | Just white bg + border + rounded | Generic content container |

**Current Issues:**
- ❌ `ui/card.tsx` exists (Shadcn) but visual style doesn't match app — uses `ring-1 ring-foreground/10` not `border border-[#e2e8f0]`
- ❌ 20+ instances manually write `bg-white rounded-xl border border-gray-200 p-5 shadow-sm`
- ❌ StatCard uses `shadow-[0px_2px_8px_rgba(0,0,0,0.04)]` — different from all other cards

**Action:**
- Create `ui/SectionCard.tsx` — matches app visual style (`border-[#e2e8f0]`, `rounded-xl`, `shadow-sm`)
- Create `ui/KpiCard.tsx` — for dashboard KPI pattern
- Keep `ui/StatCard.tsx` — fix `iconBg` typing, make `aiTag` default false

---

## 6. TABS

**Status:** 🔴 Not Started (3 separate manual implementations)

**Found In:**
- `EmployeeProfileDrawer` — Overview / Salary Details / Attendance Summary / Payslips / Compliance
- Salary page — multiple sections likely tabbed
- Reports & Analytics page — chart tabs
- Attendance page — tabs between views

**Current Pattern (used 3+ times):**
```tsx
{tabs.map((tab) => (
  <button
    key={tab.id}
    onClick={() => setActiveTab(tab.id)}
    className={`pb-3 text-[13px] font-bold whitespace-nowrap border-b-2 transition-colors ${
      activeTab === tab.id
        ? 'border-[#10b981] text-[#10b981]'
        : 'border-transparent text-gray-500 hover:text-gray-700'
    }`}
  >
    {tab.label}
  </button>
))}
```

**Current Issues:**
- ❌ `ui/tabs.tsx` exists (Shadcn Tabs) but is unused
- ❌ Active state management (`useState`) duplicated in every component
- ❌ No keyboard navigation or ARIA

**Action:**
- Create `ui/TabsNav.tsx` — a controlled tabs component accepting `tabs[]` + `activeTab` + `onChange`
- This is the "underline tabs" variant (not the pill variant)
- Use in EmployeeProfileDrawer and all other tab UIs

---

## 7. SIDEBAR

**Status:** ✅ Well-Built (minor improvements only)

**Found In:**
- `components/layout/Sidebar.tsx` — only one instance, app-wide

**Current Structure:**
- Config-driven via `navSections[]` — clean pattern
- `NavItemComponent` — icon + label + badge — well-composed
- `NavSectionBlock` — section grouping with label
- Active state via `usePathname()` — correct
- Bottom "Secure Workspace" info card — nice touch

**Issues (Minor):**
- 🟠 `NavBadge` pill (amber/red numbers) is inline — extract to atom
- 🟠 No collapse/expand behavior (not critical for now)
- 🟠 Logo `<Image>` path hardcoded `/hryantra_logo_bg.png` — move to config

**Action:**
- Extract `NavBadge` → `ui/atoms/NavBadge.tsx`
- Move nav config to `lib/nav.config.ts`
- No structural refactor needed

---

## 8. HEADER / TOPBAR

**Status:** 🟡 Needs Refactor

**Found In:**
- `components/layout/Topbar.tsx` — only one instance, app-wide

**Current Structure:**
- Left: Workspace selector dropdown (raw state)
- Centre: Search input (raw `<input>`)
- Right: Alerts bell, "Run Payroll" CTA, User profile dropdown

**Issues:**
- ❌ Three dropdown menus built manually with raw state (`useState`) — not using `ui/dropdown-menu.tsx`
- ❌ Search `<input>` not using `ui/input.tsx`
- ❌ Workspace selector and profile dropdowns have no shared abstraction
- ❌ `closeDrop()` function managing state for 3 dropdowns — fragile
- 🟠 Profile avatar is inline initials — should use `Avatar` atom
- 🟠 Alert items inline — should use `SeverityBadge` and `AlertItem` molecule

**Action:**
- Replace workspace dropdown with `<DropdownMenu>` from `ui/dropdown-menu.tsx`
- Replace profile dropdown with `<DropdownMenu>`
- Replace raw `<input>` with `<Input leftIcon={<Search />}>`
- Extract `AlertItem` molecule
- Replace initials div with `<Avatar initials="SJ" />`

---

## 9. STATUS BADGE / SEVERITY BADGE

**Status:** 🔴 Not Started (most critically missing atom)

**Found In:** Everywhere — 15+ occurrences

**Patterns:**
```tsx
// Status (Active / Inactive / On Leave) — 8 occurrences:
className={`text-[12px] font-bold px-2 py-0.5 rounded
  ${status === 'Active' ? 'bg-[#10b981]/10 text-[#10b981]'
  : status === 'Inactive' ? 'bg-gray-100 text-gray-600'
  : 'bg-amber-100 text-amber-700'}`}

// Severity (High / Medium / Low) — 7 occurrences:
className={`text-[10px] font-bold uppercase tracking-widest
  ${severity === 'High' ? 'bg-red-50 text-red-600'
  : 'bg-amber-50 text-amber-600'}`}
```

**Action:**
- Create `ui/StatusBadge.tsx` mapping status→colors
- Create `ui/SeverityBadge.tsx` mapping level→colors
- Kill all 15 inline conditional class strings

---

## 10. FORM FIELD

**Status:** 🔴 Not Started (20+ inline label+input patterns)

**Found In:**
- `EmployeeModal` — 8 form fields across 4 steps
- `SalaryBuilderDrawer` — multiple fields
- `ExportModal` — scope/format fields
- All other modals with form inputs

**Current Pattern (duplicated 20+ times):**
```tsx
<div className="col-span-2 sm:col-span-1">
  <label className="block text-[12px] font-bold text-[#64748b] mb-1.5 uppercase tracking-wide">
    Field Label <span className="text-red-500">*</span>
  </label>
  <input className="w-full h-10 border border-[#e2e8f0] rounded-lg px-3 text-[14px]
    focus:outline-none focus:border-[#10b981]" />
</div>
```

**Action:**
- Create `ui/FormField.tsx` — label + required marker + child input + error message
- Create `ui/FormGrid.tsx` — responsive 2-col grid for form layouts

---

## 11. DRAWER / SLIDE PANEL

**Status:** 🔴 Not Started (4 separate implementations)

**Found In:**
- `employees/EmployeeProfileDrawer.tsx` — `max-w-3xl` right panel
- `employees/EmployeeFormDrawer.tsx` — form edit drawer
- `salary/SalaryBuilderDrawer.tsx` — salary template builder
- `attendance/AttendanceDrawers.tsx` — `w-[450px]` anomaly detail drawer

**All 4 share identical scaffold:**
```tsx
<>
  <div className="fixed inset-0 z-40 bg-[...]/40 backdrop-blur-sm" onClick={onClose} />
  <div className="fixed inset-y-0 right-0 z-50 [width] bg-white shadow-2xl flex flex-col">
    {/* sticky header */}
    {/* scrollable body */}
    {/* sticky footer */}
  </div>
</>
```

**Sizes:**
- `max-w-3xl` — EmployeeProfileDrawer
- `max-w-lg` (SalaryBuilder)
- `w-[450px]` (AnomalyDrawer) — mixed px and max-w! inconsistent

**Action:**
- Create `ui/DrawerWrapper.tsx` — slide panel with overlay, sticky header + footer, `size` prop
- Use Shadcn `ui/sheet.tsx` as the primitive base
- Standardize widths: `sm=450px`, `md=600px`, `lg=800px`
- Replace all 4 drawer implementations with `<DrawerWrapper>`

---

## 12. SPINNER / LOADING

**Status:** 🔴 Not Started (8+ duplicate inline spans)

**Found In:**
- ImportModal (employees) — inside Upload button
- ExportModal (employees) — inside Export button  
- salary/SalaryModals ImportModal — inside Import button
- salary/SalaryModals ExportModal — inside Export button
- salary/SalaryModals DeleteConfirmModal — inside Delete button
- salary/SalaryModals AssignPersonnelModal — inside Deploy button
- + 2 more modals

**Current Code (identical, duplicated 8 times):**
```tsx
<span className="w-4 h-4 border-2 border-white/30 border-t-white rounded-full animate-spin" />
```

**Action:**
- Create `ui/Spinner.tsx` with `size` (xs/sm/md) and `color` (white/brand/muted) props
- Add `loading` prop to `Button` component — renders `<Spinner>` + disables button automatically
