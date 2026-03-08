# Frontend Guide

The frontend is a Next.js 15 application with React 19, TypeScript, Tailwind CSS, and shadcn/ui components.

## Pages

### Dashboard (`/`)

The home page provides an overview of the entire platform.

**Sections:**
- **KPI Cards** — Total counts for transactions, rents, valuations, and uploads. Each links to its detail page.
- **Top Areas** — Top 5 areas ranked by total activity across datasets, showing transaction count, rent count, and average price.
- **Recent Uploads** — Latest file uploads with dataset type, filename, row counts, and status badge (success/partial/failed).
- **Data Quality** — Tabbed panel showing quality check results. Two tabs:
  - **Issues** — Checks with `fail` or `warn` status, color-coded (red/amber)
  - **Passing** — Checks with `pass` status, shown with green checkmarks
  - Defaults to Issues tab when problems exist, Passing tab otherwise

**API calls:** `/stats`, `/quality`, `/uploads`, `/areas?limit=5`

---

### Transactions (`/transactions`)

Filterable, sortable, paginated table of all property transactions.

**Filters (collapsible panel):**
- Area name (text search)
- Transaction group (Sales / Mortgages / Gifts)
- Property type (Unit / Villa / Land / Building)
- Rooms
- Date range (from/to)
- Amount range (min/max AED)

**Sortable columns:** Date, Amount, Area (sqm)

**Features:** Page size selector (20/50/100), "Showing X–Y of Z" indicator, active filter count badge.

---

### Rent Contracts (`/rents`)

Filterable, sortable, paginated table of Ejari rental registrations.

**Filters:**
- Area name
- Contract type (New / Renew)
- Property type (Flat / Villa / Office / Warehouse / Labor Camps)
- Date range
- Annual amount range

**Sortable columns:** Start Date, Annual Amount

---

### Valuations (`/valuations`)

Filterable, sortable, paginated table of property valuations.

**Filters:**
- Area name
- Property type (Unit / Land / Building)
- Procedure year
- Worth range (min/max AED)

**Sortable columns:** Date, Worth, Total Value

---

### Areas (`/areas`)

Browse all Dubai areas with activity summaries.

**Features:**
- Search bar with real-time filtering and count indicator ("X of Y areas")
- Responsive card grid (2 columns mobile, 3 columns desktop)
- Each card shows: area name, transaction count, rent count, valuation count, average price
- Click a card to navigate to the area detail page
- Loading skeletons and empty state

---

### Area Detail (`/areas/[name]`)

Cross-dataset statistics for a single area.

**Sections:**
- **Transactions** — Count, average price, min/max, average area (sqm)
- **Rent Contracts** — Count, average annual rent, min/max, average area
- **Valuations** — Count, average value, min/max, average area

Links to filtered transaction and rent tables for the area.

---

### Map (`/map`)

Interactive geospatial visualization of Dubai real estate data. See [Map Visualization](Map-Visualization) for full details.

---

### Upload (`/upload`)

CSV upload interface for DLD data files.

**Features:**
- Drag-and-drop file zone (or click to browse)
- Auto-detects dataset type on upload
- Progress spinner during processing
- Result card: dataset type, rows received/inserted/duplicate/rejected
- Upload history table below with status badges

## Shared Components

| Component | Location | Purpose |
|-----------|----------|---------|
| `DataTable` | `components/data/DataTable.tsx` | Reusable table with sorting, pagination, page size selector |
| `FilterPanel` | `components/data/FilterPanel.tsx` | Collapsible filter panel with text/select/date/number fields |
| `QualityChecksPanel` | `components/dashboard/QualityChecksPanel.tsx` | Tabbed Issues/Passing panel for quality checks |
| `Sidebar` | `components/layout/Sidebar.tsx` | Collapsible navigation sidebar |
| `KpiCard` | Inline in dashboard | Stat card with icon and value |

## Styling

- **Theme:** Olive green primary color (`--primary: #545f2a`)
- **CSS Variables:** All colors use CSS custom properties for consistency
- **shadcn/ui:** Button, Card, Badge, Skeleton, and other Radix-based components
- **Tailwind CSS v4:** Utility-first styling with responsive breakpoints
