# Düzəliş Planı — 8008gear.com

Qiymətləndirmə tarixi: 22.11.2026 · Giriş məlumatları: [VULNERABILITY_REGISTER.md](VULNERABILITY_REGISTER.md)

Tapıntılar aşağı ciddilikli gücləndirmə məsələləridir. Ən dəyərli addım **Mərhələ 0**-dır, çünki mağazanın biznes üçün kritik sahələri hələ ümumiyyətlə test edilməyib.

## Mərhələ 0 — Qiymətləndirmə boşluğunu bağlamaq (1–2-ci həftə) · Prioritet: Yüksək

| Addım | Tədbir | Məsul | Tamamlanma meyarı |
|---|---|---|---|
| 0.1 | Əhatə / iş qaydaları məktubunu imzalayın. Məktubda bunlar göstərilməlidir: əhatəyə daxil hostlar (istehsalın **staging** surəti üstünlük təşkil edir), test vaxtları, test hesabları (müştəri ×2, admin ×1), sandbox ödəniş məlumatları və əhatədən kənar məsələlər (DoS, real sifarişlər, sosial mühəndislik). | Sahib / rəhbərlik | İmzalı sənəd mövcuddur |
| 0.2 | Mənbə kodu baxışı üçün tətbiq repozitoriyasına oxuma icazəsi verin. | Mühəndislik rəhbəri | Giriş verilib |
| 0.3 | İcazəli testi aparın. Diqqət sahələri: sifarişlər, ünvanlar, izləmə və rəylərdə IDOR; `/dashboard` rol nəzarəti; kupon və coin race condition-ları; qiymət və cəmin server tərəfində hesablanması; ödəniş webhook imzasının yoxlanması; e-poçt təsdiqi və abunəlikdən çıxma token-lərinin gücü; Google ID token yoxlanması. | Təhlükəsizlik testçisi | Hesabat təhvil verilib |

## Mərhələ 1 — Sürətli qazanclar (1-ci həftə) · Ümumi səy: < 1 gün

| Tapıntı | Tədbir | Səy | Yoxlama |
|---|---|---|---|
| F-04 | `/security` (VDP) səhifəsi dərc edin: əhatə, safe harbor bəyanatı, cavab müddəti. security.txt-ə `Policy: https://8008gear.com/security` əlavə edin. Əlaqəni `security@8008gear.com`-a keçirin. İstifadə Şərtləri §8-ə vicdanlı tədqiqat üçün istisna əlavə edin. | 2–3 saat | `curl https://8008gear.com/.well-known/security.txt` `Policy:` göstərir |
| F-03 | Caddyfile: `reverse_proxy … { header_down -Via header_down -X-Nextjs-Cache header_down -X-Nextjs-Prerender header_down -X-Nextjs-Stale-Time }` (yaxud Cloudflare Response Header Transform Rule). | 30 dəq | `curl -sI` `via`/`x-nextjs-*` göstərmir |
| F-03 (əlaqəli) | Next.js versiyasının məlum advisory-lərə qarşı yamandığını təsdiqləyin (məs. CVE-2025-29927, middleware auth bypass). Əlavə müdafiə kimi daxil olan `x-middleware-subrequest` başlığını Cloudflare/Caddy-də silin. | 1 saat | `npm ls next` ≥ yamanmış buraxılış; başlıq qaydası aktivdir |
| F-02 | `/dashboard`-u robots.txt-də saxlayıb-saxlamamağa qərar verin. Şəxsi marşrutlara `X-Robots-Tag: noindex` əlavə edin. `/dashboard`-u Cloudflare Access və ya IP allowlist arxasına qoyun. | 1–2 saat | `/dashboard` autentifikasiyasız istifadəçilərə Access yoxlamasını qaytarır |

## Mərhələ 2 — HSTS preload (2–3-cü həftə)

| Tapıntı | Tədbir | Səy | Yoxlama |
|---|---|---|---|
| F-05 | Bütün subdomenləri inventarlaşdırın və hər birinin etibarlı HTTPS xidmət etdiyini təsdiqləyin. 80 → 443 port yönləndirməsini təsdiqləyin. `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` təyin edin və hstspreload.org-a göndərin. | 2 saat + siyahının yayılması (həftələr) | hstspreload.org statusu "preloaded" |

## Mərhələ 3 — Ciddi CSP (2–6-cı həftə) · Səy: 2–5 gün

| Addım | Tədbir |
|---|---|
| 3.1 | Hədəf siyasəti `report-to` endpoint-i ilə (məs. Cloudflare, Sentry, report-uri) `Content-Security-Policy-Report-Only` kimi tətbiq edin. Cari məcburi siyasəti yerində saxlayın. |
| 3.2 | `middleware.ts`-də hər sorğu üçün nonce yaradın, onu sorğu başlığı ilə ötürün və `<Script nonce>`-a və Next.js inline skriptlərinə tətbiq edin (Next.js nonce-u CSP başlığından avtomatik oxuyur). Qeyd: nonce əsaslı CSP səhifələri dinamik edir. Bunun cari ISR keşləməsinə təsirini qiymətləndirin, yaxud tam statik səhifələr üçün hash əsaslı CSP istifadə edin. |
| 3.3 | Hədəf siyasət: `script-src 'nonce-{n}' 'strict-dynamic' https: 'unsafe-inline'; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'`. Burada `https:` və `'unsafe-inline'` köhnə brauzerlər üçün ehtiyat variantdır; nonce olduqda müasir brauzerlər onları nəzərə almır. |
| 3.4 | Marketinq piksellərini (Meta, TikTok, Yandex, Google Ads) yalnız razılıqdan sonra GTM vasitəsilə yükləyin. Payload artıq razılığı modelləşdirir (`marketingReady:false`). Lazımsız qalan mənbələri silin, xüsusilə `script-src`-dəki `https://www.google.com`. |
| 3.5 | `img-src … https:`-i açıq host siyahısı ilə əvəz edin. |
| 3.6 | Pozuntu hesabatlarını 1–2 həftə izləyin, sonra məcburi rejimə keçin. |

**Yoxlama:** SECURITY_REPORT.md §F-01-dəki lokal XSS reproduksiyası bloklanır və CSP Evaluator (csp-evaluator.withgoogle.com) yüksək ciddilikli problem göstərmir.

## Mərhələ 4 — Biznes məntiqinin təminatı (Mərhələ 0.3 ilə birlikdə)

| Tapıntı | Yoxlanılacaq və ya tətbiq ediləcək nəzarət |
|---|---|
| F-06 | Server qiyməti, endirimləri, qazanılan coin-ləri və cəmi yenidən hesablayır; klientin göndərdiyi dəyərləri nəzərə almır. |
| F-06 | Kupon/coin istifadəsi atomikdir (DB tranzaksiyası + sətir kilidi, yaxud unikal məhdudiyyət). Eyni vaxtda göndərilən təkrar sorğulardan yalnız biri uğurlu olur. |
| F-06 | Ödənilməmiş stok rezervlərinin (`paymentHoldMinutes: 60`) hesab və IP üzrə limitləri, həmçinin eyni vaxtda gözləyən sifarişlərə həddi var. Bu, inventarın tükəndirilməsinin qarşısını alır. |
| F-06 | İstifadə Şərtləri §5.2-də deyildiyi kimi, ləğv və ya qaytarmada coin-lər geri çıxılır. "İstifadədən sonra ləğv" ardıcıllığı üçün test əlavə edin. |

## İzləmə

| ID | Ciddilik | Hədəf tarix | Status |
|---|---|---|---|
| Mərhələ 0 | — (əhatə boşluğu) | +2 həftə | Başlanmayıb |
| F-01 | Aşağı | +6 həftə | Başlanmayıb |
| F-02 | Məlumat | +1 həftə | Başlanmayıb |
| F-03 | Məlumat | +1 həftə | Başlanmayıb |
| F-04 | Məlumat | +1 həftə | Başlanmayıb |
| F-05 | Məlumat | +3 həftə | Başlanmayıb |
| F-06 | Məlumat | Mərhələ 0.3 ilə | Başlanmayıb |

**Təkrar test:** Mərhələ 1–3-dən sonra başlıqların, security.txt-in və CSP-nin passiv yoxlanması 30 dəqiqədən az çəkir və xüsusi icazə tələb etmir. Mərhələ 4 maddələri icazəli layihə tələb edir.
