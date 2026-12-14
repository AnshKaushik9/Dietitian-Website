# Dietitian Pallavi Sharma — Comprehensive Existing Project Audit

**Audit Date:** 2026-12-14  
**Active Branch Audited:** `redesign/pallavi-professional` (renamed from `redesign/dtpal` at commit `3ec4f91` per user approval)  
**Repository:** `AnshKaushik9/Dietitian-Website`  
**Audit Scope:** Read-only architectural, CMS, branding, responsive design, integration, deployment, SEO/accessibility/performance/security, and technical debt audit.

> **Verification Transparency Note:**  
> Every finding in this report distinguishes **Confirmed Findings** (verified directly in repository files or CLI output), **Inferred Risks** (deduced from static code/build behavior), **Recommendations**, and **Manual Verification Items** (external dashboards such as Vercel, Sanity Studio/dataset, Web3Forms, Cal.com, and live browser rendering). Live headless browser visual testing via Chrome DevTools MCP could not run (`DevToolsActivePort` ENOENT — Chrome remote debugging was not active), so all responsive design findings in Section 11 are **verified through static CSS/Tailwind/TSX source inspection** and require live browser verification before final sign-off.

---

## 1. Executive Summary

The existing codebase is a **Next.js 16.3.0 (App Router, React 19.2.8, TypeScript 5, Tailwind CSS v4)** website backed by an embedded **Sanity CMS (`sanity` 6.8.0 / `next-sanity` 13.2.3)** studio at `/studio`. It was previously built as a generic clinic/brand template (`BRAND NAME | Clinical Dietitian`) and deployed to Vercel.

The underlying application compiles cleanly (`tsc --noEmit` exit `0`, `npm run build` exit `0`), and Sanity CMS already separates most structured marketing content (services, conditions, testimonials, FAQs, blog posts, success stories, homepage sections, global settings, and navigation) from UI components. However, **seven critical/high-severity architectural and readiness gaps** must be resolved before or during the repositioning around **Dietitian Pallavi Sharma**:

1. **Missing `cdn.sanity.io` Image Domain Configuration (`CRITICAL` — `NEXT-01`):** `SanityImage.tsx` renders Sanity CDN URLs via `next/image`, yet `next.config.ts` defines no `images.remotePatterns`. Any live Sanity image rendered via `next/image` will fail at runtime unless `cdn.sanity.io` is whitelisted.
2. **Broken On-Demand Cache Revalidation (`HIGH` — `NEXT-02`):** Nearly all routes (`/`, `/services`, `/conditions`, `/blog`, `/contact`, `/support`, `/book-consultation`, `/success-stories`, `/sitemap.xml`) prerender statically (`○`), yet **25 of 26** `sanityFetch()` calls pass no cache `tags`, and `/api/revalidate` calls deprecated single-argument `revalidateTag(body._type)` suppressed with `@ts-expect-error`. Published Sanity Studio edits will not invalidate static pages without a rebuild.
3. **Critical Dependency Vulnerabilities (`CRITICAL` — `SEC-01`):** `npm audit --omit=dev` reports **51 vulnerabilities (3 critical, 20 high, 28 moderate)**, including `next` `16.3.0` (affected range `16.0.0 - 16.4.4`), `cross-spawn`, and `proxy-addr`.
4. **Shared Production Dataset Risk (`HIGH` — `DEPLOY-01`):** Local `.env.local` and Vercel preview deployments likely point to the same Sanity dataset as production. Any CMS edit made during redesign on `redesign/pallavi-professional` will immediately appear on the live production website if both environments share one dataset.
5. **Broken Studio Visibility & Stale Schema Tooling (`HIGH` — `CMS-01`, `CMS-02`):** `servicesPage`, `conditionsPage`, and `blogPage` are missing from `src/sanity/structure.ts` (editors cannot access them in Studio navigation); `navigationQuery` omits `footerLegal`; `sanity.types.ts` and `schema.json` still contain deleted `aboutPage` and `medicalDisclaimer` types; and `scripts/seed.ts` uses mismatched schemas and random IDs that would duplicate and overwrite live CMS data if run.
6. **Generic Brand Identity & Organizational Copy (`HIGH` — `BRAND-01`..`BRAND-18`):** Zero references to **Pallavi Sharma** exist in the codebase. Fallback strings (`BRAND NAME`, `Dietitian Name`, `hello@dietitian.com`, `+1 (555) 123-4567`, `1234567890`, `https://www.yourdomain.com`), missing `/public/og-image.jpg`, and collective pronouns (`we`, `us`, `our`) reinforce a generic business identity.
7. **Structural Accessibility & Responsive Layout Defects (`HIGH` — `A11Y-01`, `A11Y-02`, `RESP-01`..`RESP-10`):** Every subpage wraps content in a second `<main>` inside `RootLayout`'s `<main id="main-content">`, `SectionHeading` forces `<h2>` (leaving 6+ pages with no `<h1>`), `Header.tsx` uses `absolute left-1/2` centering that risks colliding with `"Dietitian Pallavi Sharma"` at `1024px–1279px`, and `HeroSection` hardcodes a `MessageCircle` icon on `secondaryCta` regardless of link purpose.

---

## 2. Current Project Status

| Aspect | Status | Evidence |
|---|---|---|
| **TypeScript Check (`npx tsc --noEmit`)** | **Pass** (0 errors) | Verified locally on `redesign/pallavi-professional` |
| **ESLint (`npm run lint`)** | **Fail** (1 error, 1 warning) | `scripts/update-navigation.ts:38` (`no-require-imports`), `src/components/shared/Cards.tsx:6` (`ArrowRight` unused) |
| **Production Build (`npm run build`)** | **Pass** (19/19 static pages generated) | Verified via Next.js 16.3.0 Turbopack; `service` and `post` slugs built from live Sanity dataset |
| **Automated Test Suite** | **None** | No test runner, unit tests, or E2E tests exist in `package.json` or repo |
| **Live Browser Visual Audit** | **Not Run (Blocked)** | Chrome DevTools MCP failed (`DevToolsActivePort` ENOENT) |
| **Live Sanity Dataset Inspection** | **Indirectly Verified Only** | Production build SSG enumerated live slugs (`/services/therapeutic-nutrition`, `/services/weight-managements`, `/services/preventive-nutrition`, `/blog/understanding-gut-brain-axis`), proving live CMS data differs from `scripts/seed.ts`. Live Studio documents were not directly queried/mutated. |

---

## 3. Git and Repository Status

- **Current Active Branch:** `redesign/pallavi-professional`
  - *Note:* Prior to beginning the audit, the active branch was `redesign/dtpal` (at commit `3ec4f91`). Per user approval (Option 1), `redesign/dtpal` was renamed locally to `redesign/pallavi-professional` via `git branch -m redesign/dtpal redesign/pallavi-professional`.
- **Branch Topology (`git show-ref`):**
  - `refs/heads/main` -> `3ec4f914adcb74bc31c6beff39fd522b8adafaa8`
  - `refs/heads/redesign/pallavi-professional` -> `3ec4f914adcb74bc31c6beff39fd522b8adafaa8`
  - `refs/remotes/origin/main` -> `3ec4f914adcb74bc31c6beff39fd522b8adafaa8`
- **Remote:** `origin` -> `https://github.com/AnshKaushik9/Dietitian-Website`
- **Working Tree:** Clean prior to creating `PROJECT_AUDIT.md` (`git status --short` returned empty).
- **Git History:** Only 1 commit exists (`3ec4f91 Initial commit`). Earlier iterative history from previous Sanity migration phases was squashed/re-initialized into a single commit, so historical decisions can only be inferred from current code, `README.md`, `AGENTS.md`, `scripts/seed.ts`, and `scripts/update-navigation.ts`.
- **Documentation Reviewed:**
  - `README.md`: Documents Node >= 20, folder structure, Sanity Studio `/studio`, `/api/revalidate`, and seed command — **partially outdated** (still lists `/about` in folder overview, omits `/support`, lists unprefixed `SANITY_PROJECT_ID` instead of `NEXT_PUBLIC_SANITY_PROJECT_ID`, references `.env.example` which does not exist, and mentions `npm run format` which is not in `package.json`).
  - `AGENTS.md` / `CLAUDE.md`: Contains Next.js 16 breaking-changes notice pointing to `node_modules/next/dist/docs/`.

---

## 4. Technology Stack

| Layer | Package / Tool | Version (from `package.json` / environment) | Notes |
|---|---|---|---|
| **Framework** | `next` | `16.3.0` (Turbopack build) | Affected by critical security advisories in `16.0.0–16.4.4` |
| **UI Library** | `react`, `react-dom` | `19.2.8` | React 19 with Server Components |
| **Language** | `typescript` | `^5` (`strict: true`) | `tsconfig.json` includes `@/*` -> `./src/*` |
| **Styling** | `tailwindcss`, `@tailwindcss/postcss`, `tw-animate-css`, `@tailwindcss/typography` | `^4`, `^1.4.0`, `^0.5.20` | Tailwind CSS v4 CSS-first config in `src/app/globals.css` |
| **UI Primitives** | `@base-ui/react`, `shadcn`, `class-variance-authority`, `clsx`, `tailwind-merge` | `^1.7.0`, `^4.16.1`, `^0.7.1` | Base UI (`@base-ui/react`) underlying shadcn `base-nova` style |
| **Animations** | `framer-motion` | `^12.43.0` | Client-side entrance/hover animations + `MotionConfig` |
| **Icons** | `lucide-react` | `^1.28.0` | UI icons |
| **CMS** | `sanity`, `next-sanity`, `@sanity/client`, `@sanity/image-url`, `@sanity/vision`, `@portabletext/react` | `^6.8.0`, `^13.2.3`, `^7.26.0`, `^2.1.1`, `^6.8.0`, `^7.0.1` | Embedded Sanity Studio at `/studio` |
| **Scheduling** | `@calcom/embed-react` | `^1.5.3` | Cal.com booking embed |
| **Forms / Toasts** | Web3Forms HTTP API, `sonner` | `^2.0.7` | Custom hook `useWeb3Forms` + Sonner toaster |
| **Dates / Theme** | `date-fns`, `next-themes` | `^4.4.0`, `^0.4.6` | `ThemeProvider` forces `light` default (`enableSystem={false}`) |
| **Tooling** | `eslint` (`eslint-config-next`), `prettier`, `husky`, `lint-staged` | `^9`, `^3.9.6`, `^9.1.7`, `^17.3.0` | Pre-commit hook runs `npx lint-staged` |
| **Runtime (Local)** | Node.js / npm | `v24.14.0` / `11.17.0` | `package-lock.json` lockfileVersion `3` |

---

## 5. Project Architecture

```text
+-------------------------------------------------------------------+
|                        Next.js App Router                         |
|                                                                   |
|  src/app/(frontend)/layout.tsx (Server)                           |
|   |-- Fetches: settingsQuery, navigationQuery                     |
|   |-- Wraps: <Providers> -> <SkipLink>, <Header>, <main>,         |
|   |          <Footer>, <FloatingWhatsApp>                         |
|   |-- Routes:                                                     |
|   |    |-- /                         (Static ○, dynamic sections) |
|   |    |-- /services                 (Static ○)                   |
|   |    |-- /services/[slug]          (SSG ●)                      |
|   |    |-- /conditions               (Static ○)                   |
|   |    |-- /success-stories          (Static ○)                   |
|   |    |-- /success-stories/[slug]   (Dynamic ƒ)                  |
|   |    |-- /blog                     (Static ○)                   |
|   |    |-- /blog/[slug]              (SSG ●)                      |
|   |    |-- /contact                  (Static ○ + ContactForm)     |
|   |    |-- /support                  (Static ○ + SupportForm)     |
|   |    |-- /book-consultation        (Static ○ + CalWidget)       |
|   |    |-- /[slug]                   (Dynamic ƒ, generic CMS page)|
|   |    |-- /about                    (Permanent redirect -> /)    |
|                                                                   |
|  src/app/studio/[[...tool]]/         (Static ○, Sanity Studio)    |
|  src/app/api/revalidate/route.ts     (Dynamic ƒ, Webhook POST)    |
|  src/app/{sitemap.xml,robots.txt,manifest.webmanifest}            |
+-------------------------------------------------------------------+
                                |
                                v
+-------------------------------------------------------------------+
|                     Sanity Content Lake (API)                     |
|  client.ts (perspective: 'published', useCdn: false)              |
|  Singletons: siteSettings, navigation, homepage, contactPage,     |
|    supportPage, bookConsultationPage, successStoriesPage,         |
|    servicesPage, conditionsPage, blogPage                         |
|  Collections: service, condition, testimonial, faq, post, author, |
|    category, successStory, page                                   |
+-------------------------------------------------------------------+
                                |
          +---------------------+---------------------+
          v                                           v
   Web3Forms REST API                           Cal.com Embed &
  (Contact / Support)                         WhatsApp wa.me Links
```

---

## 6. Route Inventory

| Route | Source File | Rendering (`next build`) | Data Sources | Purpose |
|---|---|---|---|---|
| `/` | `src/app/(frontend)/page.tsx` | Static (`○`) | `homepageQuery`, `settingsQuery` | Modular section-based homepage |
| `/services` | `src/app/(frontend)/(marketing)/services/page.tsx` | Static (`○`) | `servicesPageQuery`, `allServicesQuery` | Services overview & grid |
| `/services/[slug]` | `src/app/(frontend)/(marketing)/services/[slug]/page.tsx` | SSG (`●`) | `serviceBySlugQuery`, `generateStaticParams` | Service detail page |
| `/conditions` | `src/app/(frontend)/(marketing)/conditions/page.tsx` | Static (`○`) | `conditionsPageQuery`, `allConditionsQuery` | Conditions accordion + FAQ + CTA |
| `/success-stories` | `src/app/(frontend)/success-stories/page.tsx` | Static (`○`) | `allSuccessStoriesQuery`, `successStoriesPageQuery` | Success stories grid |
| `/success-stories/[slug]` | `src/app/(frontend)/success-stories/[slug]/page.tsx` | Dynamic (`ƒ`) | `successStoryBySlugQuery` | Individual client story |
| `/blog` | `src/app/(frontend)/blog/page.tsx` | Static (`○`) | `blogPageQuery`, `allPostsQuery` | Featured article + searchable grid |
| `/blog/[slug]` | `src/app/(frontend)/blog/[slug]/page.tsx` | SSG (`●`) | `postBySlugQuery`, `generateStaticParams` | Blog post detail + share links |
| `/contact` | `src/app/(frontend)/contact/page.tsx` | Static (`○`) | `settingsQuery`, `contactPageQuery` | Contact info + Web3Forms form |
| `/support` | `src/app/(frontend)/support/page.tsx` | Static (`○`) | `settingsQuery`, `supportPageQuery` | Technical support info + Web3Forms form |
| `/book-consultation` | `src/app/(frontend)/book-consultation/page.tsx` | Static (`○`) | `settingsQuery`, `bookConsultationPageQuery` | Cal.com widget + WhatsApp fallback |
| `/[slug]` | `src/app/(frontend)/[slug]/page.tsx` | Dynamic (`ƒ`) | `genericPageQuery` | Catch-all generic CMS pages (e.g. `/privacy-policy`, `/terms`) |
| `/about` | `next.config.ts:5-13` | Redirect (`308`) | Config redirect | Permanent redirect to `/` |
| `/studio/[[...tool]]` | `src/app/studio/[[...tool]]/page.tsx` | Static (`○`) | `sanity.config.ts` | Embedded Sanity Studio |
| `/api/revalidate` | `src/app/api/revalidate/route.ts` | Dynamic (`ƒ`) | `SANITY_REVALIDATE_SECRET` | Sanity webhook cache invalidation |
| `/sitemap.xml` | `src/app/sitemap.ts` | Static (`○`) | `sitemapQuery` | Dynamic XML sitemap |
| `/robots.txt` | `src/app/robots.ts` | Static (`○`) | `NEXT_PUBLIC_SITE_URL` | Crawler rules |
| `/manifest.webmanifest` | `src/app/manifest.ts` | Static (`○`) | Hardcoded | Web app manifest |

---

## 7. Next.js Architecture Audit

### Findings

- **Finding ID:** `NEXT-01` | **Severity:** `CRITICAL` | **Status:** Confirmed  
  **Description:** `next.config.ts` does not configure `images.remotePatterns` for `cdn.sanity.io`, even though `SanityImage.tsx` renders all Sanity images through `next/image`.  
  **Evidence:** `src/components/shared/SanityImage.tsx:27-41` renders `<Image src={url} ... />` using `urlForImage(image)` (`https://cdn.sanity.io/...`), while `next.config.ts:3-14` contains only `redirects()`.  
  **Recommended Action:** Add `images: { remotePatterns: [{ protocol: 'https', hostname: 'cdn.sanity.io' }] }` to `next.config.ts`.  
  **Dependencies / Migration Risks:** Required before adding any Sanity photographs (Pallavi Sharma's portrait, hero photo, service covers) or Next.js image optimization will throw a runtime error.

- **Finding ID:** `NEXT-02` | **Severity:** `HIGH` | **Status:** Confirmed  
  **Description:** On-demand ISR revalidation is effectively broken across 25 of 26 Sanity queries, and `/api/revalidate` uses deprecated Next 15 single-argument `revalidateTag()`.  
  **Evidence:**  
  - `src/sanity/lib/client.ts:13-25` defaults `tags = []`. Only `src/app/(frontend)/success-stories/page.tsx:19` passes `tags: ['successStory']`. Every other call (`layout.tsx`, `page.tsx`, `services`, `conditions`, `blog`, `contact`, `support`, `book-consultation`, `sitemap.ts`) omits `tags`.  
  - `src/app/api/revalidate/route.ts:25-32` uses `// @ts-expect-error - next 15 types` with `revalidateTag(body._type)`. Verified in `node_modules/next/dist/docs/01-app/03-api-reference/04-functions/revalidateTag.md:31-33,58` that Next.js 16 requires `revalidateTag(tag, profile)` (e.g., `'max'`) and deprecates single-argument calls.  
  - `npm run build` rendered almost all pages as `○ (Static)`, so edits in Sanity Studio will stay stale in production until redeploy.  
  **Recommended Action:** Standardize `tags` on every `sanityFetch` call matching Sanity document `_type` (plus `'global'` for `siteSettings` / `navigation`), and update `/api/revalidate` to Next.js 16 `revalidateTag(tag, 'max')` (or `updateTag` / `revalidatePath`).

- **Finding ID:** `NEXT-03` | **Severity:** `HIGH` | **Status:** Confirmed  
  **Description:** `RootLayout` (`src/app/(frontend)/layout.tsx`) fetches `settingsQuery` twice (`generateMetadata` + `RootLayout`), and there is no root `src/app/layout.tsx` (`(frontend)/layout.tsx` and `studio/layout.tsx` define separate `<html>`/`<body>` tags).  
  **Evidence:** `src/app/(frontend)/layout.tsx:31,92-93`; `src/app/studio/layout.tsx:11-15`.  
  **Recommended Action:** Wrap `getSettings()` in React `cache()` so `generateMetadata` and `RootLayout` share one request per render; keep separate root layouts for `(frontend)` and `studio` (intentional for isolating Tailwind/header/footer from Sanity Studio, just document it cleanly).

- **Finding ID:** `NEXT-04` | **Severity:** `MEDIUM` | **Status:** Confirmed  
  **Description:** Missing `generateStaticParams` on `success-stories/[slug]/page.tsx` and `[slug]/page.tsx`, causing them to fall back to `ƒ (Dynamic)` SSR while `services/[slug]` and `blog/[slug]` use `generateStaticParams` (`● SSG`).  
  **Evidence:** `npm run build` output (`ƒ /[slug]`, `ƒ /success-stories/[slug]`); `src/app/(frontend)/success-stories/[slug]/page.tsx`; `src/app/(frontend)/[slug]/page.tsx`.  
  **Recommended Action:** Add `generateStaticParams` to `success-stories/[slug]` and `[slug]` (guarded for empty/null slugs) for consistent static performance.

- **Finding ID:** `NEXT-05` | **Severity:** `MEDIUM` | **Status:** Confirmed  
  **Description:** Three singleton listing pages (`/services`, `/conditions`, `/blog`) call `notFound()` if their Sanity page document is absent, whereas `/contact`, `/support`, `/book-consultation`, `/success-stories` render safely with fallback defaults.  
  **Evidence:** `src/app/(frontend)/(marketing)/services/page.tsx:25-27`, `conditions/page.tsx:27-29`, `blog/page.tsx:26-28` vs `contact/page.tsx`, `support/page.tsx`.  
  **Recommended Action:** Replace hard `notFound()` with sensible fallback headings/SEO so missing optional singleton docs never break entire routes.

- **Finding ID:** `NEXT-06` | **Severity:** `LOW` | **Status:** Confirmed  
  **Description:** Root `src/app/(frontend)/page.tsx` catches Sanity fetch failures silently and renders an empty `<div className="flex flex-col min-h-screen" />`, and several pages lack `Promise.all` parallel fetching (`book-consultation/page.tsx`, `contact/page.tsx`, `support/page.tsx`, `success-stories/page.tsx`, `services/page.tsx`, `page.tsx`, `layout.tsx`).  
  **Evidence:** `src/app/(frontend)/page.tsx:20-25,34-68`; `src/app/(frontend)/layout.tsx:92-93`.  
  **Recommended Action:** Parallelize independent queries with `Promise.all` and render a graceful fallback hero/message if `homepage` returns empty.

---

## 8. Sanity CMS Architecture Audit

### Infrastructure Overview
- **Config:** `sanity.config.ts` (`basePath: '/studio'`, `title: 'Dietitian Platform'`, `structureTool`, `visionTool`).
- **Client (`src/sanity/lib/client.ts`):** `perspective: 'published'`, `useCdn: false`. No Draft Mode / Visual Editing / Preview integration exists (`src/app/api/draft` does not exist; `Providers.tsx:17` has only a placeholder comment).
- **Schema Types (`src/sanity/schemaTypes/index.ts`):** 19 document schemas + 14 object schemas.
- **Image URL Builder (`src/sanity/lib/image.ts`):** `.auto('format').fit('max')`, returns `undefined` safely if `!source?.asset`.

### Findings

- **Finding ID:** `CMS-01` | **Severity:** `HIGH` | **Status:** Confirmed  
  **Description:** `servicesPage`, `conditionsPage`, and `blogPage` singletons are omitted from `src/sanity/structure.ts`, making them invisible in Sanity Studio's Desk navigation despite being registered in `schemaTypes/index.ts` and queried by the frontend.  
  **Evidence:** `src/sanity/structure.ts:3-75` lists `siteSettings`, `homepage`, `contactPage`, `supportPage`, `bookConsultationPage`, `successStoriesPage`, `navigation`, and list items for `service`, `condition`, `testimonial`, `faq`, `page`, `post`, `category`, `author` — omitting `servicesPage`, `conditionsPage`, and `blogPage`.  
  **Recommended Action:** Add singleton desk entries for `servicesPage`, `conditionsPage`, and `blogPage` in `src/sanity/structure.ts`.

- **Finding ID:** `CMS-02` | **Severity:** `HIGH` | **Status:** Confirmed  
  **Description:** `navigationQuery` does not fetch `footerLegal`, causing the Footer's Privacy Policy / Terms links to always ignore Sanity and use hardcoded fallbacks.  
  **Evidence:** `src/sanity/schemaTypes/documents/navigation.ts:82-88` defines `footerLegal`, and `src/components/global/Footer.tsx:209` reads `navData?.footerLegal`, but `src/sanity/lib/queries.ts:240-257` omits `footerLegal` from `navigationQuery`.  
  **Recommended Action:** Add `footerLegal[]{ label, href, openInNewTab, enabled, displayOrder, children[]{ label, href, openInNewTab, enabled } }` to `navigationQuery`.

- **Finding ID:** `CMS-03` | **Severity:** `HIGH` | **Status:** Confirmed  
  **Description:** `scripts/seed.ts` and `scripts/update-navigation.ts` are dangerously out of sync with the current schemas and live dataset. Running `scripts/seed.ts` will overwrite `siteSettings`, `homepage`, `servicesPage`, `conditionsPage`, `blogPage` AND create duplicate documents (`condition`, `service`, `testimonial`, `faq`, `author`, `category`, `post`, `page`).  
  **Evidence:**  
  - `scripts/seed.ts:32-40` writes removed field `medicalDisclaimer` and overwrites `siteSettings` with `"BRAND NAME | Clinical Dietitian"`.  
  - `scripts/seed.ts:46-75` creates `nav-header` / `nav-footer` with old `title`/`links` fields instead of `navigation` singleton (`headerNav`, `footerQuickLinks`, etc.).  
  - `scripts/seed.ts:575-665` creates removed `aboutPage` document.  
  - `scripts/seed.ts:130,184,241,289,303,317,334,360` use `client.create(...)` without deterministic `_id`s.  
  - `npm run build` SSG output (`/services/therapeutic-nutrition`, `/services/weight-managements`, `/services/preventive-nutrition`) proves live dataset already holds manually authored content that differs from `seed.ts`.  
  **Recommended Action:** **Do not run `scripts/seed.ts`.** Archive or rewrite it with safe guards/deterministic IDs only if staging seeding is needed later.

- **Finding ID:** `CMS-04` | **Severity:** `MEDIUM` | **Status:** Confirmed  
  **Description:** `sanity.types.ts` and `schema.json` are stale and still include `aboutPage` and `siteSettings.medicalDisclaimer`; `Footer.tsx`, `Header.tsx`, `FloatingWhatsApp.tsx`, `contact/page.tsx`, `support/page.tsx`, `book-consultation/page.tsx`, `page.tsx`, and `[slug]/page.tsx` still use `any` instead of generated types.  
  **Evidence:** `sanity.types.ts:348,481,483,807`; `schema.json:1989,2704,2717`; `src/app/(frontend)/layout.tsx:31,92-93`.  
  **Recommended Action:** Regenerate `schema.json` and `sanity.types.ts` after schema updates (`npx sanity schema extract && npx sanity typegen generate`), then replace `any` props with typed query results.

- **Finding ID:** `CMS-05` | **Severity:** `MEDIUM` | **Status:** Confirmed  
  **Description:** Existing manually entered CMS data can be preserved during the Pallavi Sharma redesign **if** we extend schemas additively rather than renaming/removing active field names.  
  **Evidence:** Live `service`, `post`, `condition`, `testimonial`, `faq`, `homepage`, `siteSettings`, `navigation`, `contactPage`, `supportPage`, `bookConsultationPage`, `successStoriesPage` schemas use standard Sanity document types.  
  **Migration Risks:**  
  - Renaming existing field keys in `siteSettings` or `homepage` without a GROQ/Sanity migration script will orphan existing values in the dataset.  
  - Switching `author` or adding professional bio fields should extend `siteSettings` / `homepage` / `author` additively, then update values in Sanity Studio.  
  - `homepage.sections` relies on `_type` names (`whyChooseMeSection`, `credentialsSection`, etc.) — keep `_type` names intact or run a scripted patch when changing them.

- **Finding ID:** `CMS-06` | **Severity:** `LOW` | **Status:** Confirmed  
  **Description:** `testimonial.approvalStatus` options include `'Draft'`, `'Approved'`, `'Published'` (`testimonial.ts:58`), while `approvedTestimonialsQuery` filters only `approvalStatus == "Approved"` (`queries.ts:161`), and `homepageQuery`'s `testimonialsSection` does not filter `approvalStatus` at all if references are manually picked (and lacks an auto-fallback if `testimonials` array is left empty despite schema description `Leave empty to automatically show the latest approved testimonials` in `homepage.ts:79`).  
  **Evidence:** `src/sanity/schemaTypes/documents/testimonial.ts:54-61`; `src/sanity/lib/queries.ts:58-68,160-170`.  
  **Recommended Action:** Align `testimonialsSection` GROQ query with `coalesce(...)` fallback to `approvalStatus in ["Approved", "Published"]` as documented in Studio.

---

## 9. Content Ownership Matrix

| Content | Current source | Related files/schema | Recommended source | Action required |
|---|---|---|---|---|
| **Professional Name / Brand Name** | Sanity (`siteSettings.brandName`) + hardcoded fallback `"BRAND NAME"` | `siteSettings.ts`, `Header.tsx`, `Footer.tsx` | Sanity `siteSettings` + personal fallback `"Pallavi Sharma"` / `"Dietitian Pallavi Sharma"` | Update Sanity content & code fallbacks |
| **Professional Portrait / Logo / Favicon / OG Image** | Sanity (`siteSettings.logo`, `favicon`, `seoImage`) — **Logo & Favicon unused in frontend**; `/og-image.jpg` missing | `siteSettings.ts`, `Header.tsx`, `(frontend)/layout.tsx` | Sanity `siteSettings` + valid static fallback icon/OG image | Wire `logo` & `favicon` in `Header` & `metadata`; add real `/public/og-image.jpg` |
| **Site Title, SEO Description, Tagline** | Sanity (`siteSettings`) + generic defaults | `siteSettings.ts`, `(frontend)/layout.tsx` | Sanity `siteSettings` + Pallavi-specific fallback | Update Sanity & fallback metadata |
| **Contact Details (Phone, WhatsApp, Email, Address, Hours)** | Sanity (`siteSettings`) + generic US/placeholder fallbacks | `siteSettings.ts`, `contact/page.tsx`, `FloatingWhatsApp.tsx`, `page.tsx`, `book-consultation/page.tsx` | Sanity `siteSettings` (single source of truth) | Update Sanity values & remove placeholder fallbacks (`1234567890`, `hello@dietitian.com`, `+1 (555)...`) |
| **Social Media Links** | Sanity (`siteSettings`) + `"IG"/"FB"/"IN"/"X"/"YT"` text links in Footer | `siteSettings.ts`, `Footer.tsx` | Sanity `siteSettings` | Update URLs in Sanity; replace 2-letter text with accessible Lucide/brand SVG icons |
| **Cal.com URL & Default WhatsApp Message** | Sanity (`siteSettings`) + `CALCOM_LINK` env fallback | `siteSettings.ts`, `book-consultation/page.tsx`, `FloatingWhatsApp.tsx`, `page.tsx` | Sanity `siteSettings` (keep `CALCOM_LINK` optional fallback) | Verify live URL in Sanity Studio |
| **Header & Footer Navigation Links** | Sanity (`navigation`) + code fallbacks (`footerLegal` not fetched in GROQ!) | `navigation.ts`, `queries.ts`, `Header.tsx`, `Footer.tsx` | Sanity `navigation` singleton | Add `footerLegal` to `navigationQuery`; verify live `navigation` doc |
| **Homepage Modular Sections & Copy** | Sanity (`homepage`) + hardcoded badges/subtitles in section components | `homepage.ts`, `HeroSection.tsx`, `WhyChooseMeSection.tsx`, `FAQSection.tsx`, `SuccessStoriesSection.tsx` | Sanity `homepage` (copy) + Codebase (layout/animations) | Move hardcoded `"Why Choose Me"` / `"Specialties"` / `"Services"` badges & FAQ subtitle into Sanity or clean personal defaults |
| **Credentials & Qualifications Stats** | Sanity (`credentialsSection`) | `homepage.ts`, `CredentialsSection.tsx` | Sanity `homepage` (verified facts only) | User must supply/confirm Pallavi Sharma's verified credentials in Sanity |
| **Services & Conditions Treated** | Sanity (`service`, `condition`, `servicesPage`, `conditionsPage`) + hardcoded fallback strings | `service.ts`, `condition.ts`, `servicesPage.ts`, `conditionsPage.ts` | Sanity | Expose `servicesPage` & `conditionsPage` in `structure.ts`; review copy for 1st-person voice |
| **Success Stories & Testimonials** | Sanity (`successStory`, `testimonial`, `successStoriesPage`) + hardcoded detail CTA | `successStory.ts`, `testimonial.ts`, `successStories/[slug]/page.tsx` | Sanity | Move hardcoded CTA block on `success-stories/[slug]/page.tsx` to `successStoriesPage` or shared CTA |
| **Blog Posts, Authors, Categories** | Sanity (`post`, `author`, `category`, `blogPage`) | `post.ts`, `author.ts`, `category.ts`, `blogPage.ts` | Sanity | Expose `blogPage` in `structure.ts`; ensure Author doc reflects Pallavi Sharma |
| **Contact / Support / Booking Page Copy** | Sanity (`contactPage`, `supportPage`, `bookConsultationPage`) + collective `"we/us"` defaults | `contactPage.ts`, `supportPage.ts`, `bookConsultationPage.ts`, `ContactForm.tsx` | Sanity + individualized fallbacks | Replace `"we/us"` defaults; remove unused `socialHighlightText` or clarify decision |
| **ContactForm "Area of Concern" Dropdown Options** | Hardcoded `<option>` list | `ContactForm.tsx:197-203` | Codebase or Sanity (`contactPage`) | Optionally move options to `contactPage` schema if editable by Pallavi |
| **Legal Pages (`/privacy-policy`, `/terms`)** | Sanity (`page` generic document) | `page.ts`, `[slug]/page.tsx` | Sanity `page` | Verify live documents exist in Sanity and update entity/contact name |
| **Manifest & PWA Metadata** | Hardcoded in code | `src/app/manifest.ts` | Codebase (or dynamic from `siteSettings`) | Update `name`, `short_name`, `description` to Dietitian Pallavi Sharma |
| **UI Components, Styling, Routing, Forms, Validation, Security** | Codebase | `src/components/`, `src/hooks/`, `src/app/globals.css`, `next.config.ts` | Codebase | Keep in codebase; refactor & polish |

---

## 10. Existing Branding Inventory

> **Constraint Check:** No qualifications, certifications, experience years, or clinical claims have been invented in this inventory. Items requiring factual bio/credential details are marked **Requires user decision**.

| Element | Current implementation | Location | Recommended direction | Priority |
|---|---|---|---|---|
| **Studio Title (`BRAND-01`)** | `"Dietitian Platform"` | `sanity.config.ts:13` | **Update** to `"Dietitian Pallavi Sharma \| Studio"` | LOW |
| **Header Brand Identity (`BRAND-02`)** | Text-only `settings?.brandName \|\| "BRAND NAME"`; `aria-label="BRAND NAME - Home"`; `settings.logo` ignored | `src/components/global/Header.tsx:78-82` | **Redesign / Update**: Display Pallavi Sharma's name/title & optional logo/monogram; fix hardcoded `aria-label` | CRITICAL |
| **Footer Brand & Copyright (`BRAND-03`)** | Fallback `"BRAND NAME"`, `&copy; {year} ... BRAND NAME. All rights reserved.` | `src/components/global/Footer.tsx:37,236` | **Update** fallback to `"Dietitian Pallavi Sharma"` and update Sanity `siteSettings` | CRITICAL |
| **Root Metadata Author & Site Title (`BRAND-04`)** | `authors: [{ name: 'Dietitian Name' }]`, `'Dietitian & Nutritionist \| Holistic Wellness'`, `metadataBase` `'https://www.yourdomain.com'` | `src/app/(frontend)/layout.tsx:33-50` | **Update**: Replace `'Dietitian Name'` with `'Pallavi Sharma'`; configure real `NEXT_PUBLIC_SITE_URL` | CRITICAL |
| **Missing Default OG Image (`BRAND-05`)** | Fallback `'/og-image.jpg'` does not exist in `public/` | `src/app/(frontend)/layout.tsx:36,38` | **Redesign / Update**: Create/supply branded OG image or wire `siteSettings.seoImage` | HIGH |
| **Page Metadata Suffix Duplication (`BRAND-06`)** | `'Contact Us \| Clinical Dietitian'`, `'Book your Consultation \| Clinical Dietitian'`, `'Success Stories \| Clinical Dietitian'` combined with layout template `%s \| ${siteTitle}` | `contact/page.tsx:10`, `book-consultation/page.tsx:11`, `success-stories/page.tsx:12` | **Update**: Omit redundant `\| Clinical Dietitian` suffix so layout template handles branding cleanly | MEDIUM |
| **Web App Manifest (`BRAND-07`)** | `name: 'Dietitian & Nutritionist - Holistic Wellness'`, `short_name: 'Dietitian'` | `src/app/manifest.ts:5-7` | **Update** to `"Dietitian Pallavi Sharma"` / `"Pallavi Sharma"` | MEDIUM |
| **Placeholder Contact Fallbacks (`BRAND-08`)** | `+1 (555) 123-4567`, `hello@dietitian.com`, `1234567890`, `support@example.com`, `xyz@example.com` | `contact/page.tsx:37,48,59`, `support/page.tsx:40`, `FloatingWhatsApp.tsx:6`, `page.tsx:29`, `book-consultation/page.tsx:19`, `ContactForm.tsx:160`, `SupportForm.tsx:139` | **Update**: Replace generic US/demo defaults with verified clinic defaults or safe empty-state handling (hide link if unconfigured) | HIGH |
| **Collective Pronouns in Copy (`BRAND-09`)** | `"we"`, `"us"`, `"our"`, `"our experts"` in fallbacks, labels, and schema `initialValue`s | `contactPage.ts:26,35,42,56,72`, `supportPage.ts:26,55`, `bookConsultationPage.ts:36`, `ContactForm.tsx:208`, `useWeb3Forms.ts:12`, `FAQSection.tsx:25`, `SuccessStoriesSection.tsx:24`, `conditions/page.tsx:17`, `services/page.tsx:15`, `blog/page.tsx:16` | **Update**: Shift to personal 1st-person voice (`"I"`, `"my practice"`) where appropriate; note `error.tsx` / `not-found.tsx` `"We"` is standard system messaging (Retain or unify) | HIGH |
| **Hero Placeholder & Generic Copy (`BRAND-10`)** | `[Professional Placeholder Image]`, generic `"Transform Your Health..."` fallback | `HeroSection.tsx:54,61,87`, `WhyChooseMeSection.tsx:54` | **Redesign / Requires user decision**: Supply Pallavi Sharma's professional portrait & personalized hero copy in Sanity | CRITICAL |
| **Badge / Heading Personalization (`BRAND-11`)** | Hardcoded `"Why Choose Me"`, `"Business Address"` | `WhyChooseMeSection.tsx:60`, `contact/page.tsx:69` | **Update**: Consider `"Why Work With Me"` / `"Consultation Location"` or `"Clinic / Consultation Details"` | MEDIUM |
| **Email Subjects (`BRAND-12`)** | `"New Consultation Request from Dietitian Website"` | `ContactForm.tsx:228` | **Update** to reference `"Dietitian Pallavi Sharma Website"` | LOW |
| **Boilerplate Next/Vercel SVGs (`BRAND-13`)** | Unused `file.svg`, `globe.svg`, `next.svg`, `vercel.svg`, `window.svg` | `public/*.svg` | **Remove** unused starter assets | LOW |
| **Seed Script Generic Content (`BRAND-14`)** | `"BRAND NAME"`, `"Clinical Dietitian"`, `"123 Wellness Way..."` | `scripts/seed.ts` | **Remove / Archive** outdated generic seed data | MEDIUM |
| **Social Links Presentation (`BRAND-15`)** | 2-letter text abbreviations (`IG`, `FB`, `IN`, `X`, `YT`) | `Footer.tsx:43-97` | **Redesign**: Replace with proper crisp SVG icons + consistent `"X (Twitter)"` label | MEDIUM |
| **Professional Profile / Credentials (`BRAND-16`)** | `CredentialsSection` & `WhyChooseMeSection` are generic/unverified placeholders | `homepage.ts`, `CredentialsSection.tsx`, `WhyChooseMeSection.tsx` | **Requires user decision**: Need Pallavi Sharma's verified bio, degrees, registration IDs, years of experience, and photographs | CRITICAL |

---

## 11. Responsive Design Audit

> **Audit Method Disclaimer:** Live browser visual testing at 100% zoom could not execute because Chrome DevTools remote debugging was not active (`DevToolsActivePort` ENOENT). The matrix below documents **confirmed responsive layout/style issues identified via static inspection** of `src/app/globals.css`, all layout/page files, and all UI/section components across the target breakpoint ranges:
> - **Desktop/Laptop:** `1920px`, `1536px`, `1440px`, `1366px`, `1280px`, `1024px`
> - **Tablet:** `834px`, `768px` (portrait & landscape)
> - **Mobile:** `430px`, `390px`, `375px`, `360px`, `320px`

### Global Layout & Breakpoint Baseline (`src/app/globals.css:142-170`)
- `.container` overrides Tailwind's default container with `!important`:
  - `<768px`: `max-width: 100%`, `padding-inline: 16px`
  - `>=768px`: `padding-inline: 24px`
  - `>=1024px`: `padding-inline: 32px`, `max-width: 1024px`
  - `>=1280px`: `max-width: 1200px`
  - `>=1536px`: `max-width: 1280px`
- Notice that `SectionContainer` (`py-20 md:py-28 lg:py-32`) adds **160px** vertical padding per section on mobile, and subpages add `pt-24 pb-16 md:pt-32 md:pb-24` **on top of** or instead of `SectionContainer` defaults, creating excessive vertical scrolling on mobile (`320px–430px`).

### Responsive Issue Matrix

| Page/component | Viewport | Observed issue | Root cause | Severity | Recommended solution |
|---|---|---|---|---|---|
| **`Header.tsx:66-130` (`RESP-01`)** | `1024px–1279px` (Laptop / Tablet Landscape) | High risk of collision/overlap between Brand Name, centered nav links, and CTA button | `nav` is positioned `absolute left-1/2 -translate-x-1/2` inside `max-w-[1024px]` container (`px-8` leaves `960px` inner width). Longer name `"Dietitian Pallavi Sharma"` (~280px) + 5 links with `gap-8` (~440px) + `"Book your Consultation"` CTA (~260px) exceeds safe margins around centered nav | **HIGH** | Replace `absolute left-1/2` with a 3-column flex/grid layout (`justify-between` or CSS grid `1fr auto 1fr`) and adjust `gap-6 xl:gap-8` so elements never overlap |
| **`Header.tsx:66,148` (`RESP-02`)** | `320px–430px` (Mobile) | Header brand `"Dietitian Pallavi Sharma"` at `text-2xl` (24px) leaves tight room next to menu icon on `320px`; mobile sheet doesn't close/scroll-to-top when clicking `Home` while already on `/` | Brand uses fixed `text-2xl` without responsive clamp (`text-lg sm:text-xl lg:text-2xl`); mobile nav `<Link>`s omit `onClick={() => setIsOpen(false)}` and scroll-to-top | **MEDIUM** | Scale brand typography responsively (`text-lg sm:text-xl lg:text-2xl`); add `onClick` handler to mobile links to close Sheet and scroll to top on `/` |
| **`conditions/page.tsx:50-70` (`RESP-03`)** | `320px–430px` (Mobile) | Severe horizontal squeeze of accordion body text (`pl-22` = `88px` left indent + `px-6` = `48px` horizontal padding leaves only **`152px`** text width at `320px`!) and `text-2xl` heading inside trigger | `AccordionItem` uses `px-6`, trigger uses `gap-6` with `w-16 h-16` icon, and `AccordionContent` hardcodes `pl-22` without responsive prefix (`sm:pl-22`) | **HIGH** | Use `px-4 sm:px-6`, smaller icon on mobile (`w-10 h-10 sm:w-16 sm:h-16`), and `pl-0 sm:pl-22` on `AccordionContent` |
| **`CredentialsSection.tsx:58` & `Cards.tsx:102-115` (`RESP-04`)** | `320px–375px` (Mobile) & `768px–1023px` (Tablet) | At `320px`, 2 columns (`grid-cols-2 gap-6`) with `p-8` (`64px` horizontal padding per card!) leaves **~68px** inside `StatisticCard` for `text-4xl` (`1000+`, qualification string) — causing overflow/clipping or ugly mid-word wrapping; 5 cards leave 1 orphan card on row 3 (`<768px`) and row 2 (`768px–1023px`) | `grid-cols-2 md:grid-cols-4 lg:grid-cols-5` paired with fixed `p-8` and `text-4xl` in `StatisticCard` | **HIGH** | Use `grid-cols-1 sm:grid-cols-2 lg:grid-cols-5` (or 4/6 balanced layout), responsive padding `p-5 sm:p-6 lg:p-8`, and `text-2xl sm:text-3xl lg:text-4xl` |
| **`HeroSection.tsx:42,81` (`RESP-05`)** | `320px–767px` (Mobile) & `768px–1023px` (Tablet) | On mobile, `min-h-[75vh]` + `py-20` + `py-12` + `h-[400px]` pushes image/CTAs vertically; CTA buttons (`CTAButton` `px-8 h-14 text-lg`) can overflow `320px` if label is long (`whitespace-nowrap` on `Button`) | `Button` base class enforces `whitespace-nowrap`, `h-14 px-8` | **MEDIUM** | Tune mobile spacing (`py-10 md:py-20`), use fluid `aspect-[4/3]` or responsive image height on mobile, allow button text wrap or tighter mobile padding (`px-6`) |
| **`ConsultationProcessSection.tsx:18-24` (`RESP-06`)** | `768px–1279px` (Tablet / Laptop) & `320px–639px` (Mobile) | At `1024px–1279px` (`lg:grid-cols-3`), 5 steps leave an asymmetric 3+2 row; at `>=1280px` (`xl:grid-cols-5`), `w-full left-[60%]` connector line runs past card 4→5 gap cleanly only if cards match, while `StepCard` `-top-4 -left-4` badge sits outside the card box (risks clipping near container edges on `320px` if `px-4` tight) | 5-step grid lacks clean tablet/laptop symmetry; `-left-4` negative offset on mobile | **MEDIUM** | Adjust step badge placement inside/top-aligned on mobile, and balance 5-step layout at tablet/laptop (`md:grid-cols-2 lg:grid-cols-3`, centered last row or horizontal scroll/stepper) |
| **`CTABannerSection.tsx:39-51` & `Buttons.tsx:15-31` (`RESP-07`)** | `320px–430px` (Mobile) | `CTAButton` inside `<Link className="inline-block">` ignores `w-full` unless wrapper also receives `w-full`; `secondaryCta` uses `text-lg px-8 h-14` (`whitespace-nowrap`) which may crowd `320px` | `CTAButton.tsx:36` wraps `<Button>` in `<Link href={href} className="inline-block">` — passing `className="w-full sm:w-auto"` sets `w-full` on `<Button>` inside an `inline-block` `<Link>`, NOT on the `<Link>` itself! | **HIGH** | Forward full-width layout classes to the outer `<Link>`/`motion.div` wrapper in `CTAButton`, `GhostButton`, `OutlineButton` |
| **`Footer.tsx:102` (`RESP-08`)** | `320px–767px` (Mobile) | Footer links grid uses `grid-cols-2 md:grid-cols-3`, placing 3 columns into a 2-column grid on mobile (orphan 3rd column on row 2); bottom padding `pb-10` leaves `FloatingWhatsApp` (`bottom-6 right-6`) potentially overlapping copyright/social area when scrolled to bottom | Fixed `grid-cols-2` for 3 columns; no extra bottom safe clearance for floating FAB | **MEDIUM** | Use `grid-cols-1 sm:grid-cols-3` for the 3 link columns and add extra mobile bottom clearance (`pb-24 md:pb-12`) or hide/reposition FAB |
| **`FloatingWhatsApp.tsx:18` & `Providers.tsx:20` (`RESP-09`)** | All viewports (`320px–1920px`) | `Sonner <Toaster position="bottom-right" />` renders in the **exact same bottom-right corner** as `FloatingWhatsApp` (`fixed bottom-6 right-6 z-50`), colliding during form success/error/copy-link toasts | Both fixed/overlay components anchored to `bottom-right` | **MEDIUM** | Move `<Toaster>` to `top-right` or `top-center` (below sticky header) so toasts never collide with `FloatingWhatsApp` |
| **`CalWidget.tsx:19-24` & `book-consultation/page.tsx:45` (`RESP-10`)** | `320px–430px` (Mobile) | Hardcoded `min-h-[600px]` and inline `overflow: 'scroll'` on `<Cal>` creates double scrollbars / awkward trapped scroll container on `320px–390px` phones (`568px–667px` viewport height!) | Fixed `min-h-[600px]` + `overflow: 'scroll'` | **MEDIUM** | Use `overflow: 'auto'` and responsive `min-h-[520px] md:min-h-[650px]` with safe padding |
| **`blog/[slug]/page.tsx:125-144` & `ShareButtons.tsx:30-44` (`RESP-11`)** | `320px–375px` (Mobile) | `ShareButtons` renders 4 horizontal controls (`Twitter`, `LinkedIn`, `Facebook`, `Copy`) in a single non-wrapping `flex items-center gap-2` row (`ShareButtons.tsx:30`) — overflows or clips on `320px`! | Missing `flex-wrap` on `ShareButtons` container | **MEDIUM** | Add `flex-wrap` to `ShareButtons` container |
| **`Cards.tsx:84,167` & `support/page.tsx:23` (`RESP-12`)** | `320px–375px` (Mobile) | Card padding `p-8` (`64px` horizontal padding inside card + `32px` container padding = `96px` overhead, leaving `224px` at `320px`) makes headings and `CTAButton` (`Read More` + arrow + `px-8`) overly tight on `320px` | Uniform `p-8` across all breakpoints without `p-5 sm:p-6 lg:p-8` | **MEDIUM** | Adopt responsive card padding (`p-5 sm:p-6 lg:p-8`) across `Cards.tsx`, `ContactForm.tsx`, `support/page.tsx`, `CTABannerSection.tsx` |
| **`WhyChooseMeSection.tsx:48` (`RESP-13`)** | `320px–767px` (Mobile) | Image container hardcoded `h-[500px]` on mobile, consuming nearly a full phone screen height | Fixed `h-[500px]` instead of `aspect-[4/3]` or `h-[300px] sm:h-[400px] lg:h-[650px]` | **LOW** | Use responsive aspect ratio / height so mobile users don't scroll past a 500px image block |

---

## 12. Content and Information Architecture

### Current Pages & User Journey
1. **Top-Level Navigation (5 items + CTA):** `Home` → `Services` → `Success Stories` → `Blog` → `Contact Us` + `Book your Consultation` CTA.
2. **Unlinked / Secondary Discovery Routes:**
   - `/conditions` is **not** in the header or footer navigation fallbacks (only reachable via sitemap or manual URL, though conditions appear on the homepage and service detail pages).
   - `/support` (Technical Support) is in Footer → Contact & Support.
   - `/privacy-policy` and `/terms` are served via catch-all `/[slug]` if created in Sanity `page` documents.
3. **Personal Brand Repositioning Assessment:**
   - The previous removal of `/about` left **no dedicated place** for Dietitian Pallavi Sharma's personal story, clinical philosophy, credentials, and photo except `WhyChooseMeSection` and `CredentialsSection` on the homepage.
   - To position the site around an individual trusted clinician rather than a faceless brand, the homepage needs an explicit **Personal Professional Introduction / Clinical Philosophy** anchor above the fold and in the mid-page narrative, plus a clear decision on whether `/about` (or an `#about` / `/meet-pallavi` section) should exist or remain consolidated on the homepage.
   - Multiple pages end with `CTABannerSection` driving toward `/book-consultation` (primary) and WhatsApp (secondary on homepage). That conversion funnel is clean and consistent, once Cal.com and WhatsApp configurations are verified.

---

## 13. Third-Party Integrations

### 1. Web3Forms (`/contact` & `/support`)
- **Files:** `src/hooks/useWeb3Forms.ts`, `src/components/shared/ContactForm.tsx`, `src/components/shared/SupportForm.tsx`, `src/app/(frontend)/contact/page.tsx`, `src/app/(frontend)/support/page.tsx`.
- **Behavior:** Server pages pass `process.env.WEB3FORMS_ACCESS_KEY || ''` as props into client components, which POST `FormData` directly from the browser to `https://api.web3forms.com/submit`.
- **Validation & States:** Custom client-side blur/submit validation (`required`, basic email regex), loading spinner (`Loader2`), Sonner toast feedback, and hidden `<input type="checkbox" name="botcheck" />` honeypot.
- **Findings (`INT-01` — `MEDIUM`):**
  - If `WEB3FORMS_ACCESS_KEY` is missing in an environment, `accessKey` silently passes `""` (no clear user-facing fallback error until Web3Forms rejects it).
  - Duplicated validation/touched/error boilerplate between `ContactForm.tsx` and `SupportForm.tsx`, and inconsistent input/button styling between the two forms.
  - No server-side proxy or CAPTCHA/Turnstile (relies on Web3Forms `botcheck` honeypot).

### 2. Cal.com (`/book-consultation`)
- **Files:** `src/components/shared/CalWidget.tsx`, `src/app/(frontend)/book-consultation/page.tsx`.
- **Behavior:** Reads `settings?.calcomUrl || process.env.CALCOM_LINK || ''`, strips origin if full URL via `new URL(calcomUrl).pathname`, and renders `<Cal calLink={parsedCalLink} />` (`@calcom/embed-react`). Falls back to `pageData?.unavailableMessage` if empty.
- **Findings (`INT-02` — `MEDIUM`):**
  - `CalWidget.tsx:11` hardcodes `brandColor: '#2D3748'` (dark slate) instead of the design system primary `#507D2A` (or a neutral/brand token).
  - External CTA links (Header CTA, Hero CTA, CTABanner CTA) consistently route to `/book-consultation`, keeping booking centralized.
  - On mobile, `min-h-[600px]` + `overflow: 'scroll'` can cause nested scrolling issues (`RESP-10`).

### 3. WhatsApp (`FloatingWhatsApp`, Homepage `CTABannerSection`, `/book-consultation`, `/contact`)
- **Files:** `src/components/global/FloatingWhatsApp.tsx`, `src/app/(frontend)/page.tsx`, `src/app/(frontend)/book-consultation/page.tsx`, `src/app/(frontend)/contact/page.tsx`.
- **Findings (`INT-03` — `MEDIUM`):**
  - WhatsApp URL construction (`https://wa.me/${number}?text=...`) is **duplicated in 3 places** (`FloatingWhatsApp.tsx:6-7`, `page.tsx:29-31`, `book-consultation/page.tsx:19-20`), all using placeholder fallback `"1234567890"`.
  - `CTABannerSection.tsx:40-50` renders WhatsApp link using Next `<Link href={...}>` **without** `target="_blank" rel="noopener noreferrer"`, whereas `FloatingWhatsApp.tsx` and `book-consultation/page.tsx` open in a new tab (`target="_blank"`).
  - `whatsappNumber` is not stripped of `+`, spaces, or dashes if entered inaccurately in Sanity (even though field description asks for no `+`).

### 4. Unimplemented Analytics Integrations (`INT-04` — `LOW`)
- `.env.local` and `README.md` define `NEXT_PUBLIC_GA_ID` and `NEXT_PUBLIC_CLARITY_ID`, and `Providers.tsx:18` has a comment placeholder, but **neither Google Analytics nor Microsoft Clarity is loaded anywhere in code**.

---

## 14. Deployment and Environment Audit

### Findings

- **Finding ID:** `DEPLOY-01` | **Severity:** `HIGH` | **Status:** Confirmed / Manual Verification Required  
  **Description:** Shared Sanity dataset risk across Production and Vercel Preview/Development deployments.  
  **Evidence:** `.env.local` defines `NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_DATASET`, `NEXT_PUBLIC_SANITY_API_VERSION`, `SANITY_API_WRITE_TOKEN`, `SANITY_REVALIDATE_SECRET`, `WEB3FORMS_ACCESS_KEY`, `NEXT_PUBLIC_GA_ID`, `NEXT_PUBLIC_CLARITY_ID`, `CALCOM_LINK` (values intentionally omitted). No `vercel.json` or separate staging dataset config exists locally.  
  **Risk:** When `redesign/pallavi-professional` is pushed to GitHub and generates Vercel Preview deployments, those previews will read from the **same Sanity dataset** as `main` (production) unless `NEXT_PUBLIC_SANITY_DATASET` is overridden per Vercel environment to a dedicated `staging` / `redesign` dataset. Editing Sanity content for Pallavi Sharma in the shared dataset would leak onto the live site before approval.  
  **Recommended Action:** Create a separate Sanity dataset (e.g., `staging` or `redesign`) cloned from `production` for `redesign/pallavi-professional` Vercel Preview & local `.env.local`, or defer live CMS content mutations until cutover.

- **Finding ID:** `DEPLOY-02` | **Severity:** `HIGH` | **Status:** Confirmed  
  **Description:** `NEXT_PUBLIC_SITE_URL` is missing from `.env.local` and `README.md`, causing `layout.tsx`, `sitemap.ts`, and `robots.ts` to default to `https://www.yourdomain.com`.  
  **Evidence:** `.env.local` key inspection showed no `NEXT_PUBLIC_SITE_URL`; `src/app/(frontend)/layout.tsx:42`, `src/app/sitemap.ts:6`, `src/app/robots.ts:4`.  
  **Recommended Action:** Add `NEXT_PUBLIC_SITE_URL` to `.env.local`, `.env.example`, and Vercel Production/Preview environment variables (or read `VERCEL_URL` / `VERCEL_PROJECT_PRODUCTION_URL` fallback).

- **Finding ID:** `DEPLOY-03` | **Severity:** `LOW` | **Status:** Confirmed  
  **Description:** `.env.example` referenced in `README.md:35-38` does not exist in the repository, and `README.md:42-44` documents wrong Sanity env variable names (`SANITY_PROJECT_ID` instead of `NEXT_PUBLIC_SANITY_PROJECT_ID`, which `sanity.cli.ts:6-7` strictly requires).  
  **Evidence:** `git ls-files`, `README.md:35-49`, `sanity.cli.ts:6-7`.

### Manual Verification Required (Vercel & Sanity Dashboards)
- Verify Vercel Project Settings → Git Production Branch (`main`) vs Preview Branches (`redesign/pallavi-professional`).
- Verify Vercel Environment Variables separated by scope (`Production` vs `Preview` vs `Development`), especially `NEXT_PUBLIC_SANITY_DATASET`, `NEXT_PUBLIC_SITE_URL`, `SANITY_REVALIDATE_SECRET`, `WEB3FORMS_ACCESS_KEY`.
- Verify Sanity Manage → API → CORS Origins includes production domain, Vercel preview domain(s), and `http://localhost:3000` (with credentials if Studio login requires it).
- Verify Sanity Manage → API → Webhooks points to `https://<production-domain>/api/revalidate` with matching `SANITY_REVALIDATE_SECRET`.

---

## 15. SEO, Accessibility, Performance, and Security

### SEO
- **`SEO-01` (`HIGH`):** `sitemap.ts` fetches `successStories` in `sitemapQuery` (`queries.ts:378`), yet `src/app/sitemap.ts` **never emits** `/success-stories`, `/success-stories/[slug]`, or `/support`! Also `conditions` from `sitemapQuery` are never emitted as individual routes (correctly, since no `/conditions/[slug]` route exists), and `metadataBase` falls back to `https://www.yourdomain.com`.
- **`SEO-02` (`HIGH`):** Zero JSON-LD structured data (`schema.org/Person`, `Dietitian` / `MedicalBusiness`, `BlogPosting`, `FAQPage`, `BreadcrumbList`) exists anywhere in `src/`.
- **`SEO-03` (`MEDIUM`):** Zero per-route canonical URLs (`alternates: { canonical: ... }`) on pages, and `generateMetadata()` in subpages (`services`, `services/[slug]`, `conditions`, `blog`, `blog/[slug]`, `[slug]`, `success-stories/[slug]`) omit `openGraph` image overrides (they don't pass `seo.ogImage` or `post.mainImage` / `service.image` to `openGraph.images`).
- **`SEO-04` (`MEDIUM`):** `robots.ts` disallows `/studio/` and `/api/`, which is correct. Wait — `/studio` itself works, and disallowing `/studio/` blocks crawlers.

### Accessibility (WCAG 2.2 AA Inspection)
- **`A11Y-01` (`HIGH` — Confirmed):** **Nested `<main>` landmarks on 9 routes.** `src/app/(frontend)/layout.tsx:105` defines `<main id="main-content">`, and `services/page.tsx`, `services/[slug]/page.tsx`, `conditions/page.tsx`, `blog/page.tsx`, `blog/[slug]/page.tsx`, `contact/page.tsx`, `book-consultation/page.tsx`, `success-stories/page.tsx`, `success-stories/[slug]/page.tsx`, and `[slug]/page.tsx` each render a second `<main>` inside it (violates HTML5 landmark uniqueness / WCAG 1.3.1 & 2.4.1).
- **`A11Y-02` (`HIGH` — Confirmed):** **Missing `<h1>` on 7+ pages.** `SectionHeading.tsx:30` hardcodes `<h2>`, and `services/page.tsx`, `conditions/page.tsx`, `blog/page.tsx`, `contact/page.tsx`, `book-consultation/page.tsx`, `success-stories/page.tsx`, `[slug]/page.tsx` all use `<SectionHeading>` for their primary hero heading, resulting in pages with no `<h1>` (WCAG 1.3.1 / 2.4.6).
- **`A11Y-03` (`MEDIUM` — Confirmed):** `Header.tsx:78` hardcodes `aria-label="BRAND NAME - Home"`, mismatching visible brand text; `Footer.tsx:82` labels `"X"` link as `aria-label="Twitter"`.
- **`A11Y-04` (`MEDIUM` — Inferred):** Potential color-contrast risks in `globals.css`:
  - `--muted-foreground: #718096` on `--background: #FAF9F6` or `--muted: #F3F0EB` (`text-sm text-muted-foreground/80` in `Footer.tsx:208,235` lowers opacity further to 80%, likely failing 4.5:1 AA contrast!).
  - `--secondary: #D4B895` with white or muted text, and `bg-[#25D366]` (`FloatingWhatsApp`) with white SVG icon.
- **`A11Y-05` (`LOW` — Confirmed):** `Providers.tsx:16` wraps app in `<MotionConfig reducedMotion="user">` and `HeroSection`, `CredentialsSection`, `WhyChooseMeSection`, `ConditionsTreatedSection`, `ServicesPreviewSection` check `useReducedMotion()` — good! However, `Timeline.tsx` and `BlogSearch.tsx` and CSS `transition-*` / `animate-pulse` don't explicitly guard reduced motion (note `MotionConfig reducedMotion="user"` covers Framer Motion transform animations globally).
- **`A11Y-06` (`LOW` — Confirmed):** `Header.tsx:100,164` uses CSS focus rings (`focus-visible:ring-2`), `SkipLink.tsx` moves focus target to `#main-content`, and `ContactForm`/`SupportForm` use `aria-invalid`, `aria-describedby`, and `role="alert"`. Good baseline!

### Performance
- **`PERF-01` (`LOW` — Confirmed):** `Manrope` is loaded cleanly via `next/font/google` (`display: "swap"`, single weight axis variable font).
- **`PERF-02` (`MEDIUM` — Inferred):** Homepage sections (`HeroSection`, `CredentialsSection`, `WhyChooseMeSection`, `ConditionsTreatedSection`, `ServicesPreviewSection`) are all `"use client"` components importing `framer-motion` solely for entrance/hover reveals, increasing client JS bundle size on the landing page. Additionally, `Footer.tsx` was converted to `"use client"` solely for `usePathname()` scroll-to-top detection.
- **`PERF-03` (`MEDIUM` — Inferred):** `SanityImage.tsx` passes `sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"` for all `fill` images even when full-bleed or small 48px icons (`condition.icon`), causing suboptimal `srcset` sizing if `cdn.sanity.io` is enabled.

### Security
- **`SEC-01` (`CRITICAL` — Confirmed via `npm audit --omit=dev`):** Production dependency tree has **51 vulnerabilities (28 moderate, 20 high, 3 critical)**:
  - **Critical:** `next` `16.0.0 - 16.4.4` (installed `16.3.0`) — RCE on Windows-hosted servers (`GHSA-p293-qw3h-jr36`), Image Optimization AVIF RCE (`GHSA-2xp9-vwfh-vxw4`), `next/og` RCE (`GHSA-vcvr-r3jv-pc5j`), `use cache` Draft Mode leak (`GHSA-3w37-wq28-93x7`), SSG/ISR cache poisoning (`GHSA-4jqv-mc3x-m676`).
  - **Critical:** `cross-spawn` `7.0.0 - 7.1.0` (`GHSA-ghv9-86vm-4v8m`, `GHSA-m6qr-m48x-3xhh`, `GHSA-w3gc-668g-rf8f`).
  - **Critical:** `proxy-addr` `1.1.0 - 2.0.7` (`GHSA-jqcg-44mw-7w3h`).
  - **High/Moderate:** Transitive vulnerabilities via `sanity`/`@sanity/cli`/`@sanity/vision`/`next-sanity` (`adm-zip`, `undici`, `ws`, `vite`, `@hono/node-server`, `@modelcontextprotocol/sdk`, `zod`).
- **`SEC-02` (`MEDIUM` — Confirmed):** `Header.tsx` and `Footer.tsx` pass CMS `link.href` directly to Next `<Link href={safeHref}>` without checking for unsafe URI schemes (`javascript:`, `data:`).
- **`SEC-03` (`LOW` — Confirmed):** No hardcoded secrets found in tracked source files. `WEB3FORMS_ACCESS_KEY` is passed to client components by design (Web3Forms access keys are public client tokens).

---

## 16. Code Quality and Technical Debt

| ID | Category | Finding | Location | Severity |
|---|---|---|---|---|
| `DEBT-01` | Unused Component | `Timeline.tsx` is orphaned dead code left after `/about` removal | `src/components/sections/about/Timeline.tsx` | LOW |
| `DEBT-02` | Unused Export | `GhostButton` is defined and exported but never imported anywhere | `src/components/shared/Buttons.tsx:51-71` | LOW |
| `DEBT-03` | Unused Dependencies / Empty Dirs | Empty root folders `dietitian-website/` and `sanity/`; unused boilerplate SVGs (`public/*.svg`) | Project root, `public/*.svg` | LOW |
| `DEBT-04` | Missing Declared Script Deps | `scripts/seed.ts` imports `uuid` and `dotenv`, `scripts/update-navigation.ts` imports `dotenv`, `sanity.cli.ts` imports `dotenv` — none declared in `package.json` | `package.json`, `scripts/*.ts`, `sanity.cli.ts` | LOW |
| `DEBT-05` | Lint Failures | `require('crypto')` triggers `@typescript-eslint/no-require-imports` error; unused `ArrowRight` import in `Cards.tsx:6` | `scripts/update-navigation.ts:38`, `src/components/shared/Cards.tsx:6` | MEDIUM |
| `DEBT-06` | Disabled Type Safety | `eslint.config.mjs:18` disables `@typescript-eslint/no-explicit-any`; widespread `any` across pages and components | `eslint.config.mjs`, `layout.tsx`, `page.tsx`, `Header.tsx`, `Footer.tsx` | MEDIUM |
| `DEBT-07` | Duplicated Logic & UI | Contact/Support forms duplicate validation state and use inconsistent input/button styles; WhatsApp URL builder duplicated 3×; PortableText rendered via raw `next-sanity` `<PortableText>` in 3 places instead of `<PortableTextRenderer>` | `ContactForm.tsx`, `SupportForm.tsx`, `WhyChooseMeSection.tsx`, `FAQSection.tsx`, `success-stories/[slug]/page.tsx` | MEDIUM |
| `DEBT-08` | Outdated Docs & TypeGen | `README.md`, `sanity.types.ts`, `schema.json`, and `scripts/seed.ts` do not match current codebase/schemas | `README.md`, `sanity.types.ts`, `schema.json`, `scripts/seed.ts` | MEDIUM |
| `DEBT-09` | Minor Quirks | Double `console.log` in `seed.ts:571-572`; unused `ArrowRight` in `Cards.tsx`; `success-stories/[slug]/page.tsx` uses `toLocaleDateString` while blog uses `date-fns` `format`; `BlogCard` crashes if `date` is falsy/invalid (`new Date(date)`) | `Cards.tsx:170`, `scripts/seed.ts:571-572`, `success-stories/[slug]/page.tsx:82` | MEDIUM |

---

## 17. Baseline Verification Results

| Check | Command | Exit Code | Result | Errors / Warnings | Impact & Recommended Action |
|---|---|---|---|---|---|
| **TypeScript** | `npx tsc --noEmit` | `0` | **Pass** | 0 errors (relies on permissive `any` in several files) | Safe baseline; replace `any` with regenerated `sanity.types.ts` during implementation |
| **ESLint** | `npm run lint` | `1` | **Fail** | **1 error** (`scripts/update-navigation.ts:38` `require()`), **1 warning** (`src/components/shared/Cards.tsx:6` unused `ArrowRight`) | Fix both before Husky `lint-staged` / CI enforcement |
| **Production Build** | `npm run build` | `0` | **Pass** | Compiled in `15.5s`, TS `7.7s`, 19/19 static pages generated | Confirms build integrity and live Sanity connectivity; reveals excessive static prerendering without cache tags |
| **Automated Tests** | *(none configured)* | N/A | **None** | No test runner (`vitest`/`jest`/`playwright`) installed | Add smoke/E2E & responsive regression checks in Milestone 5 |
| **Security Audit** | `npm audit --omit=dev` | `1` | **Vulnerabilities Found** | **51 total** (28 moderate, 20 high, **3 critical** incl. `next@16.3.0`) | Upgrade `next` (`>=16.4.5` or latest patched 16.x) and run safe dependency updates after user approval |

---

## 18. Identified Risks and Blockers

1. **Shared Sanity Dataset Pollution (`HIGH`):** Editing Sanity content for Dietitian Pallavi Sharma before configuring a separate staging/redesign dataset will alter the live production Vercel deployment immediately.
2. **Missing `next.config.ts` `cdn.sanity.io` Remote Pattern (`CRITICAL`):** Adding Pallavi Sharma's photos to Sanity will crash `next/image` rendering unless `cdn.sanity.io` is configured.
3. **Broken ISR Revalidation (`HIGH`):** Static pages (`○`) lack cache tags and `/api/revalidate` uses deprecated Next 16 `revalidateTag` signature.
4. **Missing Personal Bio & Visual Assets (`CRITICAL BLOCKER`):** No verified portrait photographs, exact credential wording, registration numbers, consultation process details, clinic location/online-only policy, or final domain (`NEXT_PUBLIC_SITE_URL`) exist in the repo.
5. **Unpatched `next@16.3.0` Vulnerabilities (`CRITICAL`):** Production Next.js version has critical CVEs (`16.0.0 - 16.4.4`).
6. **Live Visual Testing Unavailable (`MEDIUM`):** Responsive behavior at exact pixel widths has not been visually verified in a live browser yet.

---

## 19. Prioritized Recommendations

1. **[CRITICAL]** Approve upgrading `next` (patched `16.x`) and fixing `next.config.ts` (`images.remotePatterns` for `cdn.sanity.io`) + `NEXT_PUBLIC_SITE_URL`.
2. **[CRITICAL]** Decide Sanity dataset isolation strategy (`staging`/`redesign` dataset vs production) before touching any CMS records.
3. **[CRITICAL]** Gather verified professional assets & copy from Dietitian Pallavi Sharma (photos, exact credentials, bio, contact details, legal owner info, domain).
4. **[HIGH]** Fix ISR caching (`tags` in `sanityFetch` + Next 16 `revalidateTag(tag, 'max')` in `/api/revalidate`).
5. **[HIGH]** Fix Sanity Studio desk (`structure.ts` missing pages), `navigationQuery` (`footerLegal`), and regenerate `sanity.types.ts`.
6. **[HIGH]** Establish the responsive design system and refactor layout bugs (`Header` flex/grid replacing `absolute left-1/2`, `conditions` accordion mobile padding, `Cards` responsive padding, `CTAButton` width forwarding, single `<main>` + proper `<h1>` hierarchy, Toaster position vs `FloatingWhatsApp`).
7. **[MEDIUM]** Unify forms, WhatsApp URL builder, PortableText rendering, metadata/JSON-LD SEO, and clean up dead code/lint errors.

---

## 20. Proposed Five-Milestone Roadmap

### Milestone 1 — Professional Identity & Design Foundation
- **Objective:** Establish Dietitian Pallavi Sharma's visual identity, verified typography/color/spacing tokens, personal branding fallbacks, security baseline, and environment/CMS separation.
- **Scope:** Patch `next` critical vulnerabilities (with approval), add `cdn.sanity.io` `remotePatterns` in `next.config.ts`, set up `NEXT_PUBLIC_SITE_URL` + `.env.example`, define responsive design tokens & container/typography scale in `globals.css`, replace generic `"BRAND NAME"` / `"Dietitian Name"` / collective `"we/us"` fallbacks, replace Footer 2-letter social text with crisp icons, fix `Header` `aria-label` & logo support, fix `manifest.ts` & OG image fallback, and isolate Sanity `staging` dataset if approved.
- **Affected Files & Components:** `package.json`, `next.config.ts`, `.env.example`, `src/app/globals.css`, `src/app/(frontend)/layout.tsx`, `src/app/manifest.ts`, `src/components/global/Header.tsx`, `src/components/global/Footer.tsx`, `src/components/global/Providers.tsx`, `src/components/shared/Buttons.tsx`, `sanity.config.ts`.
- **Dependencies:** User approval for Next.js upgrade, dataset isolation decision, verified brand details, logo/favicon/OG image.
- **Implementation Priorities:** 1) Security & `next.config.ts` image fix, 2) Dataset separation, 3) Design tokens & personal identity baseline.
- **Risks:** Breaking Tailwind v4 token mappings or `CalWidget`/Sonner theme colors if CSS vars shift carelessly; Sanity dataset mix-up.
- **Acceptance Criteria:** `cdn.sanity.io` images render cleanly; zero `"BRAND NAME"` / `"Dietitian Name"` strings remain; critical Next.js CVEs resolved; production and redesign CMS environments cleanly separated.
- **Expected Outcome:** A secure, personally branded foundation ready for page-level redesigns.

### Milestone 2 — Homepage Redesign
- **Objective:** Reposition the homepage around Dietitian Pallavi Sharma with balanced visual hierarchy, real professional photography, and responsive section grids.
- **Scope:** Redesign `HeroSection` (portrait + personal headline + fix `secondaryCta` hardcoded icon), `CredentialsSection` (balanced grid avoiding 5-card orphan & mobile text squeeze), `WhyChooseMeSection` (personal introduction, `PortableTextRenderer`, responsive image proportions), `ConsultationProcessSection` (balanced tablet/desktop stepper), `ServicesPreviewSection`, `ConditionsTreatedSection`, `SuccessStoriesSection`, `TestimonialsSection`, `BlogPreviewSection`, `FAQSection`, and `CTABannerSection` (add `target="_blank"` on external WhatsApp links + shared WhatsApp helper).
- **Affected Files & Components:** `src/app/(frontend)/page.tsx`, `src/components/sections/homepage/*`, `src/components/shared/Cards.tsx`, `src/components/shared/SuccessStoryCard.tsx`, `src/components/shared/SectionContainer.tsx`, `src/components/shared/SectionHeading.tsx`.
- **Dependencies:** Milestone 1 tokens & `next.config.ts`, plus Pallavi Sharma's verified bio, credentials, and photography.
- **Implementation Priorities:** 1) Above-the-fold Hero + personal authority, 2) Credentials/Why-Choose-Me layout balance, 3) Cards & CTA consistency.
- **Risks:** Changing Sanity `homepage` section `_type` names without migration would break live Sanity homepage data — preserve schema `_type` keys and extend additively.
- **Acceptance Criteria:** Homepage feels unmistakably authored around Dietitian Pallavi Sharma, uses `<h1>` properly, has zero `[Professional Placeholder Image]` boxes, and cleanly adapts across desktop/tablet/mobile grids.
- **Expected Outcome:** High-trust personal clinician landing experience.

### Milestone 3 — Professional Pages & CMS Content
- **Objective:** Upgrade Sanity CMS integrity, expose all page singletons, fix on-demand ISR revalidation, and polish secondary routes (`/services`, `/conditions`, `/success-stories`, `/blog`, `/contact`, `/support`, `/book-consultation`, `/[slug]`).
- **Scope:** Fix `src/sanity/structure.ts` (`servicesPage`, `conditionsPage`, `blogPage`), add `footerLegal` to `navigationQuery`, add cache `tags` to all `sanityFetch` calls + Next 16 `revalidateTag(tag, 'max')` in `/api/revalidate`, regenerate `schema.json` & `sanity.types.ts`, eliminate nested `<main>` tags and missing `<h1>`s across all pages, harmonize `ContactForm` & `SupportForm` UI/validation, move hardcoded `success-stories/[slug]` CTA to CMS, update `CalWidget` brand color, add `generateStaticParams` to `[slug]` & `success-stories/[slug]`, and update Studio content for Pallavi Sharma.
- **Affected Files & Components:** `src/sanity/structure.ts`, `src/sanity/lib/queries.ts`, `src/sanity/lib/client.ts`, `src/app/api/revalidate/route.ts`, `sanity.types.ts`, `schema.json`, all route `page.tsx` files, `ContactForm.tsx`, `SupportForm.tsx`, `CalWidget.tsx`, `useWeb3Forms.ts`.
- **Dependencies:** Milestone 1 & 2; user confirmation on schema/content edits (e.g., whether to add a dedicated profile/about route or keep homepage-only).
- **Implementation Priorities:** 1) Studio desk & ISR revalidation, 2) Semantic HTML (`<main>`, `<h1>`) & form consistency, 3) CMS copy/schema refinements.
- **Risks:** Editing Sanity document types without additive migrations; removing `notFound()` fallbacks inconsistently.
- **Acceptance Criteria:** Every CMS singleton is editable in Studio, publishing in Studio revalidates affected Next.js pages, `sanity.types.ts` matches schemas with zero `aboutPage`/`medicalDisclaimer` leftovers, and all pages render a single `<main>` and valid `<h1>`.
- **Expected Outcome:** Complete, reliable CMS-to-frontend content pipeline and cohesive subpages.

### Milestone 4 — Responsive Design & Global UX Refinement
- **Objective:** Deliver an intentionally crafted responsive experience across Desktop (`1920–1024`), Tablet (`834–768`), and Mobile (`430–320`) viewports, plus WCAG 2.2 AA compliance.
- **Scope:** Refactor `Header.tsx` away from `absolute left-1/2` to collision-free flex/grid layout across `1024px–1920px` + mobile sheet close/scroll behavior, fix `conditions/page.tsx` `pl-22` mobile accordion squeeze, fix `ShareButtons.tsx` wrapping on `320px`, fix `Footer.tsx` 3-column mobile layout and bottom FAB spacing, move `Toaster` out of `FloatingWhatsApp`'s bottom-right corner, fix `CalWidget` mobile height/scrolling, fix `CTAButton` full-width wrapper forwarding, and verify color contrast (`--muted-foreground`, `Footer` opacity).
- **Affected Files & Components:** `src/components/global/Header.tsx`, `Footer.tsx`, `FloatingWhatsApp.tsx`, `Providers.tsx`, `src/components/shared/Buttons.tsx`, `ShareButtons.tsx`, `CalWidget.tsx`, `src/app/(frontend)/(marketing)/conditions/page.tsx`, `src/app/globals.css`.
- **Dependencies:** Milestones 1–3 complete so final content lengths (e.g., `"Dietitian Pallavi Sharma"`) are tested.
- **Implementation Priorities:** 1) Navigation & above-the-fold mobile usability, 2) Accordion/cards/forms at `320px–375px`, 3) Fixed-element overlap & contrast.
- **Risks:** Unintended layout shifts when altering `.container` or `SectionContainer` spacing.
- **Acceptance Criteria:** Zero horizontal overflow (`scrollWidth <= innerWidth`) across all 13 target viewports (`1920px` down to `320px`), zero navbar collisions at `1024px–1280px`, accessible touch targets (`>=44×44px` or compliant inline spacing), and AA text contrast.
- **Expected Outcome:** Polished multi-device UX verified across real viewports.

### Milestone 5 — Testing, Cleanup & Production Readiness
- **Objective:** Validate SEO, performance, security, code cleanliness, and deployment readiness prior to merging `redesign/pallavi-professional` to `main`.
- **Scope:** Remove dead code (`Timeline.tsx`, `GhostButton`, unused `public/*.svg`, empty `dietitian-website/` & `sanity/` dirs), fix ESLint errors/warnings, clean/archive `scripts/seed.ts` & `scripts/update-navigation.ts`, declare missing script dependencies (`dotenv`, `uuid` if scripts retained), update `README.md`, add `/success-stories` + `/success-stories/[slug]` + `/support` to `sitemap.ts`, add JSON-LD structured data (`Person` / `Dietitian`, `BlogPosting`, `FAQPage`) and canonical URLs, run full browser viewport & Lighthouse/axe checks, and verify Vercel/Sanity CORS/Webhook production cutover checklist.
- **Affected Files & Components:** `src/app/sitemap.ts`, `src/app/(frontend)/layout.tsx`, `scripts/*`, `README.md`, `package.json`, `public/*`, `src/components/sections/about/Timeline.tsx` (removal), `src/components/shared/Buttons.tsx`.
- **Dependencies:** Milestones 1–4 complete; live Chrome browser available for visual/Lighthouse verification; production URL & analytics IDs confirmed.
- **Implementation Priorities:** 1) SEO (`sitemap.ts`, canonicals, JSON-LD), 2) Code/lint cleanup, 3) Full browser/build/accessibility QA.
- **Risks:** Cutting over `main` before production Sanity content and webhook secret are verified.
- **Acceptance Criteria:** `npx tsc --noEmit`, `npm run lint`, `npm run build`, and `npm audit --omit=dev` (zero critical/high runtime issues) all pass; live visual responsive check completed at all 13 viewports; Lighthouse & WCAG AA checks pass; zero stale references remain.
- **Expected Outcome:** Production-ready repository ready for merge and live launch.

---

## 21. Decisions Requiring User Approval

1. **Sanity Dataset Isolation:** Should we create a separate `staging` / `redesign` Sanity dataset for `redesign/pallavi-professional` (recommended) so live production visitors do not see work-in-progress content edits?
2. **Verified Professional Information & Assets:** Please provide Dietitian Pallavi Sharma's exact:
   - Preferred display name & title (e.g., `"Dietitian Pallavi Sharma"` vs `"Dt. Pallavi Sharma"` vs `"Pallavi Sharma, Clinical Dietitian"`)
   - Verified qualifications, registrations, certifications, years of experience, and patient count (or whether to remove unverified stat cards)
   - Professional portrait(s), optional logo/monogram, favicon, and OG image
   - Official contact phone, WhatsApp number, email, clinic/practice address (or `"100% Online Consultations"`), business hours, support email, social media handles, and Cal.com booking URL
   - Official production domain (`NEXT_PUBLIC_SITE_URL`) and legal entity name for Privacy Policy / Terms & Conditions
3. **Standalone Profile / About Route:** Keep the About page permanently redirected to `/` (with Pallavi Sharma's bio featured prominently on the homepage) OR introduce a dedicated professional profile section/page?
4. **Conditions Page Visibility:** Should `/conditions` be added to header/footer navigation or remain linked only from homepage/services/sitemap?
5. **Security & Dependency Upgrades:** Approve upgrading `next` (`16.3.0` -> latest patched `16.x`) and fixing transitive production vulnerabilities via `npm audit`.
6. **Analytics Activation:** Confirm whether Google Analytics (`NEXT_PUBLIC_GA_ID`) and Microsoft Clarity (`NEXT_PUBLIC_CLARITY_ID`) should be wired into `Providers.tsx` during the redesign.
7. **Contact Page `socialHighlightText`:** Remove the orphaned `socialHighlightText` field from `contactPage.ts` schema (since the social section was removed from Contact UI) or keep it unused?
8. **Navigation Scope on Redesign:** Confirm whether Header links (`Home`, `Services`, `Success Stories`, `Blog`, `Contact Us`) and Footer columns stay identical structurally.

---

## 22. Final Audit Conclusion

The repository has a solid foundational Next.js App Router + Sanity CMS structure, clean Tailwind CSS v4 styling tokens, working Web3Forms and Cal.com/WhatsApp integrations, and a passing production build. However, **it is not yet ready for direct visual redesign or live content updates** until three foundational issues are addressed: (1) protecting the live site via Sanity dataset isolation and fixing `next.config.ts` image domains + Next.js 16 ISR cache revalidation, (2) resolving critical security advisories in `next@16.3.0`, and (3) obtaining Dietitian Pallavi Sharma's verified professional identity, assets, and layout decisions. Proceeding sequentially through Milestones 1–5 will modernize both the personal professional brand and the multi-device responsive system without disrupting existing CMS data or production stability.
