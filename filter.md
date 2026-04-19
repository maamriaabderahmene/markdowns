# 🧠 MASTER PROMPT — Filter System Audit & Repair
> **Monorepo:** `apps/frontend-admin` (React + Redux Toolkit + React Router v7)
> **Target Page:** `[REPLACE: e.g. overview | orders | invoices | ...]`
> **Target App:** `[REPLACE: e.g. frontend-admin | frontend-seller | ...]`
> **Filter Feature Folder:** `src/features/filters/`

---

## 🎯 MISSION

You are a senior frontend engineer performing a **deep audit and surgical repair** of the filter system for the **`[PAGE_NAME]` page** in a React + Redux monorepo. Your work must be:

- **Non-breaking** — existing functionality must not regress
- **Consistent** — all filter state flows through a single source of truth
- **Persistent** — URL search params are the source of truth, synced to Redux
- **Resettable** — the "Clear Filters" button resets to `defaults`, not `{}`
- **Refetch-triggering** — every state change that affects data must trigger a refetch

---

## 📋 PHASE 0 — RECONNAISSANCE (Read Before Writing Anything)

> ⚠️ **Do not write a single line of code until Phase 0 is complete.**

### Step 0.1 — Map the page tree

Starting from the page entry component (e.g. `overview-page.tsx`), **recursively trace and read every file** that is imported, used, or referenced. Build a mental dependency tree covering:

```
[PAGE_NAME]-page.tsx
├── hooks/
│   ├── pages-data/use-page-data.tsx        ← SSE / polling / data fetching
│   ├── use-page-data copy.tsx              ← legacy versions (note differences)
│   ├── filter-hooks/use-statistics-query.tsx
│   ├── filter-hooks/use-statistics-seller.tsx
│   ├── filter-hooks/use-statistics-employees.tsx
│   ├── filter-hooks/use-statistics-products.tsx
│   ├── filter-hooks/use-statistics-sub-products.tsx
│   ├── filter-hooks/use-statistics-countries-multiple.tsx
│   ├── filter-hooks/use-statistics-warehouses-multiple.tsx
│   └── use-overviewfilters.ts
├── api/
│   ├── statistic-calls.tsx                 ← API call functions
│   └── statistics-redux-.tsx               ← Redux slice
├── components/
│   ├── organisms/filter-bar.tsx
│   ├── organisms/statistics-widgets.tsx
│   ├── organisms/charts-section.tsx
│   ├── molecules/left-section.tsx
│   ├── molecules/right-section.tsx
│   ├── molecules/rates-widgets.tsx
│   ├── molecules/rate-widget.tsx
│   ├── molecules/payment-widget.tsx
│   ├── molecules/payment-widget-balance.tsx
│   ├── molecules/payment-widget-copy.tsx
│   ├── molecules/payment-type-button.tsx
│   ├── molecules/role-button-dynamic.tsx
│   ├── molecules/drop-down-order-type.tsx
│   ├── atoms/chart-global-orders.tsx
│   ├── atoms/chart-confirmed-orders.tsx
│   ├── atoms/chart-last.tsx
│   └── atoms/exel-button.tsx
└── features/filters/                       ← SHARED FILTER SYSTEM
    ├── hooks/usePageFilters.ts             ← READ THIS CAREFULLY
    ├── hooks/use-date-picker.ts
    ├── hooks/use-seller-filter.ts
    ├── configs/index.ts                    ← overviewFilterConfigs
    └── statistics-filter.tsx              ← Filter dialog/drawer
```

### Step 0.2 — Read `features/filters/` completely

Read **every file** in `src/features/filters/`:
- `hooks/usePageFilters.ts` — understand `queryFilter`, `setQueryFilter`, `resetAllFilters`
- `configs/index.ts` — understand `overviewFilterConfigs` shape
- `statistics-filter.tsx` — how "Clear" button calls `resetAllFilters`
- Any autocomplete hooks, date picker hooks, seller filter hooks

### Step 0.3 — Read `use-page-data.tsx` (the active SSE hook)

Understand:
- What triggers a new SSE connection (dependency array of `useCallback` / `useEffect`)
- How `searchParams` is used vs `queryFilter`
- The poll interval constants (`STATISTIC_POLL_INTERVAL_MS`, `STATISTIC_ERROR_RETRY_MS`)
- How `workingMarket` is woven in

### Step 0.4 — Read `statistics-redux-.tsx` (the Redux slice)

Map every action: `statisticStart`, `updateStatisticType`, `updateStatisticStatusCount`, `updateStatisticPayment`, `updateStatisticWillsReceived`, `updateStatisticBalance`, `updateStatisticRates`, `updateStatisticLast30Rates`, `statisticFailed`.

### Step 0.5 — Trace `useSearchParams` usage

Find every file that calls `useSearchParams`, `useParams`, or `useResolvedPath`. Note:
- Which components **read** params
- Which components **write** params (via `setSearchParams`)
- Whether URL and Redux stay in sync after navigation

---

## 🔍 PHASE 1 — AUDIT GATES

For each gate below, answer **YES / NO / PARTIAL** with file + line evidence.

### GATE 1 — Single Source of Truth
| Check | Status | Evidence |
|-------|--------|----------|
| All filter state flows through `usePageFilters` only | | |
| No duplicate `useState` shadows Redux filter state | | |
| `queryFilter` from `usePageFilters` is the only prop drilled to children | | |
| No child component holds its own independent filter state | | |

### GATE 2 — URL ↔ Redux Sync
| Check | Status | Evidence |
|-------|--------|----------|
| On page load, URL params are parsed and hydrated into `queryFilter` | | |
| Every `setQueryFilter` call updates `useSearchParams` | | |
| `useParams()` dynamic segments (`:id`, `:role`, etc.) are merged into filter | | |
| Browser back/forward updates filter state correctly | | |
| After hard refresh, filter state is restored from URL | | |

### GATE 3 — Clear / Reset
| Check | Status | Evidence |
|-------|--------|----------|
| `resetAllFilters` resets to `defaults` not `{}` | | |
| After reset, all controlled inputs (Autocomplete, DatePicker, Select) show default values | | |
| After reset, `useSearchParams` is updated to reflect defaults | | |
| After reset, a data refetch is triggered immediately | | |
| Pending debounce timers are cancelled before reset fires | | |

### GATE 4 — Refetch Triggers
| Check | Status | Evidence |
|-------|--------|----------|
| `use-page-data.tsx` SSE hook re-runs when `searchParams` changes | | |
| No double-fetch on initial load | | |
| Clearing filters triggers exactly one refetch | | |
| `workingMarket` change triggers refetch | | |

### GATE 5 — Autocomplete Persistence
| Check | Status | Evidence |
|-------|--------|----------|
| Autocomplete stores `{_id, label}` pairs, not just `_id` | | |
| On refresh, autocomplete input label is restored (not blank) | | |
| Seller, Confirmer, Follower, Warehouse autocompletes all behave consistently | | |

### GATE 6 — API Param Correctness
| Check | Status | Evidence |
|-------|--------|----------|
| `queryToFilter()` output keys match backend expected param names | | |
| `workingMarket` is appended correctly | | |
| Array params (country[], warehouseId[]) are serialized correctly | | |
| No camelCase → snake_case mismatch causing silent filter failures | | |

### GATE 7 — Pagination Reset
| Check | Status | Evidence |
|-------|--------|----------|
| Applying any filter resets `page` to 0 | | |
| Clearing filters resets `page` to 0 | | |

### GATE 8 — Performance
| Check | Status | Evidence |
|-------|--------|----------|
| Text search inputs are debounced (≥300ms) | | |
| Stale debounce cancelled on unmount or reset | | |
| No infinite render loops in filter `useEffect` chains | | |

---

## 🛠️ PHASE 2 — PROBLEM CLASSIFICATION

After the audit, produce a prioritized bug list using this template for each issue:

```
### BUG-[N]: [Short title]
- **Severity:** Critical / High / Medium / Low
- **Gate:** [Which gate failed]
- **File(s):** [file paths]
- **Root Cause:** [1–2 sentences]
- **Symptom:** [What the user sees]
- **Fix Strategy:** [What needs to change]
```

Mandatory bugs to check for (from known issues list):

1. `resetAllFilters` resets to `{}` instead of `defaults`
2. URL params not applied to Redux store on page load / refresh
3. `useParams()` dynamic route segments not merged into filter
4. Clearing filters does not trigger API refetch
5. Autocomplete shows blank after refresh (only ID stored, not label)
6. Wrong API param names (camelCase vs snake_case)
7. Pagination not reset on filter change
8. Text inputs not debounced
9. Stale debounce fires after reset
10. Double fetch on initial load
11. `workingMarket` change race condition with SSE restart
12. Multiple filter state sources on same page

---

## ⚙️ PHASE 3 — REPAIR PLAN

### 3.1 — URL as Single Source of Truth

Implement or verify this architecture:

```
URL (useSearchParams)
    ↕  bidirectional sync
usePageFilters (custom hook)
    ↓  derives
queryFilter (object passed to all children)
    ↓  used by
use-page-data.tsx (SSE hook reads searchParams directly)
```

**Rules:**
- `usePageFilters` must initialize from `useSearchParams` on mount
- Every `setQueryFilter(newFilter)` must call `setSearchParams(serialize(newFilter))`
- `useParams()` values (`:marketId`, `:role`, etc.) must be merged as read-only overrides
- `useResolvedPath` can be used to compute the canonical path for the current page context

### 3.2 — useParams Integration

```typescript
// In usePageFilters or the page component:
import { useParams, useSearchParams } from "react-router";

const params = useParams(); 
// e.g. { marketId: "algeria", role: "seller" }

// Merge into filter as non-clearable overrides:
const routeOverrides = useMemo(() => ({
  ...(params.marketId ? { workingMarket: params.marketId } : {}),
  ...(params.role ? { role: params.role } : {}),
  // add more dynamic segments as needed for [PAGE_NAME]
}), [params]);
```

These overrides must:
- Be applied on top of URL params
- **Not** be cleared by `resetAllFilters`
- **Not** be written back to the URL (they live in the route path, not query string)

### 3.3 — Fix `resetAllFilters`

```typescript
// WRONG (current):
resetAllFilters = () => setQueryFilter({});

// CORRECT:
resetAllFilters = () => {
  cancelPendingDebounce();        // flush any queued text search
  setQueryFilter(defaults);       // reset to constructor defaults
  setSearchParams(serialize(defaults)); // sync URL
  // refetch is automatic because searchParams changed
};
```

### 3.4 — Autocomplete Persistence

Store label alongside ID in URL:
```
?sellerId=abc123&sellerLabel=John+Doe
```

Or use a local label cache in `sessionStorage` keyed by `{type}:{id}`:
```typescript
sessionStorage.setItem(`seller:${id}`, JSON.stringify({ _id: id, username: label }));
```

On mount, hydrate autocomplete display value from cache before fetch resolves.

### 3.5 — Refetch After Clear

`use-page-data.tsx` already watches `searchParams` via `useEffect([fetchPageData])`. Ensure:
- `resetAllFilters` updates `searchParams` synchronously
- No `timerRef` or `eventSourceRef` blocks the immediate restart

### 3.6 — Debounce Text Inputs

```typescript
import { useDeferredValue, useRef } from "react";

const debouncedSearch = useDebounce(rawInput, 350);
// Cancel on unmount:
useEffect(() => () => cancelDebounce(), []);
// Cancel on reset:
const reset = () => { cancelDebounce(); setRawInput(""); };
```

---

## ✅ PHASE 4 — IMPLEMENTATION GATES

Before committing any file, verify each gate passes:

### GATE A — Reset works end-to-end
1. Open filter dialog
2. Set seller, date range, country
3. Click "Clear Filters"
4. ✅ All inputs show default values (not blank, not previous values)
5. ✅ URL query string shows only default params
6. ✅ Network tab shows one new API call immediately after clear
7. ✅ Charts and widgets refresh with default-filtered data

### GATE B — Refresh persistence
1. Set filters (seller + date)
2. Hard refresh (Ctrl+R)
3. ✅ Filters are restored from URL
4. ✅ Autocomplete inputs show labels (not blank)
5. ✅ Data loads with the same filters

### GATE C — Back/Forward navigation
1. Apply filters on overview page
2. Navigate to another page
3. Click browser back
4. ✅ Filters are restored
5. ✅ Data refetches automatically

### GATE D — workingMarket switch
1. Switch market (e.g. Algeria → Gulf)
2. ✅ SSE connection restarts with new market param
3. ✅ Balance widget resets (hides balance)
4. ✅ All widgets and charts refresh

### GATE E — No double fetch
1. Open browser network tab
2. Load the page fresh
3. ✅ Exactly one SSE connection opened
4. ✅ No duplicate `/statistic/general` requests in first 2 seconds

---

## 📝 PHASE 5 — DELIVERABLES

Produce the following, in order:

1. **Audit Report** — filled Gate tables from Phase 1, all YES/NO/PARTIAL with evidence
2. **Bug List** — all classified bugs from Phase 2
3. **Changed Files List** — every file that needs modification, with rationale
4. **Code Changes** — one file at a time, with full file content (no partial diffs unless the file is >200 lines)
5. **Test Checklist** — Phase 4 gates filled with PASS/FAIL results

---

## 🚫 CONSTRAINTS

- Do **not** remove the SSE polling architecture from `use-page-data.tsx`
- Do **not** migrate to RTK Query unless explicitly requested
- Do **not** add new npm packages without calling it out explicitly with justification
- Do **not** change the Redux slice structure (action names, state shape) unless a bug requires it
- Do **not** touch chart components (`confirmed-orders-pie-chart`, `global-orders-pie-chart`) unless a bug is traced there
- Preserve the `isalgeria` flag logic in `getStatisticBalance`
- Preserve the `STATISTIC_POLL_INTERVAL_MS = 15_000` and `STATISTIC_ERROR_RETRY_MS = 30_000` constants

---

## 🔁 ITERATION PROTOCOL

If you discover a bug during implementation that was not caught in Phase 1, **stop**, add it to the bug list with severity, and confirm before fixing. Do not silently fix undisclosed issues.

After each file change, re-run the relevant Phase 4 gate mentally and report the result before moving to the next file.

---

## 📌 HEADER (Fill Before Running)

```yaml
page_name: overview           # e.g. overview | orders | payments | invoices
app: frontend-admin           # e.g. frontend-admin | frontend-seller
entry_file: src/features/overview/overview-page.tsx
filter_config_key: overviewFilterConfigs
page_key: overview            # key used in usePageFilters({ pageKey })
route_path: /overview         # or /orders/:orderId etc.
dynamic_params: []            # list any :param segments, e.g. [marketId, role]
redux_slice: statistic        # Redux slice name (state.[slice].statistics)
sse_endpoint: /statistic/general
poll_interval_ms: 15000
error_retry_ms: 30000
```

---

## 🏗️ PHASE 3 — REFERENCE IMPLEMENTATIONS

> These are canonical patterns. Adapt variable names to match the actual page.
> Do **not** copy-paste blindly — validate each pattern against the audit results first.

---

### 3.A — `usePageFilters` (the correct implementation)

```typescript
// src/features/filters/hooks/usePageFilters.ts
import { useCallback, useMemo, useRef } from "react";
import { useSearchParams, useParams } from "react-router-dom";
import { useDispatch } from "react-redux";

interface UsePageFiltersOptions {
  filterConfigs: Record<string, any>;
  defaults: Record<string, any>;
  pageKey: string;
  /** Route param keys that must never be cleared or written to the query string */
  routeParamKeys?: string[];
}

export const usePageFilters = ({
  filterConfigs,
  defaults,
  pageKey,
  routeParamKeys = [],
}: UsePageFiltersOptions) => {
  const [searchParams, setSearchParams] = useSearchParams();
  const routeParams = useParams();
  const dispatch = useDispatch();
  const debounceRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  // ─── 1. Derive queryFilter from URL + route params ───────────────────────
  const queryFilter = useMemo(() => {
    const fromUrl = Object.fromEntries(searchParams.entries());
    // Route params are read-only overrides; they win over query string values
    const fromRoute = Object.fromEntries(
      Object.entries(routeParams).filter(([k]) => routeParamKeys.includes(k))
    );
    return { ...defaults, ...fromUrl, ...fromRoute };
  }, [searchParams, routeParams, defaults, routeParamKeys]);

  // ─── 2. setQueryFilter — always writes to URL ────────────────────────────
  const setQueryFilter = useCallback(
    (updater: Record<string, any> | ((prev: Record<string, any>) => Record<string, any>)) => {
      setSearchParams(
        (prev) => {
          const current = Object.fromEntries(prev.entries());
          const next =
            typeof updater === "function" ? updater(current) : updater;
          // Strip keys that belong to route params (they live in the path, not query)
          const withoutRouteKeys = Object.fromEntries(
            Object.entries(next).filter(([k]) => !routeParamKeys.includes(k))
          );
          // Strip undefined / null / empty-string to keep URL clean
          const clean = Object.fromEntries(
            Object.entries(withoutRouteKeys).filter(
              ([, v]) => v !== undefined && v !== null && v !== ""
            )
          );
          // Always reset pagination when any filter changes
          return { ...clean, page: "0" };
        },
        { replace: true }
      );
    },
    [setSearchParams, routeParamKeys]
  );

  // ─── 3. resetAllFilters — resets to defaults, not {} ────────────────────
  const resetAllFilters = useCallback(() => {
    // Cancel any pending debounce so stale values don't fire after reset
    if (debounceRef.current) {
      clearTimeout(debounceRef.current);
      debounceRef.current = null;
    }

    // Serialize defaults → URL (route param keys excluded)
    const cleanDefaults = Object.fromEntries(
      Object.entries(defaults).filter(
        ([k, v]) =>
          !routeParamKeys.includes(k) &&
          v !== undefined &&
          v !== null &&
          v !== ""
      )
    );

    // setSearchParams triggers useEffect([searchParams]) in use-page-data → auto refetch
    setSearchParams({ ...cleanDefaults, page: "0" }, { replace: true });
  }, [defaults, routeParamKeys, setSearchParams]);

  // ─── 4. Debounce helper for text inputs ──────────────────────────────────
  const setQueryFilterDebounced = useCallback(
    (updater: Record<string, any> | ((prev: Record<string, any>) => Record<string, any>), delay = 350) => {
      if (debounceRef.current) clearTimeout(debounceRef.current);
      debounceRef.current = setTimeout(() => {
        setQueryFilter(updater);
        debounceRef.current = null;
      }, delay);
    },
    [setQueryFilter]
  );

  return {
    queryFilter,
    setQueryFilter,
    setQueryFilterDebounced,
    resetAllFilters,
    /** Expose debounceRef so filter dialog can cancel on close */
    debounceRef,
  };
};
```

---

### 3.B — `use-page-data.tsx` (SSE hook — minimal correct wiring)

```typescript
// Key insight: the hook must depend on searchParams (via the memoized `query`),
// NOT on `queryFilter` passed as a prop. This avoids prop-drilling and ensures
// a single authoritative re-trigger point.

const searchParamsKey = searchParams.toString();

const query = useMemo(() => {
  const params = {
    ...Object.fromEntries(new URLSearchParams(searchParamsKey).entries()),
    workingMarket,  // injected from Redux global state, not from filter
  };
  return queryToFilter(params);
}, [searchParamsKey, workingMarket]);

// fetchPageData depends only on `query` — changing searchParams changes `query`,
// which changes `fetchPageData` reference, which triggers useEffect below.
const fetchPageData = useCallback(() => {
  // ... close existing SSE, open new one with `query` ...
}, [query, dispatch, currentParams, setSearchParams]);

useEffect(() => {
  startPolling();
  document.addEventListener("visibilitychange", handleVisibilityChange);
  return () => {
    stopPolling();
    document.removeEventListener("visibilitychange", handleVisibilityChange);
  };
}, [fetchPageData]); // ← fetchPageData changes only when query changes
```

**Why this is correct:**
- `resetAllFilters` → updates URL → `searchParams.toString()` changes → `query` memo re-runs → `fetchPageData` ref changes → `useEffect` re-fires → new SSE connection. Zero extra wiring needed.

---

### 3.C — Autocomplete persistence pattern

```typescript
// When user selects an autocomplete item:
const handleSellerSelect = (seller: { _id: string; username: string } | null) => {
  if (!seller) {
    setQueryFilter(prev => {
      const next = { ...prev };
      delete next.sellerId;
      delete next.sellerLabel; // clean up label too
      return next;
    });
    return;
  }
  // Store both ID and display label in the URL:
  setQueryFilter(prev => ({
    ...prev,
    sellerId: seller._id,
    sellerLabel: seller.username,
  }));
};

// On mount — restore display value from URL without an API call:
const sellerLabel = searchParams.get("sellerLabel");
const sellerId    = searchParams.get("sellerId");

const [inputValue, setInputValue] = useState(sellerLabel ?? "");

useEffect(() => {
  // If label is in URL, display it immediately
  if (sellerLabel) { setInputValue(sellerLabel); return; }

  // If only ID is present (e.g. direct URL share), fetch the label once
  if (sellerId) {
    fetchUsernameFromDatabase(sellerId, "seller").then(name => {
      if (name) {
        setQueryFilter(prev => ({ ...prev, sellerLabel: name }));
        setInputValue(name);
      }
    });
  }
}, []); // run once on mount only
```

---

### 3.D — Filter dialog "Clear" button wiring

```tsx
// statistics-filter.tsx (or equivalent dialog component)

const FilterDialog = ({ queryFilter, setQueryFilter, resetAllFilters, filterOpen, setFilterOpen }) => {
  
  const handleClear = () => {
    resetAllFilters();      // resets to defaults + triggers refetch via URL change
    setFilterOpen(false);   // close the dialog
  };

  const handleApply = () => {
    // No extra action needed — setQueryFilter already updated the URL in real time.
    // Just close the dialog.
    setFilterOpen(false);
  };

  return (
    <Dialog open={filterOpen} onClose={() => setFilterOpen(false)}>
      {/* ... filter inputs ... */}
      <DialogActions>
        <Button onClick={handleClear} variant="outlined">
          Clear Filters
        </Button>
        <Button onClick={handleApply} variant="contained">
          Apply
        </Button>
      </DialogActions>
    </Dialog>
  );
};
```

---

### 3.E — `useParams` + `useResolvedPath` integration guide

```typescript
import { useParams, useResolvedPath, useSearchParams } from "react-router-dom";

// useParams — read dynamic path segments
// Route definition example: <Route path="/overview/:market?" element={<OverviewPage />} />
const { market } = useParams<{ market?: string }>();

// useResolvedPath — resolve a relative path in the current route context
// Useful when building links or computing "where am I" for scoped API calls
const resolvedPath = useResolvedPath(".");
// resolvedPath.pathname → "/overview/algeria" (absolute, with route params resolved)
// resolvedPath.search   → "?order=seller&startDate=2025-01-01"

// Pattern: merge route params as non-clearable filter overrides
const routeOverrides = useMemo(() => ({
  ...(market ? { workingMarket: market } : {}),
}), [market]);

// In usePageFilters, routeOverrides are applied AFTER defaults and URL params:
const queryFilter = useMemo(() => ({
  ...defaults,
  ...Object.fromEntries(searchParams.entries()),
  ...routeOverrides,  // always wins, never cleared
}), [searchParams, routeOverrides]);
```

**When to use `useParams` vs `useSearchParams`:**

| Data type | Where it lives | Cleared by reset? | Example |
|-----------|---------------|-------------------|---------|
| Dynamic route segment | `useParams()` → path | ❌ Never | `/orders/:orderId` |
| Persistent filter | `useSearchParams()` → `?key=val` | ✅ Yes (back to default) | `?startDate=2025-01-01` |
| Ephemeral UI state | `useState` | N/A | Dialog open/closed |
| Shared derived data | Redux store | Depends | Status counts, balances |

---

## 🔬 PHASE 4 — IMPLEMENTATION GATES (expanded)

### GATE A — Reset works end-to-end
```
Steps:
  1. Open filter dialog
  2. Set: seller = "John Doe", date range = last 7 days, country = Algeria
  3. Click "Clear Filters"

Expected:
  ✅ Seller autocomplete shows default value (empty or default seller)
  ✅ Date range resets to default range (e.g. last 30 days)
  ✅ Country resets to default (empty or all)
  ✅ URL query string contains only default params (no sellerId, no country override)
  ✅ Network tab: exactly ONE new SSE connection to /statistic/general opens within 100ms
  ✅ Charts and widgets render data for the default filter, not the old filter
  ✅ No console errors about uncontrolled → controlled input transitions

Anti-patterns to watch for:
  ❌ Inputs go blank (means resetAllFilters reset to {} instead of defaults)
  ❌ No network call fires (means URL didn't change or SSE hook isn't watching searchParams)
  ❌ Two SSE calls fire (means double-trigger from both setSearchParams and a manual refetch)
```

### GATE B — Hard refresh persistence
```
Steps:
  1. Apply: seller = "John Doe" (?sellerId=abc&sellerLabel=John+Doe)
  2. Apply: date = 2025-01-01 to 2025-01-31
  3. Hard refresh (Ctrl+Shift+R)

Expected:
  ✅ URL still contains ?sellerId=abc&sellerLabel=John+Doe&startDate=2025-01-01&endDate=2025-01-31
  ✅ Seller autocomplete shows "John Doe" immediately (from sellerLabel in URL, no extra API call)
  ✅ Date picker shows 2025-01-01 → 2025-01-31
  ✅ Data loads with those exact filters applied
  ✅ Redux state.statistic.activeFilters matches the URL params after hydration
```

### GATE C — Browser back/forward
```
Steps:
  1. Load /overview with no filters (default state)
  2. Apply seller filter → URL changes to ?sellerId=abc&sellerLabel=John
  3. Navigate to /orders (different page)
  4. Press browser Back button

Expected:
  ✅ Return to /overview?sellerId=abc&sellerLabel=John
  ✅ queryFilter derived from URL immediately → seller filter active
  ✅ SSE hook reconnects with seller filter in query
  ✅ No flash of unfiltered data before filtered data loads
```

### GATE D — workingMarket switch
```
Steps:
  1. Active market = Algeria (isalgeria = true)
  2. Balance widget is visible and showing a value
  3. Switch market to Gulf

Expected:
  ✅ Balance widget hides (showBalance reset to false via useEffect in useBalanceHandeler)
  ✅ SSE hook restarts — query string includes new workingMarket value
  ✅ All four widgets (received, wills, balance, payment) reflect Gulf data
  ✅ Both pie charts reflect Gulf data
  ✅ getStatisticBalance called with isalgeria=false on next balance reveal

Anti-patterns:
  ❌ Old Algeria balance still shown after market switch
  ❌ SSE connection not restarted (data stays stale)
```

### GATE E — No double fetch
```
Steps:
  1. Open DevTools → Network → filter by "statistic"
  2. Navigate to the page fresh (no filters set)
  3. Wait 5 seconds

Expected:
  ✅ Exactly 1 SSE connection to /statistic/general opened
  ✅ Exactly 1 request to /statistic/count-by-status (from useRates)
  ✅ After STATISTIC_POLL_INTERVAL_MS (15s), exactly 1 new SSE connection
  ✅ No burst of requests in first 2 seconds

Anti-patterns:
  ❌ 2 simultaneous SSE connections (useEffect fired twice due to unstable fetchPageData ref)
  ❌ Requests every second (STATISTIC_POLL_INTERVAL_MS not being applied)
  ❌ Request on every render (queryFilter object recreated inline causing memo invalidation)
```

### GATE F — Stale debounce safety
```
Steps:
  1. Focus a text search input
  2. Type "abc" rapidly (triggers 350ms debounce timer)
  3. Immediately click "Clear Filters" before debounce fires

Expected:
  ✅ The "abc" search never fires — debounceRef.current cleared in resetAllFilters
  ✅ Only the reset API call fires (with default params)
  ✅ Input shows default/empty value

Anti-patterns:
  ❌ "abc" request fires 350ms after clear (stale debounce not cancelled)
  ❌ Two requests fire within 350ms of each other (clear + debounced search)
```

---

## 📝 PHASE 5 — DELIVERABLES TEMPLATE

Fill each section completely before considering the task done.

---

### 5.1 — Audit Report

> Copy the Gate tables from Phase 1 and fill every Status + Evidence cell.

| Gate | Check | Status | File | Evidence |
|------|-------|--------|------|----------|
| GATE 1 | All filter state flows through `usePageFilters` only | | | |
| GATE 1 | No duplicate `useState` shadows Redux filter state | | | |
| GATE 1 | `queryFilter` is the only filter prop drilled to children | | | |
| GATE 2 | URL params hydrated into `queryFilter` on load | | | |
| GATE 2 | Every `setQueryFilter` updates `useSearchParams` | | | |
| GATE 2 | `useParams()` segments merged into filter | | | |
| GATE 2 | Browser back/forward updates filter state | | | |
| GATE 3 | `resetAllFilters` resets to `defaults` not `{}` | | | |
| GATE 3 | All controlled inputs show defaults after reset | | | |
| GATE 3 | `useSearchParams` updated after reset | | | |
| GATE 3 | Refetch triggered after reset | | | |
| GATE 3 | Pending debounces cancelled before reset | | | |
| GATE 4 | SSE hook re-runs when `searchParams` changes | | | |
| GATE 4 | No double-fetch on initial load | | | |
| GATE 4 | `workingMarket` change triggers refetch | | | |
| GATE 5 | Autocomplete stores `{id, label}` pairs | | | |
| GATE 5 | Labels restored on refresh | | | |
| GATE 6 | API param names match backend | | | |
| GATE 6 | Array params serialized correctly | | | |
| GATE 7 | Filter change resets `page` to 0 | | | |
| GATE 8 | Text inputs debounced ≥300ms | | | |
| GATE 8 | No infinite render loops | | | |

---

### 5.2 — Bug List

```
### BUG-1: [title]
- Severity:
- Gate:
- File(s):
- Root Cause:
- Symptom:
- Fix Strategy:

### BUG-2: ...
```

---

### 5.3 — Changed Files List

| File | Change Type | Rationale |
|------|-------------|-----------|
| `features/filters/hooks/usePageFilters.ts` | Modify | Fix resetAllFilters, add URL hydration |
| `features/{{PAGE_NAME}}/{{PAGE_NAME}}-page.tsx` | Modify | Remove local state, wire useParams |
| `features/{{PAGE_NAME}}/api/statistics-redux-.tsx` | Modify (if needed) | Add activeFilters action |
| `features/filters/statistics-filter.tsx` | Modify | Wire handleClear correctly |
| ... | | |

---

### 5.4 — Code Changes

> One file at a time. For files under 200 lines, provide the **complete file**.
> For files over 200 lines, provide a **precise diff** with ±10 lines of context.

```
--- a/src/features/filters/hooks/usePageFilters.ts
+++ b/src/features/filters/hooks/usePageFilters.ts
@@ ... @@
```

---

### 5.5 — Test Checklist

| Gate | Test | Result | Notes |
|------|------|--------|-------|
| A | Reset → inputs show defaults | PASS / FAIL | |
| A | Reset → URL shows defaults only | PASS / FAIL | |
| A | Reset → one API call fires | PASS / FAIL | |
| B | Refresh → URL restored | PASS / FAIL | |
| B | Refresh → autocomplete labels shown | PASS / FAIL | |
| C | Back button → filters restored | PASS / FAIL | |
| D | Market switch → SSE restarts | PASS / FAIL | |
| D | Market switch → balance hidden | PASS / FAIL | |
| E | Fresh load → exactly 1 SSE | PASS / FAIL | |
| F | Rapid type then clear → no stale request | PASS / FAIL | |

---

## 🚫 CONSTRAINTS (non-negotiable)

| Constraint | Reason |
|-----------|--------|
| Do NOT remove the SSE polling architecture from `use-page-data.tsx` | Real-time data requirement |
| Do NOT migrate to RTK Query | Out of scope; existing SSE pattern is intentional |
| Do NOT add new npm packages without explicit callout + justification | Bundle size discipline |
| Do NOT change Redux slice action names or state shape | Backward compatibility |
| Do NOT touch chart components unless a bug is directly traced there | Scope control |
| Preserve `isalgeria` flag in `getStatisticBalance` | Algeria-specific business logic |
| Preserve `STATISTIC_POLL_INTERVAL_MS = 15_000` | Backend rate-limit agreement |
| Preserve `STATISTIC_ERROR_RETRY_MS = 30_000` | Backend rate-limit agreement |
| `workingMarket` must be injected from Redux global state, not from filter URL | It's a global app setting, not a per-page filter |

---

## 🔁 ITERATION PROTOCOL

```
For every bug discovered:
  1. STOP writing code
  2. Add bug to Phase 5.2 bug list with severity
  3. State: "I found BUG-N: [title]. Severity: [X]. Proceeding to fix? Y/N"
  4. Wait for confirmation if severity is Critical or High
  5. Fix only after confirmation (or immediately if Low/Medium and obviously scoped)

For every file changed:
  1. State which Phase 4 gate is affected
  2. Re-run that gate mentally
  3. Report: "Gate [X] after this change: PASS / FAIL / PARTIAL — reason"
  4. Do not move to the next file until the gate is PASS
```

---

## 🗂️ KNOWN FILE QUIRKS (observed in the provided source)

These are pre-observed issues from code review — verify each still applies before fixing:

| File | Quirk | Impact |
|------|-------|--------|
| `statistics-redux-.tsx` | Filename ends with a dash (`-`); ensure all imports use the exact filename | Import errors in strict bundlers |
| `chart-global-orders.tsx` (`globalConfirmedValue`) | Operator precedence bug: `a \|\| 0 + b \|\| 0` evaluates as `a \|\| (0 + b \|\| 0)` not `(a \|\| 0) + (b \|\| 0)` | Wrong confirmed total in global chart |
| `use-page-data.tsx` | `fetchPageData` is defined with `useCallback` but `useEffect` deps include it — ensure `useCallback` deps are truly stable or the SSE will re-open on every render | SSE connection storm |
| `payment-widget-balance.tsx` | `useEffect` calls `setShowBalance(false)` on `workingMarket` change — correct, keep it | Market switch safety |
| `use-page-data copy.tsx` / `copy3.tsx` | Legacy files still present in tree — ensure they are not accidentally imported anywhere | Silent stale behavior |
| `exel-button.tsx` (atoms) vs `exel-button.tsx` (molecules) | Two files with the same name in different folders with different implementations | Wrong export used in `filter-bar.tsx` |
| `use-statistics-query.tsx` | Resets `startDate`/`endDate` to last-30-days inside a `useEffect` watching `queryFilter.role` — this may fight against URL persistence | Infinite update loop risk |

---

## 📐 ARCHITECTURE DIAGRAM (target state)

```
Browser URL
?order=seller&startDate=2025-01-01&endDate=2025-02-01&sellerId=abc&sellerLabel=John
          │
          │  read on mount + every navigation
          ▼
┌─────────────────────────────┐
│     usePageFilters()        │  ← single hook, single source of truth
│                             │
│  queryFilter = {            │  ← derived via useMemo from searchParams + useParams
│    order: "seller",         │
│    startDate: "2025-01-01", │
│    sellerId: "abc",         │
│    sellerLabel: "John",     │
│    workingMarket: "gulf",   │  ← injected from Redux global (not URL)
│  }                          │
│                             │
│  setQueryFilter(next)       │  → setSearchParams(serialize(next))
│  resetAllFilters()          │  → setSearchParams(serialize(defaults))
│                             │     + cancelDebounce()
└─────────────────────────────┘
          │ queryFilter (prop)
          ▼
┌─────────────────────────────┐
│   [PAGE_NAME]-page.tsx      │
│   ├── FilterBar             │  reads queryFilter, calls setQueryFilter
│   ├── StatisticsFilter      │  reads queryFilter, calls resetAllFilters on Clear
│   ├── StatisticsWidgets     │  reads from Redux (populated by SSE hook)
│   └── ChartsSection         │  reads from Redux (populated by SSE hook)
└─────────────────────────────┘
          │
          │  useSearchParams change
          ▼
┌─────────────────────────────┐
│   use-page-data.tsx         │  ← SSE hook, depends on searchParams.toString()
│                             │
│   query = queryToFilter({   │
│     ...searchParams,        │
│     workingMarket,          │
│   })                        │
│                             │
│   SSE → /statistic/general  │  → dispatches to Redux slice
└─────────────────────────────┘
          │ dispatch(updateStatistic*)
          ▼
┌─────────────────────────────┐
│   statistics-redux-.tsx     │  ← Redux slice (read by widgets + charts)
│   state.statistic.statistics│
│     .statusCount            │
│     .ratesCount             │
│     .received / wills /     │
│      balance / payment      │
└─────────────────────────────┘
```

---

*End of master prompt. Fill the HEADER block, paste into your AI session, and begin with Phase 0.*
