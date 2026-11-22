# Appendix B — Client-Side (Public JavaScript) Analysis

| Field | Value |
|---|---|
| Target | `https://8008gear.com/` |
| Date | 2026-11-22 |
| Method | **Passive only.** Downloaded and analysed the site's own publicly-served static JavaScript (the same files any browser loads on a normal visit). No requests were sent to `/api/`, `/auth/`, `/admin/` or any state-changing endpoint. No payloads, no authentication attempts. |
| Scope of data | 43 distinct JS chunks (~1.1 MB) referenced across the az / ru / en homepages and the public contact, account and terms pages. |

This appendix extends the passive reconnaissance in SECURITY_REPORT.md §3.4. Its purpose is to map the application's architecture and **identify, not exploit**, areas for a future authorized test.

> **Nothing here is a confirmed vulnerability.** Several findings are *positive* security controls. Server-side enforcement of every behaviour described below is **inferred from client code and remains untested**, because active testing is not authorized.

---

## B.1 Source maps & secrets

| Check | Result |
|---|---|
| `sourceMappingURL` comments in any of 43 chunks | **None** ✅ |
| `.map` files served (spot-checked) | **404** ✅ |
| Hardcoded secrets (`sk_live_`, `AKIA…`, `AIza…`, JWTs, PEM, `ya29.`) | **None found** ✅ |
| Analytics/pixel IDs inlined in JS | None matched |
| Google OAuth client ID | `457063905071-…apps.googleusercontent.com` — **public by design** (OAuth client IDs are not secret). Not a finding. |

No client-side secret exposure was identified in the sampled bundles.

## B.2 Architecture observed

- **Backend API** is an internal service. The SSR layer proxies to `process.env.SSR_API_URL || process.env.API_PROXY_TARGET || http://127.0.0.1:4000`. The loopback address is a build-time fallback string only; it is **not** an externally reachable endpoint, and its presence in the bundle is not a vulnerability.
- **Caddy** reverse-proxies the browser-facing API paths (`/auth`, `/cart`, `/orders`, `/reviews`, `/admin`, `/points`, `/track`, `/csrf-token`, `/health`) to that internal service, as shown by a path-allowlist regex in the client router.

## B.3 Authentication & session model (inferred)

| Observation | Evidence | Assessment |
|---|---|---|
| Cookie-based sessions | 22 fetches use `credentials:"include"`; **no** `Authorization: Bearer`, **no** auth token in `localStorage`/`sessionStorage` (only a `8008-visit` analytics flag) | ✅ Consistent with HttpOnly session cookies. Cookie flags themselves were not observable (no cookie set on anonymous pages). |
| CSRF protection present | Client fetches `/csrf-token` (`credentials:"include"`, `cache:"no-store"`), stores `csrfToken`, and sends `x-csrf-token` on state-changing requests (header referenced 8×) | ✅ Double-submit / header-token CSRF pattern. Server-side validation untested. |
| Open-redirect guard | A URL-validation routine rejects control characters and compares `new URL(next, base).origin` against the site origin, using `http://8008.invalid` as a sentinel base | ✅ Indicates post-login redirect targets are validated client-side. Server-side equivalent untested. |
| Google sign-in | `/auth/google`; YouTube task uses an OAuth `accessToken` sent to the server for verification | Standard; server-side token validation untested. |

## B.4 API surface map (for authorized-test scoping)

Derived from client code. **Listing an endpoint is not testing it.**

**Auth / account:** `/auth/login`, `/auth/register`, `/auth/google`, `/auth/logout`, `/auth/logout-all`, `/auth/me`, `/auth/me/delete`, `/auth/me/export`, `/auth/me/mail-preference`, `/auth/password/{forgot,reset,check,change}`, `/auth/verification/{resend,resend-by-email}`, `/csrf-token`

**Catalog:** `/catalog/{mega-menu,brands,announcements,popular-products}`, `/products`, `/catalog/categories/{slug}/products/{slug}`, `/catalog/pages/{n}`

**Cart / checkout:** `/cart/items`, `/cart/items/{id}`, `/cart/quote`, `/orders/checkout`, `/orders/mine`, `/orders/mine/{order_number}`, `/orders/mine/{order_number}/cancel`, `/orders/points`

**Loyalty ("8008 Coin"):** `/points/rewards`, `/points/rewards/{id}/redeem`, `/points/tasks`, `/points/tasks/{id}/{social,youtube/verify,watch/start,watch/beat,watch/complete}`, `/points/coupons/mine`, `/points/coupons/seen`

**Uploads:** `/admin/upload`, `/admin/upload-media`, `/reviews/upload-media`, `/uploads/…`

**Telemetry:** `/track/{visit,vitals,search-pick}`

## B.5 Observations worth an authorized test

### B.5.1 Order endpoints are user-scoped in the path (positive)
`/orders/mine` and `/orders/mine/{order_number}` use a `mine` segment rather than a raw global order ID. This pattern suggests the server resolves orders against the authenticated session rather than trusting a client-supplied ID — the correct design against IDOR. **Whether the server actually enforces ownership (and whether `{order_number}` values are unguessable) is untested** and should be the first item in an authorized test.

### B.5.2 Loyalty "watch to earn" flow has an anti-abuse design (positive, verify enforcement)
Earning coins by watching a video runs `watch/start` → server returns a `session` token → periodic `watch/beat` POSTs carry `{session, t: currentPlaybackTime}` → `watch/complete` carries `{session}`; the server returns a `watched` counter. Because the server issues and tracks the session, a naive "just call complete" abuse is unlikely to succeed. **An authorized test should confirm the server enforces minimum elapsed time, realistic beat cadence, and one reward per task/user, and that `youtube/verify` and `/social` cannot be satisfied without the real action.**

### B.5.3 Checkout uses server-side quoting (positive)
`/cart/quote` and `/orders/checkout` (plus `/orders/points`) indicate totals and point effects are computed server-side via a quote step rather than trusting client values. **Confirm under authorized test** that final price, discounts, coupon validity and coins are recomputed server-side at order creation and cannot be overridden by client input.

### B.5.4 File upload — client restricts MIME, server must re-validate (F-07)
Review media uploads restrict the file picker to `image/avif`, `image/jpeg`, `image/png`, `image/webp` **on the client only**. `/admin/upload`, `/admin/upload-media` and `/reviews/upload-media` all POST multipart bodies with an `x-csrf-token` header. Client-side `accept` filters are trivially bypassed. The server must independently enforce content type, size, re-encode or sanitise images, store uploads off the application origin or without execute permissions, and apply authentication/authorization (especially on the `/admin/*` paths). **Server behaviour untested.**

## B.6 Net effect on the assessment

The deeper passive review **raised confidence in the application's design**: it adds CSRF defence, cookie-based auth without token-in-storage, redirect validation, user-scoped order access and an anti-abuse loyalty flow to the strong HTTP-header posture already documented. It did **not** find new exploitable weaknesses. It also **cannot clear** the categories that need active testing (§5 of the main report) — it only sharpens the target list for when authorization or source code is provided.

---

## B.7 New register entry

### F-07 — File upload relies on client-side MIME filtering; admin upload paths exposed in client bundle

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration / A04:2021 – Insecure Design |
| **Severity** | Informational |
| **CVSS 3.1** | N/A (server-side validation untested) |
| **Affected component** | `/admin/upload`, `/admin/upload-media`, `/reviews/upload-media`; client upload components |
| **Evidence** | Client `accept` list limited to 4 image types; endpoint paths present as strings in public JS; CSRF header sent |
| **Status** | Observed (client-side); server enforcement untested |
| **Remediation** | Enforce server-side allow-list by content sniffing (magic bytes), cap size, re-encode images, strip metadata, randomise stored filenames, serve from a no-exec location/separate origin, and require authentication + role authorization on `/admin/*`. Confirm the `/admin/*` handlers reject non-admin sessions. |
