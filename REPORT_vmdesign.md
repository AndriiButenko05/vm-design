# Звіт для резюме: сайт VM Design

Перевірено 15.10.2026. Код не змінювався.

**Джерела:**
- репозиторій на коміті `c52068b` (гілка `main`, збігається з `origin/main`);
- git-історія;
- свіжа збірка `npm run build`;
- перевірки живого сайту https://vmdesignproject.com через `curl` і Lighthouse.

**Позначки:**
- ✅ підтверджено;
- ⚠️ інше значення або підтверджено частково;
- ❌ не знайдено.

---

## 1. Цифри з резюме

| Твердження | Статус | Що насправді | Як перевірено |
|---|---|---|---|
| 22 проєкти в колекціях | ✅ | **22** проєкти: 9 житлових, 7 комерційних, 6 виставкових. Одна колекція `projects` (glob-loader), тексти іншими мовами — у словниках `src/i18n/<мова>.ts` | `ls src/content/projects/en/*.md \| wc -l` → 22; `grep -h "^type:" … \| uniq -c` |
| 5 локалей | ✅ | `en` (основна, без префікса), `fr`, `it`, `ru`, `uk` | `astro.config.mjs` → `i18n.locales` |
| ~190 згенерованих сторінок | ⚠️ | **216 HTML-сторінок**, з них **165 індексованих** (усі в `sitemap-0.xml`) і 51 закрита від індексації: 45 переглядачів креслень `/drawings/…`, 5 сторінок 404, 1 сторінка-редирект. Розподіл: 44 англійською + по 43 для `fr/it/ru/uk`. Astro пише в лозі «43 page(s) built» — це базові маршрути до мовних копій | `find dist -name "*.html" \| wc -l` → 216; `grep -o "<loc>" dist/sitemap-0.xml \| wc -l` → 165; `grep -rl 'content="noindex' dist` → 51 |
| ~5 000 варіантів зображень AVIF/WebP | ⚠️ | **4 552**: 1 990 AVIF + 2 562 WebP у `dist/_astro` | `find dist/_astro -iname "*.avif" -o -iname "*.webp" \| wc -l` |
| Lighthouse 100 у всіх категоріях, LCP 1.7 s / 0.4 s, CLS 0 | ⚠️ | Збережених звітів у репозиторії немає. Мої прогони Lighthouse 12.8.2 на головній 15.10.2026: **desktop** — 100 / 100 / 100 / 100, LCP 0.5 s, CLS 0. **Mobile**, 3 прогони — Performance 96–98, Accessibility / Best Practices / SEO 100, LCP 1.8–2.6 s, CLS 0 | `npx lighthouse@12 https://vmdesignproject.com/` (mobile ×3, `--preset=desktop` ×1); пошук `*lighthouse*` у репо — 0 |
| JS галереї 289 KB → 65 KB (−77%) без React | ✅ приблизно | Зараз файл галереї `dist/_astro/circular-gallery.*.js` займає **65 291 B** (gzip 18 864 B). Стару React-версію я **відтворив**: `CircularGallery.tsx` з коміту перед `3543697`, React 19.3.0 + `react-dom/client` + ogl 1.0.11, зібрано `esbuild --minify`. Вийшло **291 512 B** (gzip 88 648 B), тобто **−77,6%**. React прибрано в коміті `3543697` від 25.09.2026 (файл перейменовано на `src/scripts/circular-gallery.ts`, `@astrojs/react` видалено з `package.json`). Точне число 289 KB з оригінальної збірки не збереглося | `git show 3543697^:package.json`; `git log -S'@astrojs/react' -- package.json`; esbuild-збірка; `wc -c` |
| SVG-карти регіонів з GeoJSON скриптом, без бібліотек карт | ✅ | `scripts/build-map.mjs` завантажує GeoJSON (Natural Earth, регіони Франції, Італії, Польщі, України), проєктує власним Меркатором і пише `src/data/map.json` — 4 види мапи: `riviera`, `france`, `italy`, `east`. Імпорти лише `node:fs` і `node:path`. У залежностях бібліотек карт немає: `@astrojs/sitemap`, `astro`, `ogl`, `sharp` | `grep "^import" scripts/build-map.mjs`; `package.json`; `grep leaflet\|mapbox\|d3-geo package-lock.json` → 0 |
| Python-пайплайн редагування PDF-креслень клієнта | ✅ | `scripts/redact-drawings.py` (pypdfium2 + Pillow): растеризує сторінки PDF, зафарбовує в титульних блоках клітинки `CLIENT/CLIENTE/ADRESSE/ADRESS/INDIRIZZO`, віддає зображення шириною 1500 px. Результат: **199 аркушів для 9 проєктів** у `src/assets/drawings` плюс маніфест `src/data/drawings.json`. Самі PDF у збірку не потрапляють. Метод описано в `scripts/redact-drawings.mjs.md` | читання файлу; `find src/assets/drawings -type f \| wc -l` → 199 |
| Деплой на Cloudflare Workers, домен і DNS | ✅ частково | **Код:** `wrangler.jsonc` — Workers static assets, `custom_domain` для vmdesignproject.com, `workers_dev: false`, `preview_urls: false`, `not_found_handling: 404-page`; `.github/workflows/deploy.yml` — `npm ci` → `npm run build` → `cloudflare/wrangler-action@v3`. **Коміти:** перехід з Pages на Workers — `83315fe` (19.09), домен — `a67318a` (06.10). **Живий сайт:** http→https і www→без www віддають 301, DNS вказує на Cloudflare, DNSSEC підтверджено (AD=true). Записи DNS і правило редиректу www налаштовані в панелі Cloudflare, у репозиторії їх немає, лише коментар у `wrangler.jsonc` | файли; `curl -w "%{http_code}"`; `dns.google/resolve` |

---

## 2. Git-історія

- **Період:** 19.09.2026 – 12.10.2026, коміти є за 13 днів.
- **Коміти:** 42, автор у всіх — Andrii Butenko. У 6 комітах є трейлер `Co-Authored-By: Claude`.
- **Перший коміт** `73e1604` уже містить 474 файли й +21 992 рядки. Історії до 19.09.2026 в git немає.
- **Обсяг змін:** +37 715 / −13 687 рядків тексту; 2 574 змін файлів у сумі по комітах; 1 493 різні шляхи; 1 981 зміна бінарних файлів, переважно фото.
- **Гілки:** лише `main`. Незакомічених змін і невідправлених комітів немає.

Перевірено командами: `git rev-list --count HEAD`, `git shortlog -sne`, `git log --shortstat`, `git log --numstat`, `git status`, `git branch -a`, `git log origin/main..HEAD`.

### Етапи

| Дата | Що зроблено | Коміти |
|---|---|---|
| 19.09 | Перший коміт сайту. Лок-файл під npm 10, збірка в GitHub Actions з кешем зображень, перехід з Cloudflare Pages на Workers | `73e1604` … `83315fe` |
| 23.09 | Сторінка «Послуги», новий Hero, шрифти | `84a00c8`, `88d1c6a` |
| 24.09 | Галерея-карусель проєкту, блок «Процес», переглядач креслень `/drawings/[project]` | `de0cacb`, `1913cb9` |
| 25.09 | Галерею переписано без React; мапа на сторінці проєктів; до/після | `3543697`, `5ea2aab`, `d859344` |
| 28.09 | Порядок фото за кімнатами (`src/lib/rooms.ts`) | `3987644` |
| 30.09 | SEO і переклади FR/IT/RU/UK (+5 798 рядків у 65 файлах): словники, переклад alt, `src/lib/seo.ts`, `robots.txt`. Оптимізація швидкодії (4 коміти). Перебудова сторінки проєктів: фільтри, сітка | `1654cbb`, `6ad6cc0` … `5e13144`, `32f2ca9` |
| 06.10 | Оновлені фото, домен vmdesignproject.com | `a67318a` |
| 07.10 | Сторінки Legal і Privacy; тимчасові сторінки з варіантами шапки (потім видалені); посилання на Google Business Profile в JSON-LD | `46bb83a`, `b485e1b`, `9c90282`, `ef022d4` |
| 08.10 | Фінальні фото, прибирання невикористаних файлів, виправлення після аудиту, favicon | `2089885`, `775e44c` |
| 09.10 | Юридичні дані за італійськими правилами, кадрування карток (`coverPosition`), навігація між категоріями | `b208064` |
| 12.10 | Альтернативні назви сайту в JSON-LD, `max-image-preview:large`, центрування галереї на iPhone | `e2a8fae`, `1fc0f4c`, `c52068b` |

---

## 3. SEO

Усе нижче вже в продакшні: робоче дерево чисте, `HEAD` = `origin/main`. Що останній коміт розгорнутий, видно по живому сайту: CSS-правило з `c52068b` присутнє на сторінці проєкту.

| Що | Стан | Де / як перевірено |
|---|---|---|
| sitemap | ✅ `@astrojs/sitemap` з i18n; мовні копії fallback-сторінок додано явно (`customPages`); `/drawings/` виключено; 165 URL | `astro.config.mjs`; `dist/sitemap-0.xml`; живий `/sitemap-index.xml` → 200 |
| robots.txt | ✅ генерується (`Allow: /` + посилання на sitemap) | `src/pages/robots.txt.ts`; живий → 200 |
| canonical | ✅ на кожній індексованій сторінці | `BaseLayout.astro`, рядок 55 |
| hreflang | ✅ 5 мов + `x-default` | `BaseLayout.astro`, рядки 56–59 |
| meta title / description | ✅ локалізовані: по 29 ключів `meta.*` у кожній з 5 мов | `grep -c "'meta\." src/lib/i18n.ts src/i18n/*.ts` |
| Open Graph / Twitter | ✅ `og:type/site_name/locale` (+ alternate), `title`, `description`, `og:image` 1200×630 через `getImage`, `og:url`; `twitter:card=summary_large_image` | `BaseLayout.astro`, рядки 64–74 |
| meta robots | ✅ `max-image-preview:large`; `noindex, nofollow` на 404 і сторінках креслень | `BaseLayout.astro`, рядок 51 |
| JSON-LD | ✅ `WebSite` (з `alternateName`), `ProfessionalService` (підтип LocalBusiness у schema.org: адреса, `areaServed`, `hasMap`, `sameAs`, `vatID`), `Person`; на сторінках проєктів додатково `BreadcrumbList` і `CreativeWork`. **Окремих типів `Organization` чи `LocalBusiness` немає** | `src/lib/seo.ts`; `[...slug].astro` |
| Редиректи | ✅ 301 зі старої адреси проєкту (`public/_redirects` + `redirects` у конфігу). http→https і www→без www — 301 на живому сайті, налаштовано в панелі, не в коді | файли; `curl` |
| 404 | ✅ своя сторінка; Workers `not_found_handling: 404-page`; живий сайт на неіснуючу адресу віддає статус 404 | `src/pages/404.astro`; `wrangler.jsonc`; `curl` |
| Trailing slash | ⚠️ у конфігу `trailingSlash` не задано. Посилання генеруються зі слешем (`localePath`), `/projects` → 307 → `/projects/` | `astro.config.mjs`; `curl` |
| Перекладені slug-и | ❌ немає: slug однаковий у всіх мовах, відрізняється лише префікс (`/fr/projects/la-villa-nice/`) | структура `dist/` |
| Перекладені alt зображень | ✅ по 346 записів для кожної з 4 мов, разом 1 384 | `src/i18n/alts/*.ts` |
| Швидкість індексації | ❌ дані Search Console в репозиторії не зберігаються | — |
| Що «в роботі» | ❌ інших гілок, незакомічених чи невідправлених змін немає | `git status`, `git branch -a` |

---

## 4. Нові сторінки та фічі після запуску

Перший деплой на Workers — 19.09.2026, домен — 06.10.2026.

| Дата | Сторінка або фіча | Підтвердження |
|---|---|---|
| 23.09 | Сторінка `/services` | `git log --diff-filter=A` |
| 24.09 | Переглядач креслень `/drawings/[project]` (45 сторінок); `ProjectGallery`, `ProjectProcess`, `ArrowNav`, `carousel.ts` | те саме |
| 25.09 | Галерея на WebGL (ogl) замість React-острова | `3543697` |
| 28.09 | Сортування фото за кімнатами (`rooms.ts`) | `3987644` |
| 30.09 | Мовні словники FR/IT/RU/UK, переклад alt, `seo.ts`, `robots.txt`; `ProjectFilters`, `ProjectGrid` | `1654cbb`, `32f2ca9` |
| 07.10 | `/legal`, `/privacy`, `LegalDoc` | `46bb83a` |
| 09.10 | Поле `coverPosition` у Zod-схемі; навігація «All projects / Next» на сторінках категорій | `b208064` |

Сторінки, які були вже в першому коміті: головна, `/about`, `/contact`, `/christina`, `/projects`, `/projects/type/[type]`, `/projects/[slug]`, 404.

**Інтеграції:**

| Інтеграція | Стан |
|---|---|
| Форма заявки | ✅ Formspree. ID передається на збірці через секрет GitHub; `src/lib/site.ts` |
| Карти | ✅ власні SVG з `map.json`, без бібліотек |
| WebGL | ✅ `ogl` |
| Google Business Profile | ✅ посилання в JSON-LD (`hasMap`, `sameAs`) |
| CMS | ❌ немає: контент у Markdown з Zod-схемою |
| Аналітика | ❌ у коді немає. У HTML продакшну скрипта Cloudflare Web Analytics теж немає: `curl … \| grep cloudflareinsights` → 0 на трьох сторінках |

**Автоматизація:**
- GitHub Actions: збірка й деплой на кожен push у `main`, кеш зображень `.astro-cache`;
- інтеграція `scripts/prune-originals.mjs`: після збірки видаляє невикористані оригінали JPG/PNG;
- скрипти:
  - `fetch-fonts.mjs`: самостійний хостинг шрифтів і підмножини символів;
  - `build-map.mjs`: генерація SVG-карт;
  - `check-hero-contrast.mjs`: контраст тексту на фото hero, поріг 4.5;
  - `redact-drawings.py`: ретуш креслень.

---

## 5. Продуктивність і якість

| Тема | Факт | Де |
|---|---|---|
| Зображення | `astro:assets` + sharp: 23 `<Picture>` з AVIF і запасним WebP (`fallbackFormat="webp"`), `widths` і `sizes`; 15 статичних `loading="lazy"` плюс умовний eager для перших кадрів; `fetchpriority="high"` для LCP; 11 викликів `getImage` для OG і повнорозмірних фото в лайтбоксі | `grep` по `src/**/*.astro` |
| Оригінали | невикористані JPG/PNG видаляються з `dist` після збірки | `scripts/prune-originals.mjs` |
| Шрифти | 16 файлів woff2 на власному хостингу, `font-display: swap`, 2 `preload` | `public/fonts`, `src/styles/fonts.css`, `BaseLayout.astro` |
| CSS | вбудовується в HTML (`build.inlineStylesheets: 'always'`) | `astro.config.mjs` |
| JS | 5 файлів, разом 69 637 B, з них галерея — 65 291 B | `dist/_astro/*.js` |
| Кешування на Cloudflare | `/_astro/*` — рік, `immutable` (перевірено на живому AVIF); `/fonts/*` — 30 днів; `/brand/*` — 7 днів; `nosniff`, `Referrer-Policy` | `public/_headers`; `curl -I` |
| Доступність | skip-link; 31 `aria-label`; 23 правила `:focus-visible`; 9 медіазапитів `prefers-reduced-motion`; alt перекладені на 4 мови; Lighthouse Accessibility 100 у всіх моїх прогонах; скрипт перевірки контрасту hero | `grep` по `src`; Lighthouse |
| Типізація контенту | Zod-схема колекції (`defineCollection` + `glob`), `tsconfig` наслідує `astro/tsconfigs/strict` | `src/content.config.ts`, `tsconfig.json` |
| Лінтери | ❌ немає: ESLint, Prettier, Stylelint і Biome не знайдено | `git ls-files` |
| CI | ⚠️ лише збірка й деплой. Лінту, перевірки типів (`astro check`) і тестів у CI немає | `.github/workflows/deploy.yml` |
| Тести | ❌ **тестів немає**. Коміт «TEsts fonts» — правки шрифтів, не тести | `git ls-files \| grep test\|spec\|vitest\|playwright` → 0 |

---

## 6. Пункти для резюме (англійською)

- **Built and shipped a multilingual (EN/FR/IT/RU/UK) portfolio site for an interior design studio with Astro 7 and Zod-typed Markdown content collections: 22 projects, 216 statically generated pages, 165 of them indexable.**
  Підстава: розділ 1, рядки про 22 проєкти, 5 локалей і кількість сторінок.

- **Cut the homepage WebGL gallery bundle by ~77% (≈290 KB → 65 KB minified) by replacing a React island with vanilla TypeScript on OGL.**
  Підстава: розділ 1, рядок про JS галереї. Старе значення відтворене, а не взяте з оригінальної збірки.

- **Built an image pipeline (astro:assets + sharp) that outputs 4,500+ responsive AVIF/WebP variants with lazy loading, plus a post-build step that prunes unused originals; Lighthouse 100 on desktop in all four categories, 96–98 Performance and 100 Accessibility/SEO/Best Practices on mobile, CLS 0.**
  Підстава: розділ 1 (зображення, Lighthouse); розділ 5.

- **Implemented technical SEO across five locales: localized meta, canonical + hreflang, an i18n sitemap, JSON-LD (ProfessionalService, Person, BreadcrumbList, CreativeWork) and 1,384 translated image alt texts.**
  Підстава: розділ 3.

- **Set up CI/CD to Cloudflare Workers (GitHub Actions, custom domain), generated static SVG region maps from GeoJSON with a custom projection script (no map library), and wrote a Python (pypdfium2/Pillow) pipeline that rasterizes client PDF drawings and redacts personal data before publishing.**
  Підстава: розділ 1, рядки про деплой, мапи й Python.

---

## 7. Що не можна заявляти

- **«Lighthouse 100 у всіх категоріях на mobile».** У моїх прогонах mobile Performance 96–98. Збережених звітів зі 100 немає.
- **«LCP 1.7 s (mobile) / 0.4 s (desktop)».** У моїх прогонах mobile 1.8–2.6 s, desktop 0.5 s.
- **«~190 сторінок».** Насправді 216 HTML, з них 165 індексованих.
- **«~5 000 зображень».** Насправді 4 552; коректно «4,500+».
- **«289 KB» як точне число.** Оригінальна збірка не збереглася, відтворення дає ≈291.5 KB. Безпечніше писати «~290 KB → 65 KB, −77%».
- **Швидкість індексації в Google.** У репозиторії цих даних немає.
- **Аналітика відвідувань.** У коді й у HTML продакшну скрипта аналітики немає.
- **Тести, лінтери, перевірка типів у CI.** Їх немає.
- **Налаштування DNS «у коді».** DNS і редирект www зроблені в панелі Cloudflare. Підтверджується лише зовнішніми перевірками: 301, DNSSEC.
- **Перекладені slug-и.** Їх немає.
- **Розмітка `Organization` / `LocalBusiness` під цими назвами.** Використано `ProfessionalService`.
- **Історія розробки до 19.09.2026.** У git її немає: перший коміт одразу містить 474 файли.
