# Remediation Plan — 8008gear.com

Assessment date: 2026-11-22 · Inputs: [VULNERABILITY_REGISTER.md](VULNERABILITY_REGISTER.md)

The findings are low-severity hardening items. The highest-value action is **Phase 0**, because the business-critical areas of the store have not yet been tested at all.

## Phase 0 — Close the assessment gap (Week 1–2) · Priority: High

| Step | Action | Owner | Done when |
|---|---|---|---|
| 0.1 | Sign a scope / rules-of-engagement letter. It should name the in-scope hosts (prefer a **staging** copy of production), test windows, test accounts (customer ×2, admin ×1), sandbox payment credentials, and out-of-scope items (DoS, real orders, social engineering). | Owner / management | Signed document on file |
| 0.2 | Provide read access to the application repository for source review. | Engineering lead | Access granted |
| 0.3 | Run the authorized test. Focus areas: IDOR on orders, addresses, tracking and reviews; `/dashboard` role enforcement; coupon and coin race conditions; server-side price and total computation; payment webhook signature verification; email-verification and unsubscribe token strength; Google ID-token validation. | Security tester | Report delivered |

## Phase 1 — Quick wins (Week 1) · Effort: < 1 day total

| Finding | Action | Effort | Verification |
|---|---|---|---|
| F-04 | Publish `/security` (VDP) page: scope, safe-harbor statement, response SLA. Add `Policy: https://8008gear.com/security` to security.txt. Switch contact to `security@8008gear.com`. Add a good-faith-research carve-out to ToS §8. | 2–3 h | `curl https://8008gear.com/.well-known/security.txt` shows `Policy:` |
| F-03 | Caddyfile: `reverse_proxy … { header_down -Via header_down -X-Nextjs-Cache header_down -X-Nextjs-Prerender header_down -X-Nextjs-Stale-Time }` (or a Cloudflare Response Header Transform Rule). | 30 min | `curl -sI` shows no `via`/`x-nextjs-*` |
| F-03 (related) | Confirm the Next.js version is patched against known advisories (e.g. CVE-2025-29927, the middleware auth bypass). Strip the inbound `x-middleware-subrequest` header at Cloudflare/Caddy as defence-in-depth. | 1 h | `npm ls next` ≥ patched release; header rule active |
| F-02 | Decide whether to keep `/dashboard` in robots.txt. Add `X-Robots-Tag: noindex` on private routes. Put `/dashboard` behind Cloudflare Access or an IP allowlist. | 1–2 h | `/dashboard` returns the Access challenge to unauthenticated users |

## Phase 2 — HSTS preload (Week 2–3)

| Finding | Action | Effort | Verification |
|---|---|---|---|
| F-05 | Inventory all subdomains and confirm each serves valid HTTPS. Confirm port 80 → 443 redirect. Set `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` and submit to hstspreload.org. | 2 h + list propagation (weeks) | hstspreload.org status "preloaded" |

## Phase 3 — Strict CSP (Week 2–6) · Effort: 2–5 days

| Step | Action |
|---|---|
| 3.1 | Deploy the target policy as `Content-Security-Policy-Report-Only` with a `report-to` endpoint (e.g. Cloudflare, Sentry, report-uri). Keep the current enforcing policy in place. |
| 3.2 | Generate a per-request nonce in `middleware.ts`, pass it via a request header, and apply it to `<Script nonce>` and Next.js inline scripts (Next.js reads the nonce from the CSP header automatically). Note: nonce-based CSP makes pages dynamic. Evaluate the cost against current ISR caching, or use hash-based CSP for fully static pages. |
| 3.3 | Target policy: `script-src 'nonce-{n}' 'strict-dynamic' https: 'unsafe-inline'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`. Here `https:` and `'unsafe-inline'` are fallbacks ignored by modern browsers when a nonce is present. |
| 3.4 | Load marketing pixels (Meta, TikTok, Yandex, Google Ads) only through GTM after consent. The payload already models consent (`marketingReady:false`). Remove origins that become unnecessary, especially `https://www.google.com` in `script-src`. |
| 3.5 | Replace `img-src … https:` with an explicit host list. |
| 3.6 | Review violation reports for 1–2 weeks, then promote to enforcing. |

**Verification:** the local XSS reproduction in SECURITY_REPORT.md §F-01 is blocked, and the CSP Evaluator (csp-evaluator.withgoogle.com) shows no high-severity issues.

## Phase 4 — Business-logic assurance (with Phase 0.3)

| Finding | Control to verify or implement |
|---|---|
| F-06 | Server recomputes price, discounts, coins earned and totals; ignores client-supplied values. |
| F-06 | Coupon/coin redemption is atomic (DB transaction + row lock, or unique constraint). Concurrent duplicate requests yield a single success. |
| F-06 | Unpaid stock holds (`paymentHoldMinutes: 60`) have per-account and per-IP limits plus a cap on concurrent pending orders, to prevent inventory exhaustion. |
| F-06 | Coins are clawed back on cancellation or return, as ToS §5.2 states. Add a test for the cancel-after-redeem sequence. |

## Tracking

| ID | Severity | Target date | Status |
|---|---|---|---|
| Phase 0 | — (coverage gap) | +2 weeks | Not started |
| F-01 | Low | +6 weeks | Not started |
| F-02 | Info | +1 week | Not started |
| F-03 | Info | +1 week | Not started |
| F-04 | Info | +1 week | Not started |
| F-05 | Info | +3 weeks | Not started |
| F-06 | Info | With Phase 0.3 | Not started |

**Retest:** After Phases 1–3, a passive re-check of headers, security.txt and CSP takes under 30 minutes and needs no special authorization. Phase 4 items require the authorized engagement.
