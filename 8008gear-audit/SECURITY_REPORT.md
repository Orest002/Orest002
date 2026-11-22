# Security Assessment Report — 8008gear.com

| Field | Value |
|---|---|
| Target | `https://8008gear.com/` (incl. `/ru`, `/en` locales) |
| Assessment date | 2026-11-22 |
| Assessment type | **Passive, non-intrusive review only** |
| Authorization status | **No written authorization found — active testing NOT performed** |
| Source code | Not provided |
| Requests sent to target | 8 HTTP GETs (ordinary page / asset loads, browser User-Agent) |
| Report version | 1.0 |

---

## 1. Authorization & Scope (Phase 1)

### 1.1 What was checked

| Item | Result | Evidence |
|---|---|---|
| Written authorization / engagement letter in the working repository | **Not present.** The repository holds only a GitHub profile `README.md`, with no mention of 8008gear. | `git log`, file listing, `grep -i "8008\|gear\|authoriz\|scope"` |
| Scope document / rules of engagement | **Not present** | same |
| `/.well-known/security.txt` | Present. It has `Contact`, `Expires`, `Preferred-Languages`, `Canonical`. It has **no `Policy:` field**, so no VDP, bug bounty or safe harbor is published. | See Appendix A.2 |
| Public bug bounty / VDP | None found on the site or referenced in security.txt | — |
| Terms of Use (`/en/terms-of-use`, last updated 24 Oct 2026) | Section 8 "Prohibited actions" forbids: *"interfering with the operation of the Site or attempting to bypass its security systems"* and *"collecting data or placing orders using automated tools (bots, scripts)"* | See Appendix A.3 |

### 1.2 Determination

Active security testing of 8008gear.com is **not authorized**:

- I found no written permission from the site owner.
- The owner publishes no disclosure policy or safe harbor.
- The site's Terms of Use explicitly prohibit attempts to bypass security controls and automated data collection.

As the engagement brief requires, this assessment was therefore limited to:

- **Passive reconnaissance.** Only what an ordinary visitor's browser receives: the homepage, standard crawler/researcher files (security.txt, robots.txt, sitemap.xml), the Terms of Use page, and three JavaScript files the homepage itself loads.
- **No** payloads, path brute-forcing, parameter tampering, authentication attempts, scanners, fuzzing, account creation, orders or payments.
- **No** requests to `Disallow`ed paths (`/api/`, `/auth/`, `/dashboard`, etc.).

Phases 3 (Security Review), 4 (Source Code Review) and 5 (Validation) could not be completed. Section 5 states, for each category, what passive data shows and what remains unassessed.

---

## 2. Methodology

1. Repository review for authorization artefacts.
2. Review of security.txt and Terms of Use.
3. Single fetch of the homepage, with response headers captured.
4. Fetch of `robots.txt` and `sitemap.xml`.
5. Offline analysis of the saved HTML (inline React Server Component payload, script inventory, third-party hosts, grep for credential patterns).
6. Fetch of 3 of the ~30 Next.js chunks referenced by the homepage. I checked them for `sourceMappingURL` and `SourceMap` headers, API paths and auth/payment indicators.

All analysis after the fetch was done offline on saved copies.

---

## 3. Passive Reconnaissance Results (Phase 2)

### 3.1 Technology stack

| Layer | Technology | Evidence |
|---|---|---|
| CDN / WAF | Cloudflare (Network Error Logging enabled, email obfuscation) | `server: cloudflare`, `cf-ray`, `nel`, `/cdn-cgi/scripts/.../email-decode.min.js` |
| Reverse proxy | Caddy | `via: 1.1 Caddy` |
| Framework | Next.js, App Router, React Server Components, ISR/prerender | `x-nextjs-cache`, `x-nextjs-prerender`, `vary: rsc, next-router-state-tree…`, `/_next/static/chunks/app/(az)/…`, `self.__next_f.push` |
| i18n | Route groups `(az)`, `(ru)`; locales az / ru / en | chunk paths, sitemap `hreflang` |
| Identity | Google Identity Services (Sign in with Google) allowed by CSP; email verification flow exists | CSP `script-src https://accounts.google.com/gsi/client`; robots `Disallow: /verify-email` |
| Analytics / ads | Google Tag Manager / GA, Google Ads / DoubleClick, Yandex Metrica, Meta Pixel, TikTok Pixel, Cloudflare Web Analytics | CSP allowlist |

No framework or server **version numbers** were disclosed in headers or in the sampled JS.

### 3.2 Security headers (homepage, `HTTP/2 200`)

| Header | Value (abridged) | Assessment |
|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | ✅ Good. Not preload-eligible (F-05). |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'unsafe-inline' <13 third-party origins>; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; …` and a second policy `upgrade-insecure-requests` | ⚠️ Strong structure, weakened by `'unsafe-inline'` and a broad script allowlist (F-01) |
| `X-Frame-Options` | `DENY` | ✅ |
| `X-Content-Type-Options` | `nosniff` | ✅ |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | ✅ |
| `Permissions-Policy` | camera, microphone, geolocation, payment, usb, sensors all `()` | ✅ |
| `Cross-Origin-Opener-Policy` | `same-origin-allow-popups` | ✅ Appropriate for Google sign-in popups |
| `Cross-Origin-Resource-Policy` | `same-origin` | ✅ |
| `Origin-Agent-Cluster` | `?1` | ✅ |
| `X-Permitted-Cross-Domain-Policies` | `none` | ✅ |
| `X-XSS-Protection` | `0` | ✅ Correct modern setting |
| `X-DNS-Prefetch-Control` | `off` | ✅ |
| `Set-Cookie` | none on anonymous homepage | ✅ Nothing to assess. Session cookie flags remain unknown. |

### 3.3 Publicly exposed configuration

- **robots.txt** lists restricted areas: `/account`, `/cart`, `/dashboard`, `/search`, `/login`, `/verify-email`, `/unsubscribe`, `/api/`, `/auth/`, `/track/`, `/mail/` (F-02).
- **Inline RSC payload** contains public storefront settings: `"paymentHoldMinutes":60`, `"points":{"enabled":true,"earnPerAzn":10}`, cookie-consent categories with `"marketingReady":false`, and delivery SLAs (F-06).
- **Credential patterns:** No API keys, private keys, cloud credentials or secrets matched in the homepage HTML or sampled JS. Patterns searched: `sk_live_`, `AKIA…`, `AIza…`, PEM headers, `api_key=`, `secret=`, `password=`. Analytics measurement IDs were not found inline either.

### 3.4 JavaScript & source maps

- About 30 hashed chunks are served from `/_next/static/chunks/`. Three were sampled.
- **No `sourceMappingURL` comments** and **no `SourceMap`/`X-SourceMap` headers** were observed. Source maps appear not to be published, but this is unverified for the remaining chunks.
- No `/api/…` or `/auth/…` route strings appeared in the homepage or sampled chunks. API routes are probably in route-specific chunks that were not loaded.

### 3.5 API documentation

I found no public API documentation, and none is referenced. I did not probe for `/swagger`, `/openapi.json`, `/graphql` or similar, because that would be path discovery, which is out of scope.

### 3.6 Authentication architecture (as visible publicly)

- Google Identity Services ("Sign in with Google" / One Tap) is permitted by CSP in `script-src`, `connect-src` and `frame-src`.
- Email-based accounts with an email verification step exist (`/verify-email`).
- An authenticated `/account` area exists, plus an `/unsubscribe` flow (likely token-based links in email).
- `/dashboard` is listed only at the root locale, with no `/ru` or `/en` variants. That pattern suggests a non-localised back-office/admin area (inference, not verified).
- `/auth/` and `/api/` prefixes indicate server-side route handlers.

---

## 4. Findings

> **Important:** No exploitable vulnerability was confirmed. All findings below are **hardening observations** derived from publicly served content. Severity reflects defence-in-depth value. CVSS scores are given only where a score is justified; for configuration observations with no demonstrated exploit path, CVSS is marked N/A.

---

### F-01 — CSP allows `'unsafe-inline'` scripts and a broad third-party script allowlist

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration |
| **Severity** | Low |
| **CVSS 3.1** | N/A. Hardening gap; no injection point identified. |
| **Affected component** | `Content-Security-Policy` response header, all HTML pages |
| **Status** | Observed (configuration fact). Impact is conditional on a separate XSS flaw. |

**Technical explanation.**
`script-src` contains `'unsafe-inline'` and no nonce or hash. If an attacker ever finds an HTML injection point (for example in product reviews, search reflection or blog content), injected inline `<script>` would execute, and CSP would provide no mitigation. The homepage contains 51 inline `<script>` blocks and 0 `nonce=` attributes.

The allowlist also contains 13 third-party script origins, including `https://www.google.com`, `https://www.googletagmanager.com`, `https://connect.facebook.net` and `https://mc.yandex.*`. Some of these origins host endpoints that are publicly documented CSP-bypass gadgets (JSONP or script-gadget behaviour). That would weaken a strict policy even after `'unsafe-inline'` is removed. Every listed origin is also a supply-chain dependency with full script execution in the page.

`img-src` includes the scheme-wide source `https:`, which makes the per-host list redundant and allows image-beacon exfiltration from injected content.

**Evidence.**
```
content-security-policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://www.youtube.com
  https://accounts.google.com/gsi/client https://www.googletagmanager.com https://mc.yandex.ru https://mc.yandex.com
  https://mc.yandex.az https://yastatic.net https://static.cloudflareinsights.com https://www.googleadservices.com
  https://googleads.g.doubleclick.net https://www.google.com https://connect.facebook.net https://analytics.tiktok.com; …
  img-src 'self' data: blob: https: …
```
Offline count on saved homepage: 51 inline `<script>` elements, 0 `nonce=` attributes.

**Potential impact.** This control does not cause XSS. It removes a mitigation layer, so any future XSS becomes immediately exploitable: session/action abuse in the victim's account, cart or checkout manipulation, and phishing overlays.

**Safe local reproduction.**
1. Create a local Next.js app and serve it with the identical CSP header (copy it from Appendix A.1).
2. Add a page that renders a query parameter unsafely: `<div dangerouslySetInnerHTML={{__html: searchParams.q}} />`.
3. Visit `http://localhost:3000/?q=<img src=x onerror=alert(document.domain)>`. The handler executes, because `'unsafe-inline'` permits inline event handlers.
4. Replace `'unsafe-inline'` with `'nonce-{random}' 'strict-dynamic'` and repeat. The payload is blocked and a CSP violation is reported in DevTools.

**Remediation.**
- Move to a nonce-based strict CSP: `script-src 'nonce-{per-request}' 'strict-dynamic' https: 'unsafe-inline'`. Here `https:` and `'unsafe-inline'` act only as fallbacks for old browsers and are ignored when a nonce is present. Next.js supports nonces via middleware (`headers().get('x-nonce')`); this makes affected pages dynamic, so weigh the effect on the ISR caching currently in use.
- Alternatively, use hash-based CSP for static/prerendered pages.
- Load analytics/ad tags through a single GTM container behind consent. Remove origins that are not needed (`www.google.com` in `script-src` is the riskiest).
- Replace `img-src … https:` with an explicit host list.
- Add `report-to` / `report-uri` for CSP to collect violations before enforcing (`Content-Security-Policy-Report-Only` first).

---

### F-02 — robots.txt enumerates sensitive application paths

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration (information exposure) |
| **Severity** | Informational |
| **CVSS 3.1** | N/A |
| **Affected component** | `/robots.txt` |

**Explanation.** robots.txt is advisory and public. It reveals `/dashboard` (likely back-office), `/api/`, `/auth/`, `/track/` and `/mail/`. This is common practice and not a vulnerability. It does give an attacker a ready map of high-value endpoints, so the security of those paths must rest entirely on server-side authentication and authorization.

**Evidence.** See Appendix A.4.

**Impact.** Reconnaissance aid only.

**Safe local reproduction.** Not applicable (information disclosure by design).

**Remediation.** Keep the entries if needed for SEO. For pages that should not be indexed, prefer `X-Robots-Tag: noindex` or `<meta name="robots" content="noindex">`, and consider dropping `/dashboard` from robots.txt. Ensure `/dashboard` and `/api/*` enforce server-side role checks in each route handler or server action, not only in `middleware.ts`. Consider an IP allowlist or Cloudflare Access in front of `/dashboard`.

---

### F-03 — Infrastructure fingerprinting via response headers

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration |
| **Severity** | Informational |
| **CVSS 3.1** | N/A |
| **Affected component** | All responses |

**Explanation.** `via: 1.1 Caddy` reveals the origin reverse proxy. `x-nextjs-cache`, `x-nextjs-prerender` and `x-nextjs-stale-time` reveal Next.js and its caching state. No version numbers are exposed, which limits the value to an attacker.

**Evidence.** See Appendix A.1.

**Impact.** Minor. It narrows the attacker's research to Caddy and Next.js vulnerabilities, for example Next.js middleware-authorization bypass advisories such as CVE-2025-29927.

**Safe local reproduction.** `curl -sI http://localhost:<port>/` against a local Caddy + Next.js stack shows the same headers.

**Remediation.** In the Caddyfile, add `header -Via` (or `header_down -Via` in `reverse_proxy`) and strip `x-nextjs-*` headers at Caddy or with a Cloudflare Transform Rule. More importantly, keep Next.js patched. Do not rely on `middleware.ts` as the only authorization layer, and block the `x-middleware-subrequest` request header at the edge if running a Next.js version affected by CVE-2025-29927. **The Next.js version in use was not determined.**

---

### F-04 — No published vulnerability disclosure policy

| | |
|---|---|
| **OWASP** | N/A (security process) |
| **Severity** | Informational |
| **CVSS 3.1** | N/A |
| **Affected component** | `/.well-known/security.txt` |

**Explanation.** security.txt is RFC 9116 compliant (the required `Contact` and `Expires` are present). It omits the recommended `Policy:` field, so researchers have no stated scope, rules or safe harbor. The Terms of Use also prohibit security testing outright. Researchers who find issues therefore have legal uncertainty, which discourages reporting. The contact is a consumer webmail mailbox, and no `Encryption:` key is offered.

**Evidence.** See Appendix A.2.

**Remediation.** Publish a short VDP page (scope, safe-harbor language, expected response time) and link it via `Policy:`. Use a role address on the company domain (for example `security@8008gear.com`). Optionally add `Encryption:` and `Acknowledgments:`. Consider adding a carve-out in ToS §8 for good-faith research conducted under the VDP.

---

### F-05 — HSTS not preload-eligible

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration |
| **Severity** | Informational |
| **CVSS 3.1** | N/A |
| **Affected component** | `Strict-Transport-Security` header |

**Explanation.** The current header (`max-age=31536000; includeSubDomains`) is good. Without `preload` and HSTS-preload-list submission, a user's **first** visit over plain HTTP (for example after typing `8008gear.com`) can still be intercepted on a hostile network before HSTS is learned. Whether port 80 redirects to HTTPS was not tested.

**Remediation.** After confirming every subdomain serves HTTPS, set `max-age=63072000; includeSubDomains; preload` and submit at hstspreload.org.

---

### F-06 — Business-rule configuration exposed in client payload (observation)

| | |
|---|---|
| **OWASP** | A04:2021 – Insecure Design (relevant only if enforced client-side) |
| **Severity** | Informational |
| **CVSS 3.1** | N/A |
| **Affected component** | Inline React Server Component payload on all pages |

**Explanation.** The client payload exposes `"paymentHoldMinutes":60` (order or stock reservation window) and `"points":{"enabled":true,"earnPerAzn":10}` (loyalty "8008 Coin" earn rate). These values are not secret and are reasonable to show to customers. Their presence identifies **business-logic areas** that warrant review under an authorized engagement:

- Stock holds: inventory exhaustion through mass unpaid reservations.
- Coin earning and redemption: race conditions, double redemption, earning on later-cancelled orders.
- Single-use coupons: reuse or parallel redemption.

ToS §5 describes these rules, including that coins are clawed back on cancellations and coupons are single-use.

**Evidence.**
```
"sales":{"recentlyViewed":{"enabled":true},"paymentHoldMinutes":60,…},"points":{"enabled":true,"earnPerAzn":10}
```

**Impact.** None by itself. The risk exists only if the server trusts client-side values. **This was not tested.**

**Safe local reproduction.** In a local copy of the application, send an order-creation request containing a modified `points` or price field and confirm the server recomputes all values. Fire N parallel coupon-redemption requests and confirm only one succeeds (database unique constraint or row lock).

**Remediation.** Make sure point accrual, coupon validity, prices, totals and hold duration are computed and enforced server-side. Coupon/coin redemption should be atomic (transaction with `SELECT … FOR UPDATE` or a unique constraint on `(coupon_id, used)`). Unpaid holds need per-user and per-IP rate limits.

---

## 5. Category Coverage (Phase 3)

| # | Category | Passive observation | Status |
|---|---|---|---|
| 1 | Broken Access Control | `/dashboard`, `/account`, `/api/`, `/auth/` exist (robots.txt). CSP `frame-ancestors 'none'` + XFO DENY prevent clickjacking. | **Not assessed.** Requires authorization or source. |
| 2 | Authentication weaknesses | Google Identity Services + email verification flow. | **Not assessed** |
| 3 | Session management | No cookies set on anonymous pages. Session cookie flags (`HttpOnly`, `Secure`, `SameSite`) unknown. | **Not assessed** |
| 4 | SQL Injection indicators | None observable passively. | **Not assessed.** No input testing performed. |
| 5 | Cross-Site Scripting indicators | No reflected input observed on pages fetched. CSP permits inline script (F-01). | **Partially:** configuration only |
| 6 | CSRF protection | CSP `form-action 'self'` limits form posts from injected content. CSRF tokens / SameSite / Origin checks unknown. Next.js Server Actions perform Origin/Host comparison by default (version-dependent). | **Not assessed** |
| 7 | SSRF indicators | No URL-fetching features observed. | **Not assessed** |
| 8 | IDOR indicators | `/account`, `/track/` (likely order tracking) are candidate areas. | **Not assessed** |
| 9 | Security misconfiguration | Strong header set. F-01, F-03, F-05. | **Assessed (passive)** |
| 10 | Sensitive information exposure | No secrets or source maps in sampled assets. F-02, F-06. | **Assessed (passive, sampled)** |
| 11 | Insecure API design | No public API docs. `/api/` exists. | **Not assessed** |
| 12 | Business logic | Loyalty coins, single-use coupons, 60-minute payment hold (F-06). | **Not assessed** |
| 13 | File upload security | No upload feature observed publicly. Reviews may allow images (unknown). | **Not assessed** |
| 14 | Payment workflow security | ToS: "Payment card details are not stored on the Site". CSP `Permissions-Policy: payment=()`. Payment provider unknown. | **Not assessed.** No orders placed. |

## 6. Source Code Review (Phase 4)

**Not performed.** No source code for 8008gear.com was provided. If the owner supplies the repository, priority review areas are:

1. Every `app/**/route.ts` and Server Action under `/api` and `/auth`: authentication and **object-level** authorization.
2. `/dashboard` role enforcement outside middleware.
3. Order, coupon and coin transactions (atomicity and server-side pricing).
4. Payment-provider callback/webhook signature verification and idempotency.
5. Email-verification and unsubscribe token entropy and expiry.
6. Google ID-token verification (`aud`, `iss`, `exp`, `email_verified`).
7. Rendering of reviews and blog content (`dangerouslySetInnerHTML`, Markdown sanitisation).
8. `npm audit` / lockfile review, Next.js version.
9. Secrets management (`.env`, `NEXT_PUBLIC_*` leakage).

## 7. Validation (Phase 5)

No validation was performed against the live site. The local reproduction steps in Section 4 use self-hosted test applications only.

## 8. Limitations

- Passive, single-snapshot review of 8 resources. Results may not reflect authenticated areas, other routes or later deployments.
- Only 3 of ~30 JS chunks were inspected, so source-map and secret checks are sample-based.
- Absence of evidence is not evidence of absence. The site's application-layer security (access control, injection, business logic, payments) **remains unassessed**.

---

## Appendix A — Evidence

### A.1 Homepage response headers (2026-11-22 11:42:45 GMT)
```
HTTP/2 200
content-type: text/html; charset=utf-8
cache-control: s-maxage=10, stale-while-revalidate=31535990
content-security-policy: upgrade-insecure-requests
content-security-policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://www.youtube.com https://accounts.google.com/gsi/client https://www.googletagmanager.com https://mc.yandex.ru https://mc.yandex.com https://mc.yandex.az https://yastatic.net https://static.cloudflareinsights.com https://www.googleadservices.com https://googleads.g.doubleclick.net https://www.google.com https://connect.facebook.net https://analytics.tiktok.com; style-src 'self' 'unsafe-inline' https://accounts.google.com/gsi/style; img-src 'self' data: blob: https: https://i.ytimg.com https://www.google-analytics.com https://www.googletagmanager.com https://mc.yandex.ru https://mc.yandex.com https://mc.yandex.az https://mc.yandex.md; font-src 'self' data:; object-src 'none'; connect-src 'self' https://accounts.google.com/gsi/ https://www.google-analytics.com https://*.google-analytics.com https://*.analytics.google.com https://www.googletagmanager.com https://mc.yandex.ru https://mc.yandex.com https://mc.yandex.az https://mc.yandex.md https://cloudflareinsights.com https://www.google.com https://google.com https://www.googleadservices.com https://googleads.g.doubleclick.net https://*.doubleclick.net https://connect.facebook.net https://www.facebook.com https://analytics.tiktok.com https://*.tiktok.com https://*.tiktokw.us; frame-ancestors 'none'; frame-src https://www.youtube.com https://www.youtube-nocookie.com https://accounts.google.com/gsi/ https://mc.yandex.ru https://mc.yandex.com https://mc.yandex.az https://mc.yandex.md https://td.doubleclick.net https://www.googletagmanager.com https://www.facebook.com; base-uri 'self'; form-action 'self'
cross-origin-opener-policy: same-origin-allow-popups
cross-origin-resource-policy: same-origin
nel: {"report_to":"cf-nel","success_fraction":0.0,"max_age":604800}
origin-agent-cluster: ?1
permissions-policy: camera=(), microphone=(), geolocation=(), payment=(), usb=(), magnetometer=(), gyroscope=(), accelerometer=()
referrer-policy: strict-origin-when-cross-origin
strict-transport-security: max-age=31536000; includeSubDomains
vary: rsc, next-router-state-tree, next-router-prefetch, next-router-segment-prefetch, Accept-Encoding
via: 1.1 Caddy
x-content-type-options: nosniff
x-dns-prefetch-control: off
x-frame-options: DENY
x-nextjs-cache: HIT
x-nextjs-prerender: 1
x-nextjs-stale-time: 30
x-permitted-cross-domain-policies: none
x-xss-protection: 0
server: cloudflare
alt-svc: h3=":443"; ma=86400
```
(`report-to` token and `cf-ray` omitted.)

### A.2 `/.well-known/security.txt`
```
Contact: mailto:8008gear@gmail.com
Expires: 2027-11-22T11:31:10Z
Preferred-Languages: az, ru, en
Canonical: https://8008gear.com/.well-known/security.txt
```

### A.3 Terms of Use §8 (excerpt, `/en/terms-of-use`, last updated 24 October 2026)
```
8. Prohibited actions
- interfering with the operation of the Site or attempting to bypass its security systems;
- collecting data or placing orders using automated tools (bots, scripts);
- creating an account in another person's name or using someone else's account without permission;
- using the Site for purposes contrary to the law.
```

### A.4 `/robots.txt`
```
User-Agent: *
Allow: /
Disallow: /account
Disallow: /cart
Disallow: /dashboard
Disallow: /search
Disallow: /login
Disallow: /verify-email
Disallow: /unsubscribe
Disallow: /ru/account   (… /ru/* and /en/* variants of account, cart, search, login, verify-email, unsubscribe …)
Disallow: /api/
Disallow: /auth/
Disallow: /track/
Disallow: /mail/
Host: 8008gear.com
Sitemap: https://8008gear.com/sitemap.xml
```

### A.5 Request log
| # | Method | URL | Status |
|---|---|---|---|
| 1 | GET | `/` | 200 |
| 2 | GET | `/.well-known/security.txt` | 200 |
| 3 | GET | `/robots.txt` | 200 |
| 4 | GET | `/sitemap.xml` | 200 |
| 5 | GET | `/en/terms-of-use` | 200 |
| 6 | GET | `/_next/static/chunks/app/(az)/page-332178b1f1b50d26.js` | 200 |
| 7 | GET | `/_next/static/chunks/app/(ru)/layout-7f1ec95dc395c5cb.js` | 200 |
| 8 | GET | `/_next/static/chunks/main-app-83a26ed8830cb370.js` | 200 |
