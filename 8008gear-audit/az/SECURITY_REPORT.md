# Təhlükəsizlik Qiymətləndirməsi Hesabatı — 8008gear.com

| Sahə | Dəyər |
|---|---|
| Hədəf | `https://8008gear.com/` (`/ru`, `/en` dil versiyaları daxil) |
| Qiymətləndirmə tarixi | 22.11.2026 |
| Qiymətləndirmə növü | **Yalnız passiv, müdaxiləsiz baxış** |
| İcazə vəziyyəti | **Yazılı icazə tapılmadı — aktiv test APARILMADI** |
| Mənbə kodu | Təqdim edilməyib |
| Hədəfə göndərilən sorğular | 8 HTTP GET (adi səhifə / fayl yükləmələri, brauzer User-Agent-i) |
| Hesabat versiyası | 1.0 |

> İngilis dilində orijinal: [../SECURITY_REPORT.md](../SECURITY_REPORT.md). Əlavədəki sübutlar (HTTP başlıqları, fayl məzmunları) dəyişdirilmədən orijinal formada saxlanılıb.

---

## 1. İcazə və Əhatə (Mərhələ 1)

### 1.1 Nə yoxlanıldı

| Element | Nəticə | Sübut |
|---|---|---|
| İş repozitoriyasında yazılı icazə / layihə məktubu | **Yoxdur.** Repozitoriyada yalnız GitHub profil `README.md` faylı var, 8008gear-dan heç bir bəhs yoxdur. | `git log`, fayl siyahısı, `grep -i "8008\|gear\|authoriz\|scope"` |
| Əhatə sənədi / iş qaydaları | **Yoxdur** | eyni |
| `/.well-known/security.txt` | Mövcuddur. `Contact`, `Expires`, `Preferred-Languages`, `Canonical` var. **`Policy:` sahəsi yoxdur**, yəni VDP, bug bounty və ya safe harbor dərc edilməyib. | Əlavə A.2 |
| İctimai bug bounty / VDP | Saytda tapılmadı və security.txt-də istinad yoxdur | — |
| İstifadə Şərtləri (`/en/terms-of-use`, son yenilənmə 24.10.2026) | 8-ci bölmə "Qadağan olunmuş hərəkətlər" bunları qadağan edir: *"Saytın işinə müdaxilə etmək və ya onun təhlükəsizlik sistemlərindən yan keçməyə cəhd etmək"* və *"avtomatlaşdırılmış alətlərdən (botlar, skriptlər) istifadə edərək məlumat toplamaq və ya sifariş vermək"* | Əlavə A.3 |

### 1.2 Qərar

8008gear.com-un aktiv təhlükəsizlik testinə **icazə yoxdur**:

- Sayt sahibindən yazılı icazə tapılmadı.
- Sahib heç bir açıqlama siyasəti və ya safe harbor dərc etməyib.
- Saytın İstifadə Şərtləri təhlükəsizlik nəzarətlərindən yan keçmə cəhdlərini və avtomatlaşdırılmış məlumat toplanmasını açıq şəkildə qadağan edir.

Buna görə, layihə tapşırığının tələbinə uyğun olaraq, qiymətləndirmə bunlarla məhdudlaşdı:

- **Passiv kəşfiyyat.** Yalnız adi ziyarətçinin brauzerinin aldığı məlumat: ana səhifə, standart crawler/tədqiqatçı faylları (security.txt, robots.txt, sitemap.xml), İstifadə Şərtləri səhifəsi və ana səhifənin özünün yüklədiyi üç JavaScript faylı.
- Payload, yol brute-force-u, parametr manipulyasiyası, autentifikasiya cəhdləri, skanerlər, fuzzing, hesab yaradılması, sifariş və ödəniş **olmadı**.
- `Disallow` edilmiş yollara (`/api/`, `/auth/`, `/dashboard` və s.) **sorğu göndərilmədi**.

Mərhələ 3 (Təhlükəsizlik Baxışı), Mərhələ 4 (Mənbə Kodu Baxışı) və Mərhələ 5 (Yoxlama) tamamlana bilmədi. Bölmə 5 hər kateqoriya üçün passiv məlumatların nə göstərdiyini və nəyin qiymətləndirilmədiyini bildirir.

---

## 2. Metodologiya

1. İcazə sənədləri üçün repozitoriyaya baxış.
2. security.txt və İstifadə Şərtlərinə baxış.
3. Ana səhifənin bir dəfə yüklənməsi, cavab başlıqlarının qeydə alınması.
4. `robots.txt` və `sitemap.xml`-in yüklənməsi.
5. Saxlanılmış HTML-in oflayn təhlili (inline React Server Component payload-ı, skript inventarı, üçüncü tərəf hostları, credential nümunələri üçün grep).
6. Ana səhifənin istinad etdiyi ~30 Next.js chunk-ından 3-nün yüklənməsi. Onlar `sourceMappingURL` və `SourceMap` başlıqları, API yolları və autentifikasiya/ödəniş göstəriciləri üçün yoxlanıldı.

Yükləmədən sonrakı bütün təhlil saxlanılmış nüsxələr üzərində oflayn aparıldı.

---

## 3. Passiv Kəşfiyyatın Nəticələri (Mərhələ 2)

### 3.1 Texnologiya stack-i

| Qat | Texnologiya | Sübut |
|---|---|---|
| CDN / WAF | Cloudflare (Network Error Logging aktivdir, e-poçt gizlətməsi) | `server: cloudflare`, `cf-ray`, `nel`, `/cdn-cgi/scripts/.../email-decode.min.js` |
| Reverse proxy | Caddy | `via: 1.1 Caddy` |
| Framework | Next.js, App Router, React Server Components, ISR/prerender | `x-nextjs-cache`, `x-nextjs-prerender`, `vary: rsc, next-router-state-tree…`, `/_next/static/chunks/app/(az)/…`, `self.__next_f.push` |
| i18n | `(az)`, `(ru)` route qrupları; az / ru / en dilləri | chunk yolları, sitemap `hreflang` |
| İdentifikasiya | CSP Google Identity Services-ə (Google ilə giriş) icazə verir; e-poçt təsdiqi axını mövcuddur | CSP `script-src https://accounts.google.com/gsi/client`; robots `Disallow: /verify-email` |
| Analitika / reklam | Google Tag Manager / GA, Google Ads / DoubleClick, Yandex Metrica, Meta Pixel, TikTok Pixel, Cloudflare Web Analytics | CSP allowlist |

Başlıqlarda və ya nümunə JS-də framework və ya server **versiya nömrələri** açıqlanmadı.

### 3.2 Təhlükəsizlik başlıqları (ana səhifə, `HTTP/2 200`)

| Başlıq | Dəyər (qısaldılmış) | Qiymətləndirmə |
|---|---|---|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | ✅ Yaxşı. Preload-a uyğun deyil (F-05). |
| `Content-Security-Policy` | `default-src 'self'; script-src 'self' 'unsafe-inline' <13 üçüncü tərəf mənbəyi>; object-src 'none'; base-uri 'self'; form-action 'self'; frame-ancestors 'none'; …` və ikinci siyasət `upgrade-insecure-requests` | ⚠️ Struktur güclüdür, amma `'unsafe-inline'` və geniş skript siyahısı onu zəiflədir (F-01) |
| `X-Frame-Options` | `DENY` | ✅ |
| `X-Content-Type-Options` | `nosniff` | ✅ |
| `Referrer-Policy` | `strict-origin-when-cross-origin` | ✅ |
| `Permissions-Policy` | camera, microphone, geolocation, payment, usb, sensorlar — hamısı `()` | ✅ |
| `Cross-Origin-Opener-Policy` | `same-origin-allow-popups` | ✅ Google giriş popup-ları üçün uyğundur |
| `Cross-Origin-Resource-Policy` | `same-origin` | ✅ |
| `Origin-Agent-Cluster` | `?1` | ✅ |
| `X-Permitted-Cross-Domain-Policies` | `none` | ✅ |
| `X-XSS-Protection` | `0` | ✅ Düzgün müasir ayar |
| `X-DNS-Prefetch-Control` | `off` | ✅ |
| `Set-Cookie` | anonim ana səhifədə yoxdur | ✅ Qiymətləndiriləcək bir şey yoxdur. Sessiya cookie bayraqları naməlum qalır. |

### 3.3 İctimai açıq konfiqurasiya

- **robots.txt** məhdud sahələri sadalayır: `/account`, `/cart`, `/dashboard`, `/search`, `/login`, `/verify-email`, `/unsubscribe`, `/api/`, `/auth/`, `/track/`, `/mail/` (F-02).
- **Inline RSC payload** ictimai mağaza ayarlarını ehtiva edir: `"paymentHoldMinutes":60`, `"points":{"enabled":true,"earnPerAzn":10}`, `"marketingReady":false` ilə cookie razılığı kateqoriyaları və çatdırılma müddətləri (F-06).
- **Credential nümunələri:** Ana səhifə HTML-ində və nümunə JS-də API açarı, şəxsi açar, bulud credential-ı və ya sirr tapılmadı. Axtarılan nümunələr: `sk_live_`, `AKIA…`, `AIza…`, PEM başlıqları, `api_key=`, `secret=`, `password=`. Analitika ölçmə ID-ləri də inline tapılmadı.

### 3.4 JavaScript və source map-lər

- `/_next/static/chunks/`-dan təxminən 30 hash-lənmiş chunk verilir. Onlardan 3-ü yoxlanıldı.
- **`sourceMappingURL` şərhləri** və **`SourceMap`/`X-SourceMap` başlıqları** müşahidə edilmədi. Source map-lər dərc edilməmiş görünür, lakin qalan chunk-lar üçün bu yoxlanılmayıb.
- Ana səhifədə və nümunə chunk-larda `/api/…` və ya `/auth/…` marşrut sətirləri görünmədi. API marşrutları çox güman ki, yüklənməmiş marşruta məxsus chunk-lardadır.

### 3.5 API sənədləri

İctimai API sənədləri tapılmadı və heç birinə istinad yoxdur. `/swagger`, `/openapi.json`, `/graphql` və s. yoxlanılmadı, çünki bu, əhatədən kənar olan yol kəşfi olardı.

### 3.6 Autentifikasiya arxitekturası (ictimai görünən qədər)

- CSP `script-src`, `connect-src` və `frame-src`-də Google Identity Services-ə ("Google ilə giriş" / One Tap) icazə verir.
- E-poçt təsdiqi addımı olan e-poçt əsaslı hesablar mövcuddur (`/verify-email`).
- Autentifikasiya tələb edən `/account` sahəsi və `/unsubscribe` axını var (çox güman ki, e-poçtdakı token əsaslı linklər).
- `/dashboard` yalnız əsas dildə göstərilib, `/ru` və ya `/en` variantları yoxdur. Bu, lokallaşdırılmamış back-office/admin sahəsinə işarə edir (nəticə çıxarmadır, yoxlanılmayıb).
- `/auth/` və `/api/` prefiksləri server tərəfi marşrut handler-lərinin olduğunu göstərir.

---

## 4. Tapıntılar

> **Vacib:** Heç bir istismar oluna bilən zəiflik təsdiqlənmədi. Aşağıdakı bütün tapıntılar ictimai verilən məzmundan çıxarılmış **gücləndirmə müşahidələridir**. Ciddilik çoxqatlı müdafiə dəyərini əks etdirir. CVSS balı yalnız əsaslandırıldıqda verilir; sübut edilmiş istismar yolu olmayan konfiqurasiya müşahidələri üçün CVSS N/A kimi qeyd olunub.

---

### F-01 — CSP `'unsafe-inline'` skriptlərə və geniş üçüncü tərəf skript siyahısına icazə verir

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration |
| **Ciddilik** | Aşağı |
| **CVSS 3.1** | N/A. Gücləndirmə boşluğu; injection nöqtəsi tapılmayıb. |
| **Təsirə məruz qalan komponent** | `Content-Security-Policy` cavab başlığı, bütün HTML səhifələr |
| **Status** | Müşahidə edilib (konfiqurasiya faktı). Təsiri ayrıca XSS xətasından asılıdır. |

**Texniki izah.**
`script-src` `'unsafe-inline'` ehtiva edir, nonce və ya hash yoxdur. Təcavüzkar nə vaxtsa HTML injection nöqtəsi tapsa (məsələn, məhsul rəylərində, axtarışın əks olunmasında və ya blog məzmununda), daxil edilmiş inline `<script>` icra olunar və CSP heç bir qoruma verməz. Ana səhifədə 51 inline `<script>` bloku və 0 `nonce=` atributu var.

Siyahıda həmçinin 13 üçüncü tərəf skript mənbəyi var, o cümlədən `https://www.google.com`, `https://www.googletagmanager.com`, `https://connect.facebook.net` və `https://mc.yandex.*`. Bu mənbələrin bəziləri ictimai sənədləşdirilmiş CSP bypass vasitələri (JSONP və ya script-gadget davranışı) olan endpoint-lərə ev sahibliyi edir. Bu, `'unsafe-inline'` silindikdən sonra belə ciddi siyasəti zəiflədər. Siyahıdakı hər mənbə həm də səhifədə tam skript icra hüququ olan təchizat zənciri asılılığıdır.

`img-src` bütün sxemi əhatə edən `https:` mənbəyini ehtiva edir. Bu, host siyahısını mənasız edir və daxil edilmiş məzmundan şəkil-beacon vasitəsilə məlumat çıxarılmasına imkan verir.

**Sübut.**
```
content-security-policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://www.youtube.com
  https://accounts.google.com/gsi/client https://www.googletagmanager.com https://mc.yandex.ru https://mc.yandex.com
  https://mc.yandex.az https://yastatic.net https://static.cloudflareinsights.com https://www.googleadservices.com
  https://googleads.g.doubleclick.net https://www.google.com https://connect.facebook.net https://analytics.tiktok.com; …
  img-src 'self' data: blob: https: …
```
Saxlanılmış ana səhifədə oflayn say: 51 inline `<script>` elementi, 0 `nonce=` atributu.

**Potensial təsir.** Bu nəzarət özü XSS yaratmır. O, bir müdafiə qatını aradan qaldırır, buna görə gələcək istənilən XSS dərhal istismar oluna bilər: qurbanın hesabında sessiya/əməliyyat sui-istifadəsi, səbət və ya sifariş manipulyasiyası, fişinq overlay-ləri.

**Lokal mühitdə təhlükəsiz reproduksiya.**
1. Lokal Next.js tətbiqi yaradın və eyni CSP başlığı ilə işə salın (Əlavə A.1-dən kopyalayın).
2. Sorğu parametrini təhlükəli şəkildə göstərən səhifə əlavə edin: `<div dangerouslySetInnerHTML={{__html: searchParams.q}} />`.
3. `http://localhost:3000/?q=<img src=x onerror=alert(document.domain)>` ünvanına daxil olun. Handler icra olunur, çünki `'unsafe-inline'` inline event handler-lərə icazə verir.
4. `'unsafe-inline'`-ı `'nonce-{random}' 'strict-dynamic'` ilə əvəz edin və təkrarlayın. Payload bloklanır və DevTools-da CSP pozuntusu göstərilir.

**Düzəliş.**
- Nonce əsaslı ciddi CSP-yə keçin: `script-src 'nonce-{hər-sorğu}' 'strict-dynamic' https: 'unsafe-inline'`. Burada `https:` və `'unsafe-inline'` yalnız köhnə brauzerlər üçün ehtiyat variantdır və nonce olduqda nəzərə alınmır. Next.js middleware vasitəsilə nonce-ları dəstəkləyir (`headers().get('x-nonce')`); bu, təsirə məruz qalan səhifələri dinamik edir, ona görə hazırda istifadə olunan ISR keşləməsinə təsirini nəzərə alın.
- Alternativ olaraq, statik/prerender səhifələr üçün hash əsaslı CSP istifadə edin.
- Analitika/reklam teqlərini razılıqdan sonra tək GTM konteyneri vasitəsilə yükləyin. Lazım olmayan mənbələri silin (`script-src`-də `www.google.com` ən risklisidir).
- `img-src … https:`-i açıq host siyahısı ilə əvəz edin.
- Pozuntuları toplamaq üçün CSP-yə `report-to` / `report-uri` əlavə edin; məcburi etməzdən əvvəl `Content-Security-Policy-Report-Only` ilə başlayın.

---

### F-02 — robots.txt həssas tətbiq yollarını sadalayır

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration (məlumat açıqlanması) |
| **Ciddilik** | Məlumat |
| **CVSS 3.1** | N/A |
| **Təsirə məruz qalan komponent** | `/robots.txt` |

**İzah.** robots.txt tövsiyə xarakterlidir və ictimaidir. O, `/dashboard` (çox güman ki, back-office), `/api/`, `/auth/`, `/track/` və `/mail/` yollarını açıqlayır. Bu, geniş yayılmış təcrübədir və zəiflik deyil. Lakin təcavüzkara yüksək dəyərli endpoint-lərin hazır xəritəsini verir, ona görə bu yolların təhlükəsizliyi tamamilə server tərəfi autentifikasiya və avtorizasiyaya əsaslanmalıdır.

**Sübut.** Əlavə A.4.

**Təsir.** Yalnız kəşfiyyata kömək.

**Lokal mühitdə təhlükəsiz reproduksiya.** Tətbiq olunmur (dizayn üzrə məlumat açıqlanması).

**Düzəliş.** SEO üçün lazımdırsa, qeydləri saxlayın. İndekslənməməli olan səhifələr üçün `X-Robots-Tag: noindex` və ya `<meta name="robots" content="noindex">` üstünlük verin, `/dashboard`-u robots.txt-dən çıxarmağı nəzərdən keçirin. `/dashboard` və `/api/*` server tərəfi rol yoxlamasını hər marşrut handler-ində və ya server action-da tətbiq etməlidir, yalnız `middleware.ts`-də yox. `/dashboard` qarşısında IP allowlist və ya Cloudflare Access nəzərdən keçirin.

---

### F-03 — Cavab başlıqları vasitəsilə infrastrukturun tanınması

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration |
| **Ciddilik** | Məlumat |
| **CVSS 3.1** | N/A |
| **Təsirə məruz qalan komponent** | Bütün cavablar |

**İzah.** `via: 1.1 Caddy` mənbə reverse proxy-ni açıqlayır. `x-nextjs-cache`, `x-nextjs-prerender` və `x-nextjs-stale-time` Next.js-i və onun keşləmə vəziyyətini açıqlayır. Versiya nömrələri açıqlanmır, bu da təcavüzkar üçün dəyəri məhdudlaşdırır.

**Sübut.** Əlavə A.1.

**Təsir.** Kiçik. Təcavüzkarın araşdırmasını Caddy və Next.js zəifliklərinə daraldır, məsələn, CVE-2025-29927 kimi Next.js middleware avtorizasiya bypass advisory-ləri.

**Lokal mühitdə təhlükəsiz reproduksiya.** Lokal Caddy + Next.js stack-inə qarşı `curl -sI http://localhost:<port>/` eyni başlıqları göstərir.

**Düzəliş.** Caddyfile-da `header -Via` (və ya `reverse_proxy` daxilində `header_down -Via`) əlavə edin, `x-nextjs-*` başlıqlarını Caddy-də və ya Cloudflare Transform Rule ilə silin. Daha vacibi, Next.js-i yamaqlı saxlayın. Avtorizasiya üçün yeganə qat kimi `middleware.ts`-ə etibar etməyin; CVE-2025-29927-dən təsirlənən Next.js versiyası istifadə olunursa, kənarda `x-middleware-subrequest` sorğu başlığını bloklayın. **İstifadə olunan Next.js versiyası müəyyən edilməyib.**

---

### F-04 — Dərc olunmuş zəiflik açıqlama siyasəti yoxdur

| | |
|---|---|
| **OWASP** | N/A (təhlükəsizlik prosesi) |
| **Ciddilik** | Məlumat |
| **CVSS 3.1** | N/A |
| **Təsirə məruz qalan komponent** | `/.well-known/security.txt` |

**İzah.** security.txt RFC 9116-ya uyğundur (tələb olunan `Contact` və `Expires` mövcuddur). Tövsiyə olunan `Policy:` sahəsi yoxdur, buna görə tədqiqatçıların əhatə, qaydalar və ya safe harbor barədə məlumatı yoxdur. İstifadə Şərtləri də təhlükəsizlik testini tamamilə qadağan edir. Nəticədə problem tapan tədqiqatçılar hüquqi qeyri-müəyyənliklə üzləşir və bu, bildirişdən çəkindirir. Əlaqə ünvanı istehlakçı webmail qutusudur və `Encryption:` açarı təklif olunmur.

**Sübut.** Əlavə A.2.

**Düzəliş.** Qısa VDP səhifəsi (əhatə, safe harbor mətni, gözlənilən cavab müddəti) dərc edin və onu `Policy:` vasitəsilə bağlayın. Şirkət domenində rol ünvanı istifadə edin (məsələn, `security@8008gear.com`). İstəyə görə `Encryption:` və `Acknowledgments:` əlavə edin. VDP çərçivəsində aparılan vicdanlı tədqiqat üçün İstifadə Şərtləri §8-ə istisna əlavə etməyi nəzərdən keçirin.

---

### F-05 — HSTS preload-a uyğun deyil

| | |
|---|---|
| **OWASP** | A05:2021 – Security Misconfiguration |
| **Ciddilik** | Məlumat |
| **CVSS 3.1** | N/A |
| **Təsirə məruz qalan komponent** | `Strict-Transport-Security` başlığı |

**İzah.** Cari başlıq (`max-age=31536000; includeSubDomains`) yaxşıdır. `preload` və HSTS preload siyahısına göndəriş olmadan istifadəçinin sadə HTTP üzərindən **ilk** ziyarəti (məsələn, `8008gear.com` yazdıqdan sonra) HSTS öyrənilməmişdən əvvəl təhlükəli şəbəkədə ələ keçirilə bilər. 80-ci portun HTTPS-ə yönləndirib-yönləndirmədiyi test edilməyib.

**Düzəliş.** Bütün subdomenlərin HTTPS xidmət etdiyini təsdiqlədikdən sonra `max-age=63072000; includeSubDomains; preload` təyin edin və hstspreload.org-a göndərin.

---

### F-06 — Biznes qaydalarının konfiqurasiyası klient payload-ında açıqdır (müşahidə)

| | |
|---|---|
| **OWASP** | A04:2021 – Insecure Design (yalnız klient tərəfində tətbiq edilərsə aktualdır) |
| **Ciddilik** | Məlumat |
| **CVSS 3.1** | N/A |
| **Təsirə məruz qalan komponent** | Bütün səhifələrdəki inline React Server Component payload-ı |

**İzah.** Klient payload-ı `"paymentHoldMinutes":60` (sifariş və ya stok rezervi müddəti) və `"points":{"enabled":true,"earnPerAzn":10}` (loyallıq "8008 Coin" qazanma dərəcəsi) dəyərlərini açıqlayır. Bu dəyərlər sirr deyil və müştərilərə göstərilməsi məqbuldur. Onların mövcudluğu icazəli layihə çərçivəsində baxış tələb edən **biznes məntiqi sahələrini** göstərir:

- Stok rezervləri: kütləvi ödənilməmiş rezervlər vasitəsilə inventarın tükəndirilməsi.
- Coin qazanma və istifadə: race condition-lar, ikiqat istifadə, sonradan ləğv edilən sifarişlərdən qazanma.
- Birdəfəlik kuponlar: təkrar və ya paralel istifadə.

İstifadə Şərtləri §5 bu qaydaları təsvir edir, o cümlədən ləğvlərdə coin-lərin geri çıxılmasını və kuponların birdəfəlik olmasını.

**Sübut.**
```
"sales":{"recentlyViewed":{"enabled":true},"paymentHoldMinutes":60,…},"points":{"enabled":true,"earnPerAzn":10}
```

**Təsir.** Özü heç bir təsir yaratmır. Risk yalnız server klient tərəfi dəyərlərə etibar edərsə mövcuddur. **Bu test edilməyib.**

**Lokal mühitdə təhlükəsiz reproduksiya.** Tətbiqin lokal surətində dəyişdirilmiş `points` və ya qiymət sahəsi olan sifariş yaratma sorğusu göndərin və serverin bütün dəyərləri yenidən hesabladığını təsdiqləyin. N sayda paralel kupon istifadəsi sorğusu göndərin və yalnız birinin uğurlu olduğunu təsdiqləyin (verilənlər bazası unikal məhdudiyyəti və ya sətir kilidi).

**Düzəliş.** Coin qazanılması, kuponun etibarlılığı, qiymətlər, cəmlər və rezerv müddəti server tərəfində hesablanmalı və tətbiq edilməlidir. Kupon/coin istifadəsi atomik olmalıdır (`SELECT … FOR UPDATE` ilə tranzaksiya və ya `(coupon_id, used)` üzərində unikal məhdudiyyət). Ödənilməmiş rezervlər üçün istifadəçi və IP üzrə sürət limitləri lazımdır.

---

## 5. Kateqoriyalar üzrə əhatə (Mərhələ 3)

| # | Kateqoriya | Passiv müşahidə | Status |
|---|---|---|---|
| 1 | Broken Access Control | `/dashboard`, `/account`, `/api/`, `/auth/` mövcuddur (robots.txt). CSP `frame-ancestors 'none'` + XFO DENY clickjacking-in qarşısını alır. | **Qiymətləndirilməyib.** İcazə və ya mənbə kodu tələb olunur. |
| 2 | Autentifikasiya zəiflikləri | Google Identity Services + e-poçt təsdiqi axını. | **Qiymətləndirilməyib** |
| 3 | Sessiya idarəetməsi | Anonim səhifələrdə cookie təyin edilmir. Sessiya cookie bayraqları (`HttpOnly`, `Secure`, `SameSite`) naməlumdur. | **Qiymətləndirilməyib** |
| 4 | SQL Injection göstəriciləri | Passiv olaraq heç nə müşahidə edilmir. | **Qiymətləndirilməyib.** Giriş testi aparılmayıb. |
| 5 | Cross-Site Scripting göstəriciləri | Yüklənən səhifələrdə əks olunan giriş müşahidə edilmədi. CSP inline skriptə icazə verir (F-01). | **Qismən:** yalnız konfiqurasiya |
| 6 | CSRF qoruması | CSP `form-action 'self'` daxil edilmiş məzmundan form göndərişlərini məhdudlaşdırır. CSRF token-ləri / SameSite / Origin yoxlamaları naməlumdur. Next.js Server Actions standart olaraq Origin/Host müqayisəsi aparır (versiyadan asılıdır). | **Qiymətləndirilməyib** |
| 7 | SSRF göstəriciləri | URL yükləyən funksiyalar müşahidə edilmədi. | **Qiymətləndirilməyib** |
| 8 | IDOR göstəriciləri | `/account`, `/track/` (çox güman ki, sifariş izləmə) namizəd sahələrdir. | **Qiymətləndirilməyib** |
| 9 | Security misconfiguration | Güclü başlıq dəsti. F-01, F-03, F-05. | **Qiymətləndirilib (passiv)** |
| 10 | Həssas məlumatın açıqlanması | Nümunə fayllarda sirr və ya source map yoxdur. F-02, F-06. | **Qiymətləndirilib (passiv, nümunə üzrə)** |
| 11 | Təhlükəsiz olmayan API dizaynı | İctimai API sənədləri yoxdur. `/api/` mövcuddur. | **Qiymətləndirilməyib** |
| 12 | Biznes məntiqi | Loyallıq coin-ləri, birdəfəlik kuponlar, 60 dəqiqəlik ödəniş rezervi (F-06). | **Qiymətləndirilməyib** |
| 13 | Fayl yükləmə təhlükəsizliyi | İctimai olaraq yükləmə funksiyası müşahidə edilmədi. Rəylər şəkillərə icazə verə bilər (naməlum). | **Qiymətləndirilməyib** |
| 14 | Ödəniş prosesinin təhlükəsizliyi | İstifadə Şərtləri: "Ödəniş kartı məlumatları Saytda saxlanılmır". `Permissions-Policy: payment=()`. Ödəniş provayderi naməlumdur. | **Qiymətləndirilməyib.** Sifariş verilməyib. |

## 6. Mənbə Kodu Baxışı (Mərhələ 4)

**Aparılmayıb.** 8008gear.com üçün mənbə kodu təqdim edilməyib. Sahib repozitoriyanı təqdim edərsə, prioritet baxış sahələri:

1. `/api` və `/auth` altındakı hər `app/**/route.ts` və Server Action: autentifikasiya və **obyekt səviyyəli** avtorizasiya.
2. Middleware-dən kənar `/dashboard` rol tətbiqi.
3. Sifariş, kupon və coin tranzaksiyaları (atomiklik və server tərəfi qiymətləndirmə).
4. Ödəniş provayderinin callback/webhook imzasının yoxlanması və idempotentlik.
5. E-poçt təsdiqi və abunəlikdən çıxma token-lərinin entropiyası və müddəti.
6. Google ID token yoxlanması (`aud`, `iss`, `exp`, `email_verified`).
7. Rəylərin və blog məzmununun göstərilməsi (`dangerouslySetInnerHTML`, Markdown təmizlənməsi).
8. `npm audit` / lockfile baxışı, Next.js versiyası.
9. Sirlərin idarə olunması (`.env`, `NEXT_PUBLIC_*` sızması).

## 7. Yoxlama (Mərhələ 5)

Canlı saytda heç bir yoxlama aparılmayıb. Bölmə 4-dəki lokal reproduksiya addımları yalnız öz serverinizdə qurulan test tətbiqlərindən istifadə edir.

## 8. Məhdudiyyətlər

- 8 resursun passiv, bir anlıq baxışı. Nəticələr autentifikasiya tələb edən sahələri, digər marşrutları və ya sonrakı yeniləmələri əks etdirməyə bilər.
- ~30 JS chunk-ından yalnız 3-ü yoxlanılıb, buna görə source map və sirr yoxlamaları nümunəyə əsaslanır.
- Sübutun olmaması yoxluğun sübutu deyil. Saytın tətbiq səviyyəli təhlükəsizliyi (giriş nəzarəti, injection, biznes məntiqi, ödənişlər) **qiymətləndirilməmiş qalır**.

---

## Əlavə A — Sübutlar

Sübutlar dəyişdirilmədən orijinal ingilis dilli hesabatın Əlavə A bölməsindədir: [../SECURITY_REPORT.md#appendix-a--evidence](../SECURITY_REPORT.md#appendix-a--evidence).

- **A.1** Ana səhifənin cavab başlıqları (22.11.2026 11:42:45 GMT)
- **A.2** `/.well-known/security.txt`
- **A.3** İstifadə Şərtləri §8 (çıxarış)
- **A.4** `/robots.txt`
- **A.5** Sorğu jurnalı (8 GET sorğusu, hamısı `200`)
