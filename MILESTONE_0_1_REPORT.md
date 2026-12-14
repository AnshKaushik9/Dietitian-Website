# Milestone 0.1 Report — Sanity Dataset & Environment Isolation

**Date:** 2026-12-14  
**Active Git Branch:** `redesign/pallavi-professional`  
**Audit Reference:** [PROJECT_AUDIT.md](./PROJECT_AUDIT.md)  
**Sanity Project ID:** `s0uvst2m`  

> **Security Notice:** No authentication tokens, API keys, secrets, or confidential content values are included in this report.

---

## 1. Executive Summary

Local Sanity dataset isolation has been **established** for the `redesign/pallavi-professional` branch without modifying the `production` dataset, `main` branch, schemas, UI, or dependencies:

1. A full local archive backup of the `production` dataset (112 non-system documents including drafts + 1 image asset) was exported to a location **outside** the Git repository.
2. The empty `development` dataset (previously containing only 12 Sanity system documents) was populated via `npx sanity dataset import` without overwrite flags, achieving an exact 1:1 parity match (125 total raw documents, 0 broken references).
3. Local `.env.local` was updated to `NEXT_PUBLIC_SANITY_DATASET=development` while preserving all other environment variables and confirming `.env.local` is ignored by Git.
4. `npx tsc --noEmit` (exit `0`), `npm run build` (exit `0`, 19/19 routes), and `npm run dev` startup all succeeded against `development`.

**Complete environment isolation is NOT yet finalized** because **Vercel Preview environment variable overrides**, **Sanity dataset-scoped webhooks**, and **live browser verification of `/studio`** still require manual configuration/verification.

---

## 2. Git Branch Verification

- **Active Branch:** `redesign/pallavi-professional` (verified via `git branch --show-current`)
- **`main` Branch Status:** Untouched at commit `3ec4f914adcb74bc31c6beff39fd522b8adafaa8` (`remotes/origin/main`)
- **Working Tree Changes (tracked files):** None (`git status --short` shows only untracked `PROJECT_AUDIT.md` and `MILESTONE_0_1_REPORT.md`; `.env.local` is ignored via `.gitignore`).
- **No commits, pushes, merges, or deployments were performed.**

---

## 3. Original Dataset Configuration

Before Milestone 0.1 changes:
- **`.env.local`:** `NEXT_PUBLIC_SANITY_DATASET=production`, `NEXT_PUBLIC_SANITY_API_VERSION=2025-01-01`
- **`SANITY_REVALIDATE_SECRET` in `.env.local`:** Present as an empty key (`len=0`) — flagged for manual webhook security configuration.
- **Hardcoded Production Dataset Audit:** Verified via `git grep` across `src/`, `sanity.config.ts`, `sanity.cli.ts`, and `next.config.ts` that **no silent `'production'` fallback exists**:
  - `src/sanity/env.ts` strictly enforces `assertValue(process.env.NEXT_PUBLIC_SANITY_DATASET || process.env.SANITY_DATASET, ...)`.
  - `sanity.config.ts`, `src/sanity/lib/client.ts`, and `src/sanity/lib/image.ts` import `dataset` from `src/sanity/env.ts`.
  - `sanity.cli.ts` reads `process.env.NEXT_PUBLIC_SANITY_DATASET` directly.
  - All Next.js metadata (`src/app/(frontend)/layout.tsx`), sitemaps (`src/app/sitemap.ts`), pages, and API routes use `sanityFetch` / `urlForImage` bound to `src/sanity/env.ts`.
- **Available Datasets Confirmed (`npx sanity dataset list`):** `production`, `development`.

---

## 4. Production Backup Status

- **Command Executed:**  
  `npx sanity dataset export production <backup-archive-path>` *(with `SANITY_AUTH_TOKEN` supplied in-memory for the command session without modifying `.env.local`)*
- **Archive Location (outside Git repository):**  
  `C:\Users\ansh2\.gemini\antigravity\brain\ec634c88-cb14-4451-87d8-f2210359d5a9\scratch\sanity-production-backup-2026-12-14.tar.gz`
- **Archive Size:** `47,622` bytes
- **Export Result:** Exit code `0` — `112/112` documents exported (including `drafts.siteSettings`), `1/1` image assets downloaded, temporary files cleaned.
- **Verification (`tar -tzf`):** Confirmed readable tarball containing `data.ndjson`, `assets.json`, `files/`, and `images/a307eacf67e6c7b6b84c2fc288d1b7aeb0c0afa7-887x359.png`.
- **Production Dataset Impact:** Zero mutations; read-only export only.

---

## 5. Development Dataset Import Status

- **Preflight Check on `development`:** Confirmed empty of user/CMS content prior to import (`12` documents total, exclusively `system.group`: `11` and `system.retention`: `1`).
- **Command Executed:**  
  `npx sanity dataset import <backup-archive-path> development` *(no `--replace`, `--replace-assets`, or `--missing` flags used)*
- **Import Result:** Exit code `0` (`Done! Imported 112 documents to dataset "development"`)
  - Validated data file (`151ms`)
  - Imported documents (`1.22s`)
  - Imported assets (`1.78s`)
  - Strengthened references (`352ms`)
- **CLI Notice Observed:** Positional dataset argument printed a deprecation notice recommending `--dataset development` for future imports.
- **Seed Scripts:** `scripts/seed.ts` and `scripts/update-navigation.ts` were **NOT** executed.

---

## 6. Document Counts Before and After Import

All counts verified via read-only `@sanity/client` queries (`perspective: 'raw'`):

| Document `_type` | `production` (Source) | `development` (Before) | `development` (After) |
|---|---:|---:|---:|
| `condition` | 36 | 0 | 36 |
| `faq` | 24 | 0 | 24 |
| `testimonial` | 16 | 0 | 16 |
| `page` | 12 | 0 | 12 |
| `category` | 7 | 0 | 7 |
| `service` | 3 | 0 | 3 |
| `author` | 2 | 0 | 2 |
| `post` | 2 | 0 | 2 |
| `siteSettings` *(1 published + 1 draft)* | 2 | 0 | 2 |
| `navigation` *(`nav-header`, `nav-footer`)* | 2 | 0 | 2 |
| `aboutPage` | 1 | 0 | 1 |
| `blogPage` | 1 | 0 | 1 |
| `conditionsPage` | 1 | 0 | 1 |
| `homepage` | 1 | 0 | 1 |
| `servicesPage` | 1 | 0 | 1 |
| `supportPage` | 1 | 0 | 1 |
| `sanity.imageAsset` | 1 | 0 | 1 |
| `system.group` *(Sanity internal)* | 11 | 11 | 11 |
| `system.retention` *(Sanity internal)* | 1 | 1 | 1 |
| **Total Raw Documents** | **125** *(1 draft)* | **12** *(0 drafts)* | **125** *(1 draft)* |

### Pre-Existing Dataset Observations (Not Introduced by Import)
- **`post` duplicates:** Two `post` documents share slug `"understanding-gut-brain-axis"` (inherited from `production`).
- **Legacy `navigation` IDs:** Dataset holds `nav-header` and `nav-footer` with legacy `links` arrays instead of a `navigation` singleton (`headerNav`, `footerQuickLinks`, etc.), so the frontend currently falls back to `Header.tsx` / `Footer.tsx` fallback arrays.
- **Unused/Missing Singletons:** `aboutPage` (removed from frontend) is present; `contactPage`, `bookConsultationPage`, `successStoriesPage`, and `successStory` currently have `0` documents in both datasets.

---

## 7. Asset and Reference Verification

- **Asset Count Match:** `1` `sanity.imageAsset` (`image-a307eacf67e6c7b6b84c2fc288d1b7aeb0c0afa7-887x359-png`, `.png`, `37,546` bytes) present in both `production` and `development` with valid CDN URL.
- **Reference Integrity Scan:** Scanned all 112 imported content documents in `development` for `_type === "reference"` targets -> **`0` broken/dangling references**.
- **Image URL Builder Check:** Confirmed `@sanity/image-url` builds CDN URLs targeting `/development/` on `cdn.sanity.io`.
- **Known Next.js Config Limitation (Distinct from Dataset Import):** As identified in `PROJECT_AUDIT.md` (`NEXT-01`), `next.config.ts` does not yet whitelist `cdn.sanity.io` under `images.remotePatterns`. The single existing `sanity.imageAsset` is currently unreferenced (`referencingDocs: []`), so no route crashes today, but adding new Sanity images later requires updating `next.config.ts` in Milestone 1.

---

## 8. Local Environment Changes

- **`.env.local` Updated:**
  - Changed `NEXT_PUBLIC_SANITY_DATASET=production` -> `NEXT_PUBLIC_SANITY_DATASET=development`.
  - Preserved all other existing keys (`NEXT_PUBLIC_SANITY_PROJECT_ID`, `NEXT_PUBLIC_SANITY_API_VERSION`, `SANITY_API_WRITE_TOKEN`, `SANITY_REVALIDATE_SECRET`, `WEB3FORMS_ACCESS_KEY`, `NEXT_PUBLIC_GA_ID`, `NEXT_PUBLIC_CLARITY_ID`, `CALCOM_LINK`).
- **Git Exclusion Verified:** `git check-ignore -v .env.local` -> matched `.gitignore:34:.env*`.

---

## 9. Files Modified

| File | Change | Tracked in Git? |
|---|---|---|
| `.env.local` | Updated `NEXT_PUBLIC_SANITY_DATASET` from `production` to `development` | No (`.gitignore`) |
| `MILESTONE_0_1_REPORT.md` | Created Milestone 0.1 isolation report (this file) | Untracked (new deliverable) |

No source code, Sanity schema, CMS document, `package.json`, or `main` branch files were modified.

---

## 10. Build, TypeScript, and Runtime Verification Results

### 1. TypeScript Verification (`npx tsc --noEmit`)
- **Result:** Pass (exit code `0`, 0 errors).

### 2. Production Build Against `development` (`npm run build`)
- **Result:** Pass (exit code `0`, Turbopack compiled in `5.5s`, TypeScript `7.5s`, 19/19 static pages generated).
- **Verified Routes Built from `development`:**
  - Static (`○`): `/`, `/blog`, `/book-consultation`, `/conditions`, `/contact`, `/services`, `/studio/[[...tool]]`, `/success-stories`, `/support`, `/sitemap.xml`, `/robots.txt`, `/manifest.webmanifest`
  - SSG (`●`): `/services/therapeutic-nutrition`, `/services/weight-managements`, `/services/preventive-nutrition`, `/blog/understanding-gut-brain-axis`
  - Dynamic (`ƒ`): `/[slug]`, `/success-stories/[slug]`, `/api/revalidate`

### 3. Local Development Server & Data Query Checks
- **`npm run dev` Startup:** Started cleanly (`✓ Ready in 1851ms`, loaded `.env.local`).
- **GROQ Query Verification against `development`:**
  - `siteSettings`: Loaded (`title` set; `brandName`, `logo`, `seoImage` unset).
  - `homepage`: Loaded (`7` sections: `heroSection`, `whyChooseMeSection`, `conditionsTreatedSection`, `servicesPreviewSection`, `testimonialsSection`, `faqSection`, `ctaBannerSection`).
  - `services`: Loaded (`3` documents).
  - `posts`: Loaded (`2` documents).
  - `successStories`: Loaded (`0` documents — renders configured empty state).
  - `conditions`: `36`; `faqs`: `24`; `testimonials`: `16`.
- **Browser Live Inspection (`/studio` & Frontend Hydrated Render):** **Blocked / Not Completed** because Chrome DevTools MCP could not connect (`DevToolsActivePort` ENOENT — Chrome remote debugging not running on host). Note that `/studio/[[...tool]]` built cleanly (`○`) and `sanity.config.ts` reads `dataset` from `src/sanity/env.ts` (`development`).

---

## 11. Vercel Manual Configuration Instructions

Do **not** deploy yet; apply these settings manually in the **Vercel Dashboard → Project Settings**:

### A. Environment Variables (`Settings → Environment Variables`)

| Variable | Production (`main`) | Preview (`redesign/pallavi-professional`) | Development (Local) |
|---|---|---|---|
| `NEXT_PUBLIC_SANITY_DATASET` | `production` | `development` *(branch-specific override or all Previews)* | `development` *(already set in `.env.local`)* |
| `NEXT_PUBLIC_SANITY_PROJECT_ID` | Same project ID | Same project ID | Same project ID |
| `NEXT_PUBLIC_SANITY_API_VERSION` | `2025-01-01` | `2025-01-01` | `2025-01-01` |
| `SANITY_REVALIDATE_SECRET` | Unique production secret *(set non-empty!)* | Separate preview secret (or unset if preview has no webhook) | Empty or dev secret |
| `NEXT_PUBLIC_SITE_URL` | Live production URL (`https://...`) | Preview URL or staging URL | `http://localhost:3000` |
| `WEB3FORMS_ACCESS_KEY` | Production key | Separate test key or same key (avoid test spam) | Same/test key |
| `CALCOM_LINK` | Production Cal.com URL | Same or test link | Same or test link |

### B. Branch & Preview Protection (`Settings → Git` & `Deployment Protection`)
1. Confirm **Production Branch** is set to `main` (never `redesign/pallavi-professional`).
2. Scope `NEXT_PUBLIC_SANITY_DATASET=development` to **Preview** (specifically `redesign/pallavi-professional` if using branch-scoped env vars, or all Preview branches).
3. Ensure **Vercel Authentication / Standard Protection** is enabled on Preview deployments, and verify Vercel injects `X-Robots-Tag: noindex` on Preview URLs so Google never indexes work-in-progress redesign previews.

---

## 12. CORS and Webhook Requirements (Sanity Manage)

Configure these in **Sanity Manage (`manage.sanity.io`) → Project `s0uvst2m` → API**:

1. **CORS Origins:**
   - Ensure `http://localhost:3000` (with **Allow credentials** checked if accessing `/studio` locally).
   - Ensure the live production domain is allowed (with **Allow credentials** for production `/studio`).
   - Add Vercel Preview domain pattern (e.g., `https://*.vercel.app` or specific project preview domain) with **Allow credentials** if editors will open `/studio` on Vercel Preview deployments.
2. **Webhook Isolation (`API → Webhooks`):**
   - **Production Webhook:** Must filter strictly to **Dataset = `production`** (`Filter` / Dataset selector set to `production` ONLY) pointing to `https://<production-domain>/api/revalidate` with a strong `SANITY_REVALIDATE_SECRET`.
   - **Critical Safeguard:** Verify the existing production webhook is **not** set to "All datasets" (`*`). If set to `*`, editing documents in `development` would trigger unnecessary or misrouted revalidation POSTs against production.
   - Optionally create a separate webhook filtered strictly to **Dataset = `development`** pointing to the Vercel Preview URL only after ISR tags (`NEXT-02`) are fixed in a later milestone.
3. **API Tokens:**
   - Rotate or scope `SANITY_API_WRITE_TOKEN` carefully; prefer dataset-scoped tokens (or separate Viewer/Editor tokens per environment) instead of sharing one project-wide write token if CI/automation is added later. Keep tokens out of client-side (`NEXT_PUBLIC_*`) env vars.

---

## 13. Security and Privacy Considerations

- **Both Datasets Are Public:** Because `production` and `development` are **public** Sanity datasets, anyone with the `projectId` (`s0uvst2m`) and dataset name can query published documents directly from Sanity's Content Lake API without a token.
- **Strict Data Rule:** **Never store** confidential client information, private health records, real un-anonymized patient contact details, internal financial data, or private clinical notes in either `production` or `development`. Only store public marketing content, anonymized/consented testimonials & success stories, and public clinic contact details.
- **Empty Revalidation Secret:** `.env.local` currently has `SANITY_REVALIDATE_SECRET=` (empty string). Before relying on `/api/revalidate` in production or preview, generate a cryptographically random secret and configure it identically in Sanity Webhooks and Vercel.

---

## 14. Remaining Blockers

1. **Vercel Preview Configuration Pending:** Vercel Preview environment variables (`NEXT_PUBLIC_SANITY_DATASET=development`) and Sanity Webhook dataset filtering must be verified/applied manually before pushing `redesign/pallavi-professional` to GitHub.
2. **Live Browser Verification of `/studio` & Dev Routes Pending:** Chrome remote debugging was unavailable (`DevToolsActivePort` ENOENT), so visual browser verification of `/studio` dataset indicator and client-side hydration on `http://localhost:3000` remains unverified in a live browser.

---

## 15. Rollback Procedure

### Revert Local Dataset Target (Immediate)
1. In `.env.local`, change `NEXT_PUBLIC_SANITY_DATASET=development` back to `NEXT_PUBLIC_SANITY_DATASET=production`.
2. Restart any running `next dev` / `next start` server.

### Restore `production` or Re-sync `development` from Backup (If Needed)
```bash
# Re-import backup into development (only if development needs reset)
npx sanity dataset import C:\Users\ansh2\.gemini\antigravity\brain\ec634c88-cb14-4451-87d8-f2210359d5a9\scratch\sanity-production-backup-2026-12-14.tar.gz --dataset development --replace
```
*(Never run `--replace` against `production` unless performing an authorized emergency disaster recovery.)*

---

## 16. Milestone Acceptance Criteria

| Criterion | Status | Notes |
|---|---|---|
| Active branch is `redesign/pallavi-professional`; `main` untouched | **Pass** | Verified via `git` |
| `production` dataset backed up locally outside Git | **Pass** | `47,622` bytes `.tar.gz`, 112 docs + 1 asset |
| `development` dataset populated non-destructively | **Pass** | 125 raw docs matching `production` 1:1 |
| Zero broken references & asset URLs resolve | **Pass** | `0` broken refs; `cdn.sanity.io/.../development/` verified |
| Local `.env.local` uses `development` & ignored by Git | **Pass** | Verified via `git check-ignore` & masked env check |
| `tsc --noEmit` & `npm run build` succeed on `development` | **Pass** | Both exited `0` |
| `npm run dev` starts cleanly on `development` | **Pass** | Ready in `1851ms` |
| Live browser check of `/studio` & rendered pages | **Blocked** | Chrome DevTools remote debugging unavailable locally |
| Vercel Preview & Sanity Webhook dataset isolation | **Pending Manual Setup** | Instructions documented in Sections 11–12 |
