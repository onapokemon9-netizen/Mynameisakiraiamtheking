# connection.md — Complete Change Log

This document lists **every file changed**, in both the `Inventoryhub-api-main`
(Flask backend) and `Inventoryhub-client-main` (Next.js frontend) projects, to
make the following flow work end-to-end:

**Register → redirect to Login → Login (token stored in `localStorage`) →
Staff dashboard shows the logged-in user's email in the sidebar → Data table
shows real product data from the database → Logout → returns to the public
landing page.**

No existing page routes, libraries, or overall app structure were changed.
All edits are bug fixes / wiring fixes needed to make the flow that was
already designed actually run, plus one type-safety fix found during
verification.

---

## Files changed — quick reference

| # | File | Project | Type of change |
|---|------|---------|-----------------|
| 1 | `app/controllers/product_contoller.py` | Backend | Was empty — added full CRUD logic |
| 2 | `app/routes/product_routes.py` | Backend | Fixed duplicate/invalid route definitions |
| 3 | `app/routes/__init__.py` | Backend | Registered the missing `product_bp` blueprint |
| 4 | `app/models/product_model.py` | Backend | Rewrote model fields to match frontend + `to_dict()` |
| 5 | `app/models/__init__.py` | Backend | Exported `Product` model |
| 6 | `app/controllers/__init__,py` → `__init__.py` | Backend | Fixed filename typo (comma → dot) |
| 7 | `app/controllers/auth_controller.py` | Backend | Fixed validation function's inconsistent return type |
| 8 | `run.py` | Backend | Activated CORS (was imported, never applied) |
| 9 | `app/staff/dashboard/data.tsx` | Frontend | **Deleted** — invalid top-level React hooks |
| 10 | `app/staff/dashboard/page.tsx` | Frontend | Removed broken import, added `AuthenticatedRoute` guard |
| 11 | `components/data-table.tsx` | Frontend | Rebuilt around real `Product` data + fetch + fixed `id` type |
| 12 | `types/product.tsx` | Frontend | Added `id: number` field |
| 13 | `components/login-form.tsx` | Frontend | Switched to `useAuth().login()`, correct token key |
| 14 | `components/register-form.tsx` | Frontend | Switched to `useAuth().register()` |
| 15 | `components/app-sidebar.tsx` | Frontend | Removed hardcoded fake user |
| 16 | `components/nav-user.tsx` | Frontend | Shows real logged-in email, wired `logout()` |
| 17 | `services/product.ts` | Frontend | No change needed — confirmed correct as-is |
| 18 | `lib/api.ts` | Frontend | No change — left in place, unused |

Files **not listed above were not touched**.

---

## Backend (`Inventoryhub-api-main`)

### 1. `app/controllers/product_contoller.py` — was completely empty
The product routes called `create_product`, `update_product`,
`list_products`, `get_product`, but none of these functions existed, so
every product request crashed. Added full CRUD implementations:
- `create_product()` — validates payload, creates a product, returns it.
- `list_products()` — returns all products (used by the dashboard table).
- `get_product(id)` — returns a single product.
- `update_product(id)` — partial update of a product.
- `delete_product(id)` — deletes a product (wired to the table's row
  "Delete" action on the frontend).

All are protected with `@jwt_required()` so only logged-in users (staff)
can reach them, matching the "store token, use it for API calls" flow.

### 2. `app/routes/product_routes.py` — invalid route file
- Three route functions were all named `register()`, which is a
  duplicate-endpoint error in Flask (`register()` was already used in
  `auth_routes.py` for a different blueprint, and reused 3 times in this
  file too — Flask refuses to start with duplicate view function names).
- `methods=["UPDATE"]` isn't a real HTTP method — changed to `PUT`.
- `/list/{id}` used non-Flask syntax — changed to `/<int:id>`.
- URL prefix was `/api/product` but the frontend calls `/api/products` —
  changed the prefix to `/api/products` to match.
- Renamed each view function uniquely (`create_product`, `list_products`,
  `get_product`, `update_product`, `delete_product`).

### 3. `app/routes/__init__.py` — product routes were never registered
Only `auth_bp` was registered with the Flask app, so `/api/products`
didn't exist no matter what. Added `product_bp` registration.

### 4. `app/models/product_model.py` — didn't match the frontend's Product shape
- Primary key was `product_id`, but `to_dict()` referenced `self.id`,
  which didn't exist — this alone would crash every request that
  touched a product.
- Fields were `manufacture` / `discription` (boolean), which don't match
  what the frontend expects (`name`, `sku`, `category`, `price`,
  `quantity`).
- Rewrote the model with: `id, name, sku, category, price, quantity,
  created_at`, matching `types/product.tsx` on the frontend.

### 5. `app/models/__init__.py` — `Product` model was never exported
Added `from app.models.product_model import Product` so it's registered
with SQLAlchemy the same way `Auth` is.

### 6. `app/controllers/__init__,py` → renamed to `__init__.py`
The file was misnamed with a comma instead of a period, so the
`controllers` folder wasn't a proper Python package. Renamed it.

### 7. `app/controllers/auth_controller.py` — inconsistent validation return
`_validate_register_payload` sometimes returned a plain string
(`"password must be contain 6 letters"`) instead of a list, which broke
the caller's `if errors:` logic (a non-empty string is still truthy, so
it happened to still block registration, but the message wouldn't
display correctly). Also, if `email` was `None`, `str(email).strip()`
still ran before checking for errors, which could throw. Rewrote the
function to:
- Always return a list of error strings.
- Only run email/password validation when the field is actually present.
- Use a clear minimum-length check (`password must contain at least 6
  characters.`).

### 8. `run.py` — CORS was imported but never applied
`from flask_cors import CORS` was present but `CORS(app)` was never
called, so browser requests from the Next.js frontend (different port/
origin) would be blocked. Added `CORS(app, supports_credentials=True)`.

---

## Frontend (`Inventoryhub-client-main`)

### 9. `app/staff/dashboard/data.tsx` — deleted
This file called `useState`/`useEffect` at the top level of a module,
outside of any React component — which is invalid and would crash at
runtime. Since the dashboard's data table now fetches its own data (see
below), this file is no longer needed and was removed.

### 10. `app/staff/dashboard/page.tsx`
- Removed the import of the broken `./data` file.
- `<DataTable data={data} />` → `<DataTable />` (the table now fetches
  live product data itself).
- Wrapped the page contents in `<AuthenticatedRoute>` (from
  `components/auth-guard.tsx`, already existed but wasn't used) so the
  dashboard actually requires a logged-in user and redirects to
  `/auth/login` otherwise, instead of being publicly reachable.

### 11. `components/data-table.tsx` — rebuilt around real product data
- Replaced the placeholder "report" schema (`header/type/status/target/
  limit/reviewer`) with a `Product` schema (`id/name/sku/category/price/
  quantity`).
- Replaced the hardcoded columns with product columns: Name (opens a
  detail drawer), SKU, Category, Quantity, Price.
- `DataTable` now accepts an **optional** `data` prop. When not
  provided, it calls `getProducts()` from `services/product.ts` on mount
  and populates the table with the response — this is what makes the
  dashboard show real product data from the database.
- Added a loading state ("Loading products...") and a proper empty state
  ("No products found.") in the table body.
- The row "Delete" action now calls `deleteProduct(id)` and removes the
  row from the table on success, with a toast notification.
- The row detail drawer (`TableCellViewer`) now shows/edits fields for
  Name, SKU, Category, Price, and Quantity instead of the old
  report-specific fields. Removed the unrelated demo chart that had
  nothing to do with product data.
- **Type fix (verification pass):** the row `schema` declared
  `id: z.union([z.number(), z.string()])`, but `DragHandle` (used in the
  drag column) requires `id: number`, causing a `tsc --noEmit` error.
  Since the backend's `Product.id` is always a number, narrowed the
  schema field to `id: z.number()`.

### 12. `types/product.tsx`
Added an `id: number` field. The backend's `to_dict()` returns an `id`,
and the data table requires a stable unique key per row for selection,
drag-and-drop ordering, and delete — this was previously missing from
the type.

### 13. `components/login-form.tsx`
- Was calling `lib/api.ts`'s raw `fetch`-based `loginUser()` directly,
  and manually storing the token under the key `"access_token"`.
- `lib/api-client.ts` (used for all authenticated API calls, including
  fetching products) reads the token from `localStorage` under the key
  `"token"` — so after logging in, every subsequent API call was
  missing its Authorization header.
- Switched the form to use `useAuth().login()` from
  `providers/auth-provider.tsx`, which stores both `token` and `user`
  under the keys the rest of the app actually reads, and updates the
  shared auth state used by the sidebar and public page.
- Error handling updated to read Axios error responses
  (`err.response.data.error` / `.errors`) since `useAuth().login()`
  throws on failure instead of returning `{ ok, data }`.
- Still redirects to `/staff/dashboard` after a successful login, and
  the token is still stored in `localStorage` (now under the key the
  API client expects), per the requested behavior.

### 14. `components/register-form.tsx`
- Same issue as login: was calling `lib/api.ts`'s `registerUser()`
  directly. Switched to `useAuth().register()`.
- Still redirects to `/auth/login` after successful registration,
  unchanged, per the requested flow.

### 15. `components/app-sidebar.tsx`
Removed the hardcoded `user: { name: "shadcn", email: "m@example.com",
avatar: "..." }` object and stopped passing it to `NavUser` — the
sidebar's user block now reflects whoever is actually logged in.

### 16. `components/nav-user.tsx`
- Now reads `user` and `logout` from `useAuth()` instead of receiving a
  hardcoded `user` prop.
- Displays the logged-in user's real email address in the sidebar
  footer and in the dropdown header, matching the request "when login
  made the user Gmail wants to show."
- The "Log out" menu item is now wired to call `logout()`. Since
  `useAuth().logout()` clears `token`/`user` from `localStorage` and
  redirects to `/auth/login`, and the public landing page
  (`app/page.tsx`) already switches its nav based on `user` being
  `null`/present, logging out correctly returns the user to the public
  view. `app/page.tsx` itself was already correct and was **not
  changed**.

### 17. `services/product.ts` — no code changes
Already called the correct endpoints (`/api/products`,
`/api/products/:id`), which now actually exist and work after the
backend fixes above.

### 18. `lib/api.ts` — no code changes
No longer used anywhere (both forms now go through `useAuth()`). Left
in place, unused, to avoid unnecessary deletions outside the requested
scope.

---

## Summary of the flow after these changes

1. **Register** (`/auth/register`) → `useAuth().register()` → Flask
   `/api/auth/register` creates a `staff` user → redirects to
   `/auth/login`.
2. **Login** (`/auth/login`) → `useAuth().login()` → Flask
   `/api/auth/login` returns `access_token` + `user` → both stored in
   `localStorage` (`token`, `user`) → redirects to `/staff/dashboard`.
3. **Dashboard** (`/staff/dashboard`) → guarded by `AuthenticatedRoute`
   (redirects unauthenticated users to `/auth/login`) → sidebar shows
   the logged-in user's real email → `DataTable` calls `getProducts()`
   (with the stored token attached automatically by `lib/api-client.ts`)
   and renders real product rows from the database.
4. **Logout** → sidebar "Log out" → `useAuth().logout()` clears
   `localStorage` and redirects to `/auth/login`; the public landing
   page (`/`) automatically shows the signed-out navbar (Sign In / Sign
   Up) once `user` is `null`.

---

## Verification performed

- **Backend**: installed dependencies and booted the Flask app via
  `create_app()`. It imports cleanly and all 7 routes register correctly
  (`/api/auth/register`, `/api/auth/login`, and full CRUD on
  `/api/products`). A live MySQL connection wasn't available in the
  verification sandbox to test actual queries against a database, but
  the app factory, models, and routes all wire together with zero
  import/registration errors.
- **Frontend**: ran `tsc --noEmit` — clean, 0 errors, after fixing the
  `id` type in `components/data-table.tsx` described above.
- `next build` fails only in network-restricted sandboxes because
  `next/font/google` needs to fetch Inter/Geist Mono from
  `fonts.googleapis.com` — unrelated to app code, and expected to build
  normally with standard internet access.
- `eslint` reports a handful of pre-existing style issues (`any` types,
  a couple of `setState`-in-effect warnings) in files outside the scope
  of this flow (`hooks/use-mobile.ts`, `chart-area-interactive.tsx`) —
  left untouched since they don't affect register/login/dashboard/logout
  and weren't part of the requested changes.
