# Əlavə B — Klient Tərəfi (Public JavaScript) Təhlili

| Sahə | Dəyər |
|---|---|
| Hədəf | `https://8008gear.com/` |
| Tarix | 22.11.2026 |
| Metod | **Yalnız passiv.** Saytın ictimai verdiyi öz statik JavaScript fayllarını endirib təhlil etdim (hər brauzerin adi ziyarətdə yüklədiyi fayllar). `/api/`, `/auth/`, `/admin/` və ya hər hansı vəziyyət dəyişən endpoint-ə sorğu göndərilmədi. Payload yoxdur, autentifikasiya cəhdi yoxdur. |
| Məlumatın həcmi | az / ru / en ana səhifələrində və public contact, account, terms səhifələrində istinad olunan 43 fərqli JS chunk (~1.1 MB). |

Bu əlavə SECURITY_REPORT.md §3.4-dəki passiv kəşfiyyatı genişləndirir. Məqsəd tətbiqin arxitekturasını xəritələmək və gələcək icazəli test üçün sahələri **istismar etmək yox, müəyyən etməkdir**.

> **Burada heç nə təsdiqlənmiş zəiflik deyil.** Bir neçə tapıntı *müsbət* təhlükəsizlik nəzarətidir. Aşağıda təsvir olunan hər davranışın server tərəfində tətbiqi klient kodundan **nəticə çıxarılıb və test edilməyib**, çünki aktiv testə icazə yoxdur.

---

## B.1 Source map-lər və sirlər

| Yoxlama | Nəticə |
|---|---|
| 43 chunk-ın hər hansında `sourceMappingURL` şərhi | **Yoxdur** ✅ |
| Verilən `.map` faylları (nümunə yoxlama) | **404** ✅ |
| Sərt yazılmış sirlər (`sk_live_`, `AKIA…`, `AIza…`, JWT, PEM, `ya29.`) | **Tapılmadı** ✅ |
| JS-ə yerləşdirilmiş analitika/pixel ID-ləri | Uyğunluq yoxdur |
| Google OAuth client ID | `457063905071-…apps.googleusercontent.com` — **dizayn üzrə publicdir** (OAuth client ID sirr deyil). Tapıntı deyil. |

Nümunə bundle-larda klient tərəfi sirr açıqlanması aşkar edilmədi.

## B.2 Müşahidə olunan arxitektura

- **Backend API** daxili xidmətdir. SSR qatı `process.env.SSR_API_URL || process.env.API_PROXY_TARGET || http://127.0.0.1:4000`-a proxy edir. Loopback ünvanı yalnız build zamanı ehtiyat sətirdir; xaricdən əlçatan endpoint **deyil** və bundle-da olması zəiflik deyil.
- **Caddy** brauzerə baxan API yollarını (`/auth`, `/cart`, `/orders`, `/reviews`, `/admin`, `/points`, `/track`, `/csrf-token`, `/health`) həmin daxili xidmətə reverse-proxy edir; bu, klient router-indəki yol-allowlist regex-indən görünür.

## B.3 Autentifikasiya və sessiya modeli (nəticə çıxarılmış)

| Müşahidə | Sübut | Qiymətləndirmə |
|---|---|---|
| Cookie əsaslı sessiyalar | 22 fetch `credentials:"include"` istifadə edir; `Authorization: Bearer` **yoxdur**, `localStorage`/`sessionStorage`-də auth token **yoxdur** (yalnız `8008-visit` analitika bayrağı) | ✅ HttpOnly sessiya cookie-ləri ilə uyğundur. Cookie bayraqlarının özü müşahidə edilə bilmədi (anonim səhifələrdə cookie təyin edilmir). |
| CSRF qoruması mövcuddur | Klient `/csrf-token` endpoint-ini çağırır (`credentials:"include"`, `cache:"no-store"`), `csrfToken` saxlayır və vəziyyət dəyişən sorğularda `x-csrf-token` göndərir (header 8 dəfə istinad olunub) | ✅ Double-submit / header-token CSRF nümunəsi. Server tərəfi yoxlama test edilməyib. |
| Açıq-yönləndirmə qoruması | URL validasiya funksiyası nəzarət simvollarını rədd edir və `new URL(next, base).origin`-i sayt origin-i ilə müqayisə edir, baza kimi `http://8008.invalid` istifadə edir | ✅ Giriş sonrası yönləndirmə hədəflərinin klient tərəfində yoxlandığını göstərir. Server tərəfi ekvivalenti test edilməyib. |
| Google ilə giriş | `/auth/google`; YouTube tapşırığı yoxlama üçün serverə OAuth `accessToken` göndərir | Standartdır; server tərəfi token yoxlaması test edilməyib. |

## B.4 API səthinin xəritəsi (icazəli test əhatəsi üçün)

Klient kodundan çıxarılıb. **Endpoint-i sadalamaq onu test etmək deyil.**

**Auth / hesab:** `/auth/login`, `/auth/register`, `/auth/google`, `/auth/logout`, `/auth/logout-all`, `/auth/me`, `/auth/me/delete`, `/auth/me/export`, `/auth/me/mail-preference`, `/auth/password/{forgot,reset,check,change}`, `/auth/verification/{resend,resend-by-email}`, `/csrf-token`

**Kataloq:** `/catalog/{mega-menu,brands,announcements,popular-products}`, `/products`, `/catalog/categories/{slug}/products/{slug}`, `/catalog/pages/{n}`

**Səbət / sifariş:** `/cart/items`, `/cart/items/{id}`, `/cart/quote`, `/orders/checkout`, `/orders/mine`, `/orders/mine/{order_number}`, `/orders/mine/{order_number}/cancel`, `/orders/points`

**Loyallıq ("8008 Coin"):** `/points/rewards`, `/points/rewards/{id}/redeem`, `/points/tasks`, `/points/tasks/{id}/{social,youtube/verify,watch/start,watch/beat,watch/complete}`, `/points/coupons/mine`, `/points/coupons/seen`

**Yükləmələr:** `/admin/upload`, `/admin/upload-media`, `/reviews/upload-media`, `/uploads/…`

**Telemetriya:** `/track/{visit,vitals,search-pick}`

## B.5 İcazəli testə dəyən müşahidələr

### B.5.1 Sifariş endpoint-ləri yolda istifadəçiyə scope edilib (müsbət)
`/orders/mine` və `/orders/mine/{order_number}` xam qlobal sifariş ID-si yerinə `mine` seqmenti istifadə edir. Bu nümunə serverin sifarişləri klientin göndərdiyi ID-yə etibar etmək yerinə autentifikasiya olunmuş sessiyaya görə həll etdiyini göstərir — IDOR-a qarşı düzgün dizayn. **Serverin həqiqətən sahibliyi tətbiq edib-etmədiyi (və `{order_number}` dəyərlərinin təxmin edilə bilməz olub-olmadığı) test edilməyib** və icazəli testdə ilk maddə olmalıdır.

### B.5.2 Loyallıq "izlə və qazan" axınında sui-istifadəyə qarşı dizayn var (müsbət, tətbiqi yoxla)
Video izləyib coin qazanmaq belə işləyir: `watch/start` → server `session` token qaytarır → dövri `watch/beat` POST-ları `{session, t: cari oynatma vaxtı}` daşıyır → `watch/complete` `{session}` daşıyır; server `watched` sayğacını qaytarır. Server session-u verib izlədiyi üçün sadə "sadəcə complete çağır" sui-istifadəsi çətin uğur qazanar. **İcazəli test serverin minimal keçən vaxtı, real beat tezliyini və tapşırıq/istifadəçi başına bir mükafatı tətbiq etdiyini, `youtube/verify` və `/social`-ın real hərəkət olmadan təmin edilə bilməyəcəyini təsdiqləməlidir.**

### B.5.3 Sifariş server tərəfi qiymətləndirmə (quote) istifadə edir (müsbət)
`/cart/quote` və `/orders/checkout` (həmçinin `/orders/points`) cəmlərin və bal təsirlərinin klient dəyərlərinə etibar etmək yerinə quote addımı ilə server tərəfində hesablandığını göstərir. **İcazəli testdə təsdiqləyin** ki, yekun qiymət, endirimlər, kuponun etibarlılığı və coin-lər sifariş yaradılarkən server tərəfində yenidən hesablanır və klient girişi ilə dəyişdirilə bilməz.

### B.5.4 Fayl yükləmə — klient MIME məhdudlaşdırır, server yenidən yoxlamalıdır (F-07)
Rəy media yükləmələri fayl seçicisini **yalnız klientdə** `image/avif`, `image/jpeg`, `image/png`, `image/webp` ilə məhdudlaşdırır. `/admin/upload`, `/admin/upload-media` və `/reviews/upload-media` hamısı `x-csrf-token` header-i ilə multipart gövdə POST edir. Klient tərəfi `accept` filtrləri asanlıqla keçilir. Server müstəqil olaraq məzmun tipini, ölçünü tətbiq etməli, şəkilləri yenidən kodlaşdırmalı/təmizləməli, yükləmələri tətbiq origin-indən kənarda və ya icra icazəsi olmadan saxlamalı və autentifikasiya/avtorizasiya tətbiq etməlidir (xüsusilə `/admin/*` yollarında). **Server davranışı test edilməyib.**

## B.6 Qiymətləndirməyə ümumi təsir

Dərin passiv baxış **tətbiqin dizaynına inamı artırdı**: artıq sənədləşdirilmiş güclü HTTP-başlıq duruşuna CSRF müdafiəsi, token-saxlamasız cookie auth, yönləndirmə validasiyası, istifadəçiyə scope edilmiş sifariş girişi və sui-istifadəyə qarşı loyallıq axını əlavə etdi. Yeni istismar oluna bilən zəiflik **tapmadı**. Həmçinin aktiv test tələb edən kateqoriyaları (əsas hesabatın §5) **təmizləyə bilməz** — yalnız icazə və ya mənbə kodu verildikdə hədəf siyahısını dəqiqləşdirir.

---

## B.7 Yeni reyestr qeydi

### F-07 — Fayl yükləmə klient tərəfi MIME filtrinə əsaslanır; admin upload yolları klient bundle-ında açıqdır

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration / A04:2021 – Insecure Design |
| **Ciddilik** | Məlumat |
| **CVSS 3.1** | N/A (server tərəfi validasiya test edilməyib) |
| **Təsirə məruz qalan komponent** | `/admin/upload`, `/admin/upload-media`, `/reviews/upload-media`; klient yükləmə komponentləri |
| **Sübut** | Klient `accept` siyahısı 4 şəkil tipi ilə məhdud; endpoint yolları public JS-də sətir kimi mövcud; CSRF header göndərilir |
| **Status** | Müşahidə edilib (klient tərəfi); server tətbiqi test edilməyib |
| **Düzəliş** | Server tərəfində məzmun sniffing (magic bytes) ilə allow-list tətbiq edin, ölçünü məhdudlaşdırın, şəkilləri yenidən kodlaşdırın, metadata silin, saxlanılan fayl adlarını təsadüfi edin, icra olunmayan yerdən/ayrı origin-dən verin və `/admin/*`-da autentifikasiya + rol avtorizasiyası tələb edin. `/admin/*` handler-lərinin admin olmayan sessiyaları rədd etdiyini təsdiqləyin. |
