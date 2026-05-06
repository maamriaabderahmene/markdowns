Let me read all the uploaded files to find the requests in each one.
Here's a comprehensive list of all API requests found across the 6 files:

---

## 1. `use-employee-resource.ts` — Core Employee Requests

This is the foundational hook that makes the actual HTTP calls. All role-based hooks delegate to it.

| # | Method | Endpoint | Context | Line |
|---|--------|----------|---------|------|
| 1 | `GET` | `/employee/name-pagination?role={role}&search={searchQuery}` | Search/prefetch employees by role. The `search` param is omitted when empty (prefetch). | ~135-137 |
| 2 | `GET` | `/employee/{queryId}` | Hydrate a single employee record when `query[filterId]` is set (e.g. from URL paste or dialog re-open). | ~201-202 |

---

## 2. `use-role-filters.ts` — Role-Specific Wrappers

No direct HTTP calls, but each wrapper configures `useEmployeeResource` with a specific `role` parameter, producing these effective requests:

| # | Hook | Effective `role` param | Effective `filterId` | Resulting Endpoints |
|---|------|----------------------|---------------------|---------------------|
| 1 | `useConfirmerFilter` | `EnumEmployeeRole.confirmer` | `confirmerId` | `GET /employee/name-pagination?role={confirmer}&search=...` + `GET /employee/{id}` |
| 2 | `useFollowerFilter` | `EnumEmployeeRole.follower` | `followerId` | `GET /employee/name-pagination?role={follower}&search=...` + `GET /employee/{id}` |
| 3 | `useAccountManagerFilter` | `{am},{keyAm}` (comma-joined) | `accountManagerId` | `GET /employee/name-pagination?role={am},{keyAm}&search=...` + `GET /employee/{id}` |
| 4 | `useStatusCreatorFilter` | `{admin},{am},{confirmer},{follower},{deliveryMan}` (comma-joined) | `statusCreatorId` | `GET /employee/name-pagination?role={admin},{am},...&search=...` + `GET /employee/{id}` |

---

## 3. `statistics-filter.tsx` — Product Search Requests

| # | Method | Endpoint | Condition | Line |
|---|--------|----------|-----------|------|
| 1 | `GET` | `/product-seller/name-pagination?search={search}` | Confirmer role searching seller products **without** `sellerId` | ~359 |
| 2 | `GET` | `/product-seller/name-pagination?search={search}&sellerId={sellerId}` | Seller order with a selected `sellerId` | ~361 |
| 3 | `GET` | `/product-affiliate/name-pagination?search={search}` | Affiliate or toopDrop order | ~366 |

---

## 4. `account-manager-handler.tsx`, `confirmer-handler.tsx`, `follower-handler.tsx`

These three handler components make **no direct API requests**. They each consume their respective hook from `use-role-filters.ts`:

| Component | Hook Used | Indirect Requests |
|-----------|-----------|-------------------|
| `AccountManagerHandler` | `useAccountManagerFilter` | `GET /employee/name-pagination?role={am},{keyAm}&search=...` + `GET /employee/{id}` |
| `ConfirmerHandler` | `useConfirmerFilter` | `GET /employee/name-pagination?role={confirmer}&search=...` + `GET /employee/{id}` |
| `FollowerHandler` | `useFollowerFilter` | `GET /employee/name-pagination?role={follower}&search=...` + `GET /employee/{id}` |

---

## Summary — All Unique Endpoints

| # | Method | Endpoint | Used By |
|---|--------|----------|---------|
| 1 | `GET` | `/employee/name-pagination?role=...&search=...` | `use-employee-resource.ts` (all 4 role hooks) |
| 2 | `GET` | `/employee/{id}` | `use-employee-resource.ts` (hydration) |
| 3 | `GET` | `/product-seller/name-pagination?search=...` | `statistics-filter.tsx` (confirmer, no sellerId) |
| 4 | `GET` | `/product-seller/name-pagination?search=...&sellerId=...` | `statistics-filter.tsx` (with sellerId) |
| 5 | `GET` | `/product-affiliate/name-pagination?search=...` | `statistics-filter.tsx` (affiliate/toopDrop) |

All requests use `baseRequest.get()` from `utils/request-methods`. The employee endpoints also support `AbortController` for request cancellation on re-search, and a 30-second module-level cache to deduplicate concurrent calls.
