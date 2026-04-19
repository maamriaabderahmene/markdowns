# Filter System — Behaviour Specification & Implementation Techniques

> **Stack:** React 18 · Redux Toolkit · React Router v7 · Axios · i18next · MUI v5 · Tailwind · SSE (EventSource)
> This document describes **what the filter system must do** (behaviour) and **exactly how to implement it** (techniques) using the project's existing stack. No new libraries are introduced.

---

## 1. The Mental Model — One Flow, One Direction

```
Browser URL  ──────────────────────────────────────────────────────────►  single source of truth
     │
     │  useSearchParams() + useParams()
     ▼
usePageFilters()  ──►  queryFilter object  ──►  UI components (read-only props)
     │
     │  setQueryFilter() / resetAllFilters()
     ▼
setSearchParams()  ──►  URL changes  ──►  SSE hook re-fires  ──►  Redux updated  ──►  UI re-renders
```

**The single rule:** filter state lives in the URL. Everything else is a derived view of that state.
- UI components **read** `queryFilter` (derived from URL).
- UI components **write** by calling `setQueryFilter` (which writes to URL).
- The SSE/polling hook **reads** `searchParams` directly — it never receives `queryFilter` as a prop.
- Redux holds **server data** (counts, amounts, rates) — not filter state.

---

## 2. URL as Source of Truth

### Why URL, not useState or Redux?

| Concern | useState | Redux | URL (searchParams) |
|---------|----------|-------|-------------------|
| Survives hard refresh | ❌ | ❌ (unless persisted) | ✅ |
| Survives navigation back | ❌ | ⚠️ partial | ✅ |
| Shareable link | ❌ | ❌ | ✅ |
| SSE hook can read without prop-drilling | ❌ | ⚠️ extra wiring | ✅ |
| Single source of truth | ❌ duplicates | ❌ duplicates | ✅ |
| Controlled reset to defaults | ❌ manual | ❌ manual | ✅ replace URL |

### What goes in the URL vs elsewhere

| Data | Location | Reason |
|------|----------|--------|
| `order`, `type`, `startDate`, `endDate` | `?key=value` query string | User-set, clearable |
| `sellerId`, `sellerLabel` | `?key=value` query string | User-set, clearable, label needed for display |
| `page`, `pageSize` | `?key=value` query string | Pagination is a filter dimension |
| `workingMarket` | Redux `state.global.workingMarket` | App-global setting, not per-page |
| `:marketId`, `:role` (route segments) | `useParams()` | Structural, not clearable |
| Dialog open/closed | `useState` | Ephemeral UI state, not shareable |
| Autocomplete option lists | `useState` or component-local | Server data for UI dropdown, not a filter value |
| Order counts, balances, rates | Redux `state.statistic` | Server response data |

---

## 3. Behaviour Catalogue

### 3.1 — On Page Load / Hard Refresh

**Behaviour:** All filter inputs must reflect the current URL immediately, before any API call completes.

**Technique:**
```typescript
// usePageFilters.ts
const [searchParams] = useSearchParams();
const routeParams = useParams();

const queryFilter = useMemo(() => ({
  ...defaults,                                    // baseline
  ...Object.fromEntries(searchParams.entries()),  // URL wins over defaults
  ...routeOverrides,                              // route segments win over URL
  workingMarket,                                  // Redux global wins over everything
}), [searchParams, routeParams, workingMarket]);
```

**For autocomplete labels:** If `sellerLabel` is in the URL, initialize the MUI `Autocomplete` `inputValue` prop to that string synchronously. No loading state, no spinner, no API call.

```typescript
// Initial state derived from URL synchronously:
const [inputValue, setInputValue] = useState(
  searchParams.get("sellerLabel") ?? ""
);
```

If only `sellerId` is present (shared URL without label), fetch the label once on mount and write it back to the URL with `{ replace: true }` so it doesn't add a history entry.

---

### 3.2 — Applying a Filter

**Behaviour:** Every filter change must update the URL immediately and trigger exactly one API refetch.

**Technique — dropdown / select / date picker (instant):**
```typescript
const handleOrderChange = (value: string) => {
  setQueryFilter(prev => ({ ...prev, order: value, page: "0" }));
  // setQueryFilter internally calls setSearchParams → URL changes → SSE hook re-fires
};
```

**Technique — text input (debounced 350ms):**
```typescript
const debounceRef = useRef<ReturnType<typeof setTimeout> | null>(null);

const handleSearchChange = (value: string) => {
  setRawInput(value); // update display immediately (uncontrolled feel)
  if (debounceRef.current) clearTimeout(debounceRef.current);
  debounceRef.current = setTimeout(() => {
    setQueryFilter(prev => ({ ...prev, search: value, page: "0" }));
  }, 350);
};
```

**Technique — autocomplete (MUI Autocomplete):**
```typescript
<Autocomplete
  inputValue={inputValue}
  onInputChange={(_, newInputValue) => setInputValue(newInputValue)}
  onChange={(_, newValue) => {
    if (!newValue) {
      setQueryFilter(prev => {
        const next = { ...prev };
        delete next.sellerId;
        delete next.sellerLabel;
        return next;
      });
    } else {
      setQueryFilter(prev => ({
        ...prev,
        sellerId: newValue._id,
        sellerLabel: newValue.username,
        page: "0",
      }));
    }
  }}
  options={sellers}
  getOptionLabel={(o) => o.username}
/>
```

**Pagination reset rule:** Every call to `setQueryFilter` that changes a filter key (not `page` itself) must set `page: "0"`. Do this inside `setQueryFilter` itself so no call site can forget:

```typescript
const setQueryFilter = useCallback((updater) => {
  setSearchParams(prev => {
    const current = Object.fromEntries(prev.entries());
    const next = typeof updater === "function" ? updater(current) : updater;
    const clean = stripEmpty(next);
    // Auto-reset page unless the change IS the page change
    if (!("page" in (typeof updater === "function" ? {} : updater))) {
      clean.page = "0";
    }
    return clean;
  }, { replace: true });
}, [setSearchParams]);
```

---

### 3.3 — Clearing Filters

**Behaviour:** The "Clear Filters" button in the filter dialog must:
1. Cancel any pending debounce timer
2. Reset all URL params back to `defaults` (not `{}`)
3. Close the dialog
4. Trigger exactly one API refetch with the default params
5. Reset all controlled inputs to their default display values

**Technique:**
```typescript
// Inside usePageFilters:
const resetAllFilters = useCallback(() => {
  // 1. Cancel stale debounce
  if (debounceRef.current) {
    clearTimeout(debounceRef.current);
    debounceRef.current = null;
  }

  // 2. Serialize defaults to URL (strip route param keys, strip empties)
  const cleanDefaults = Object.fromEntries(
    Object.entries(defaults).filter(
      ([k, v]) =>
        !routeParamKeys.includes(k) &&
        v !== undefined && v !== null && v !== ""
    )
  );
  // 3. Replace URL — this triggers useEffect([searchParams]) in SSE hook automatically
  setSearchParams({ ...cleanDefaults, page: "0" }, { replace: true });
  // 4. No manual refetch call needed — URL change handles it
}, [defaults, routeParamKeys, setSearchParams]);
```

**Why no manual refetch call?** Because `use-page-data.tsx`'s `useEffect` depends on `fetchPageData`, which depends on `query`, which is a `useMemo` of `searchParams.toString()`. When `setSearchParams` fires, React re-renders synchronously, `searchParams.toString()` changes, `query` memo re-computes, `fetchPageData` gets a new reference, and `useEffect` re-fires. Zero extra wiring.

**In the filter dialog component:**
```typescript
const handleClear = () => {
  resetAllFilters();   // resets URL + auto-refetches
  setFilterOpen(false); // close dialog
};
```

**Controlled input reset pattern (MUI Autocomplete):** When `queryFilter.sellerId` becomes `undefined` after reset, the autocomplete must clear. Use a `useEffect` that watches the filter value:

```typescript
// In the autocomplete hook or component:
useEffect(() => {
  if (!queryFilter.sellerId) {
    setInputValue("");
    setChoosenSeller({ _id: "", username: "" });
  }
}, [queryFilter.sellerId]);
```

---

### 3.4 — SSE / Polling Refetch Trigger

**Behaviour:** A new SSE connection must open whenever `searchParams` changes. The hook must not re-open on unrelated renders.

**Technique — stable dependency chain:**
```typescript
// use-page-data.tsx

// Step 1: stringify searchParams for stable comparison
const searchParamsKey = searchParams.toString();

// Step 2: memoize the query string — changes only when URL actually changes
const query = useMemo(() => {
  const params = {
    ...Object.fromEntries(new URLSearchParams(searchParamsKey).entries()),
    workingMarket,
  };
  return queryToFilter(params);   // your existing util
}, [searchParamsKey, workingMarket]);

// Step 3: fetchPageData depends only on stable values
const fetchPageData = useCallback(() => {
  // close old SSE, open new one using `query`
}, [query, dispatch, setSearchParams]);
// ↑ fetchPageData only gets a new reference when `query` actually changed

// Step 4: useEffect watches fetchPageData — fires only when query changed
useEffect(() => {
  startPolling();
  document.addEventListener("visibilitychange", handleVisibilityChange);
  return () => { stopPolling(); document.removeEventListener(...); };
}, [fetchPageData]);
```

**Why `searchParams.toString()` and not `searchParams` directly?**
`useSearchParams` returns a new `URLSearchParams` object on every render even if the string is identical. Using `.toString()` as the memo key compares by value, not by reference, preventing false re-fires.

---

### 3.5 — Autocomplete Persistence Across Refresh

**Behaviour:** After a hard refresh, every autocomplete that was set must show its label, not be blank.

**Technique — dual storage (ID + Label in URL):**
```
URL: ?sellerId=abc123&sellerLabel=John+Doe
```

On mount, initialize `inputValue` from `sellerLabel` before any async fetch:
```typescript
const [inputValue, setInputValue] = useState(
  searchParams.get("sellerLabel") ?? ""   // synchronous, no loading needed
);
```

Fallback for shared URLs that only have the ID (no label):
```typescript
useEffect(() => {
  const id = searchParams.get("sellerId");
  const label = searchParams.get("sellerLabel");
  if (id && !label) {
    // Fetch label once, write it back to URL silently
    baseRequest.get(`/seller/single/${id}`).then(res => {
      const name = res.data?._doc?.name || res.data?._doc?.username;
      if (name) {
        setSearchParams(prev => ({
          ...Object.fromEntries(prev.entries()),
          sellerLabel: name,
        }), { replace: true });
        setInputValue(name);
      }
    });
  }
}, []); // empty deps — runs once on mount
```

**Same pattern applies to:** `confirmerLabel`, `followerLabel`, `warehouseLabel`.

---

### 3.6 — Browser Back / Forward Navigation

**Behaviour:** Pressing Back must restore the previous filter state and trigger a refetch.

**Why this works automatically:** React Router's `useSearchParams` is connected to the browser history. When the user presses Back, `searchParams` changes → `query` memo re-runs → `fetchPageData` ref changes → `useEffect` fires → SSE reconnects with old params. No extra code needed.

**What can break it:**
- Using `{ replace: true }` on every navigation — this collapses history, so Back doesn't restore intermediate filter states. Use `replace: true` only for the initial load hydration and the reset. Use the default (`push`) for user-initiated filter changes if you want Back to restore them.
- Storing filter state in `useState` — React does not restore `useState` on navigation.

**Recommendation for this codebase:** Use `replace: true` everywhere (current behaviour) to avoid polluting history with every filter keystroke, but document that Back will take the user to the previous *page* not the previous filter state. If per-filter history is required, switch dropdowns and date pickers to `push` and keep text inputs on `replace`.

---

### 3.7 — workingMarket Switch

**Behaviour:** Switching the global market must restart the SSE connection and hide the balance widget.

**Technique — market in the query, not in the URL:**
`workingMarket` lives in `Redux state.global.workingMarket`. The SSE hook reads it from Redux via `useSelector`, merges it into the `query` object, and because `workingMarket` is a dependency of the `query` memo, a market switch triggers a new `fetchPageData` → new SSE connection automatically.

```typescript
// use-page-data.tsx
const workingMarket = useSelector((state: any) => state.global.workingMarket);

const query = useMemo(() => ({
  ...Object.fromEntries(searchParams.entries()),
  workingMarket,          // ← market change invalidates this memo
}), [searchParamsKey, workingMarket]);
```

**Balance widget reset on market switch:**
```typescript
// payment-widget-balance.tsx — already implemented correctly, keep it:
useEffect(() => {
  setShowBalance(false);
}, [workingMarket]);
```

**Algeria flag logic — keep exactly as-is:**
```typescript
// statistic-calls.tsx
const res = await baseRequest.get(
  `/statistic/balance${isalgeria ? "-algeria" : ""}?${query}`
);
```

---

### 3.8 — Pagination

**Behaviour:** Any filter change resets the user to page 0. The page number is stored in the URL as `?page=0`.

**Technique:** Handled inside `setQueryFilter` automatically (see Section 3.2). No call site needs to manually add `page: "0"`.

**Reading page in the data hook:**
```typescript
const page = searchParams.get("page") ?? "0";
const pageSize = searchParams.get("pageSize") ?? "10";
```

These are passed to the API as part of `queryToFilter()` output.

---

### 3.9 — Auth Token on Every Request

**Behaviour:** Every API call made by filter-related hooks must go through `baseRequest`, never through raw `axios`.

**Technique:** `baseRequest` (from `utils/request-methods`) is an Axios instance with an interceptor that attaches the auth token from Redux or localStorage. Never call `axios.get()` directly in filter hooks. If a new endpoint is needed inside a filter hook, import and use `baseRequest`.

```typescript
// ✅ Correct:
import { baseRequest } from "utils/request-methods";
const res = await baseRequest.get(`/seller/single/${id}`);

// ❌ Wrong:
import axios from "axios";
const res = await axios.get(`${apiBaseUrl}/seller/single/${id}`);
```

---

## 4. What NOT to Do

| Anti-pattern | Why it's wrong | Correct alternative |
|---|---|---|
| `const [queryFilter, setQueryFilter] = useState({})` for filters | Lost on refresh, not shareable, duplicates URL | Read from `useSearchParams` |
| `dispatch(setFilters(queryFilter))` to store filters in Redux | Redux is for server data, not UI state; hard to reset | URL is the store |
| `resetAllFilters: () => setQueryFilter({})` | Blanks all inputs instead of restoring defaults | Reset to `defaults` object |
| Calling `fetchPageData()` manually after reset | Creates double-fetch; URL change already triggers it | Let `useEffect([fetchPageData])` handle it |
| `useGetDataQuery({ ...queryFilter })` inline object | New object reference every render breaks cache | `useMemo` the arg |
| Storing only `sellerId` in URL without `sellerLabel` | Autocomplete blank after refresh | Store both `sellerId` and `sellerLabel` |
| Text input onChange directly calls `setQueryFilter` | API call on every keystroke | Debounce 350ms |
| Multiple `useState` for same filter in parent + child | Two sources of truth, inconsistent state | Single `queryFilter` prop drilled down |
| `useEffect` with `queryFilter` as dep inside data hook | Prop-drilling creates extra dependency chain | Data hook reads `searchParams` directly |

---

## 5. Technique Reference Table

| Need | React Router v7 tool | Usage |
|------|---------------------|-------|
| Read query params | `useSearchParams` | `const [searchParams] = useSearchParams()` |
| Write query params | `useSearchParams` | `const [, setSearchParams] = useSearchParams()` |
| Read dynamic route segments | `useParams` | `const { marketId } = useParams()` |
| Compute current absolute path | `useResolvedPath(".")` | For scoped API base paths |
| Stable string key for memos | `searchParams.toString()` | Avoids reference inequality |
| Navigate without history entry | `setSearchParams(next, { replace: true })` | Reset, hydration |
| Navigate with history entry | `setSearchParams(next)` | User-initiated filter changes |

| Need | Redux Toolkit tool | Usage |
|------|-------------------|-------|
| Read global market | `useSelector(s => s.global.workingMarket)` | Injected into SSE query |
| Read server data | `useSelector(s => s.statistic.statistics)` | Widgets, charts |
| Write server data | `dispatch(updateStatistic*(data))` | Inside SSE `onmessage` |
| DO NOT store filters here | — | Filters live in URL |

| Need | React tool | Usage |
|------|-----------|-------|
| Derive filter object | `useMemo([searchParams.toString()])` | `queryFilter` |
| Stable callbacks | `useCallback([stable deps])` | `setQueryFilter`, `resetAllFilters`, `fetchPageData` |
| Debounce timer | `useRef<ReturnType<typeof setTimeout>>` | Text input debounce |
| SSE / EventSource ref | `useRef<EventSource>` | `eventSourceRef` in use-page-data |
| Poll timer ref | `useRef<ReturnType<typeof setTimeout>>` | `timerRef` in use-page-data |
| Autocomplete display value | `useState(searchParams.get("label") ?? "")` | Init from URL synchronously |

---

## 6. File Responsibility Map (target state)

```
usePageFilters.ts
  └── OWNS: queryFilter derivation, setQueryFilter, resetAllFilters, debounceRef
  └── READS: useSearchParams, useParams, Redux global.workingMarket
  └── WRITES: setSearchParams

[page]-page.tsx
  └── OWNS: dialog open/close state
  └── RECEIVES: queryFilter, setQueryFilter, resetAllFilters from usePageFilters
  └── PASSES DOWN: queryFilter as prop to FilterBar, StatisticsFilter

FilterBar / StatisticsFilter
  └── READS: queryFilter (prop)
  └── CALLS: setQueryFilter, resetAllFilters (prop callbacks)
  └── NEVER: holds its own filter useState

use-page-data.tsx
  └── READS: useSearchParams (directly, not via prop)
  └── READS: useSelector(global.workingMarket)
  └── OWNS: EventSource lifecycle, poll timer, SSE message dispatch
  └── WRITES: dispatch(updateStatistic*(...))
  └── NEVER: receives queryFilter as a prop

statistics-redux-.tsx (slice)
  └── OWNS: statusCount, ratesCount, received, wills, balance, payment
  └── NEVER: stores filter state
```
