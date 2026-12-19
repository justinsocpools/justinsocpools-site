# Justin's OC Pool & Spa — website notes

Notes for anyone (human or AI) working on this site. This repository is **public**, so never put passwords, private emails or other secrets in it.

## The business

- **Name:** Justin's OC Pool & Spa (owner/operator: Justin). Sole proprietor; LLC in progress.
- **Based in:** City of Orange, CA. Serves all of Orange County, from North OC down to Rancho Santa Margarita (RSM).
- **Phone:** (714) 931-6879 · **Email on site:** justin@justinsocpools.com
- **Services:** weekly pool cleaning, pool & spa maintenance visits, equipment diagnostics/repair (pumps, filters, heaters, salt systems, automatic cleaners).
- **Credentials:** ~10 years in the trade. Certified Pool & Spa Operator (CPO) from the Pool & Hot Tub Alliance (PHTA), certified December 2026, valid through 2031. Don't post the certificate itself (PDF or image); show it as a badge in the About section, using the official CPO logo.
- **Branding:** logo and marketing images are made by Samantha (Justin's wife). Tone: honest, local, owner-operated. Avoid overstated claims ("fleet", "team") for what is a one-person business.

## How the site works

- **One page:** `index.html`, with section anchors `#services`, `#about`, `#service-area`, `#contact`, plus pop-up modals (`weekly-modal`, `maintenance-modal`, `equipment-modal`, `privacy-modal`) opened with `openModal(id)` / `closeModal(id)`.
- **Styling:** Tailwind CSS loaded from the CDN (`cdn.tailwindcss.com`). Utility classes, plus one small inline `<style>` (`scroll-margin-top` on sections so menu jumps clear the sticky header).
- **Images:** `/assets/images/` (`logo.png`, `cpo-logo.png`, `justin.jpg`, `3signs.jpg`, `filter.jpg`, `green2clean.jpg`). `favicon.ico` sits in the root. `first.jpg` in the root is an old placeholder and is unused.
- **Contact form** (`#lead-form`, handled by `handleFormSubmit` in the inline script) posts to two places:
  1. A Google Apps Script web app (in Justin's Google account), which appends the lead to a Google Sheet used as a lightweight CRM.
  2. Web3Forms (free plan), which emails the lead. Its access key is public by design.
  After a successful submit, the visitor is sent back to the home page.
- **Analytics/SEO:** GA4 (`G-GBCQKDMNPG`), Google Search Console (verified via DNS), JSON-LD LocalBusiness schema, Open Graph tags and a canonical URL in `<head>`.

## Hosting and domains

- **Hosting:** Cloudflare Pages project `justinsocpools-site`, connected to this repo. No build step; the output directory is the repo root.
  - Every push to `main` deploys to the live site within a minute or two.
  - Any other branch gets a preview at `<branch>.justinsocpools-site.pages.dev`. **Make changes on a branch, review the preview, then merge into `main`.**
- **Primary domain:** justinsocpools.com.
- **Redirects (Cloudflare redirect rules):** justinsocpoolsandspa.com, justinsocpoolandspa.com and all `www.` versions send 301 redirects to `https://justinsocpools.com` with the path preserved.
- **Email:** Cloudflare Email Routing forwards @justinsocpools.com addresses to Gmail.

## Working conventions

- Keep it a single, fast, static page unless there's a clear reason to add pages.
- Test on mobile and desktop widths; most visitors will be on phones.
- Keep images small (resize and compress before committing; aim for under ~150 KB each).
- Every image needs descriptive `alt` text (helps SEO and accessibility).
- Keep the HTML tidy: balanced tags, no leftover duplicate comments or blocks. Every modal must close its own outer `<div>`; a missing one once hid the whole footer.
- **Changes to the website** go on a branch for a preview, and need Larry's OK before merging into `main`.
- **Updates to this `CLAUDE.md` file** can be committed straight to `main` without asking (Larry's standing OK). It isn't part of the web page.

## Known to-dos

- Contact form has no spam protection yet (add a honeypot field and Cloudflare Turnstile).
- Replace the Tailwind CDN script with a prebuilt CSS file (faster; removes the console warning; stops the hidden pop-ups from flashing on screen for a split second while the page loads).
- `logo.png` is ~268 KB; shrink it.
- Add `robots.txt` and `sitemap.xml`.
- Delete the unused `first.jpg`.
- About section follow-ups with Justin: exact certification day (he said Dec 6; the certificate says Dec 11, so the site says "December 2026"), whether to use his full name. Decided: don't show the certification number. PHTA's certification tool kit allows certified pros to use their certification logo on websites; the official CPO logo is `assets/images/cpo-logo.png` (192px wide, ~5 KB).
- No menu on phones: the nav links are hidden below the `lg` breakpoint and there's no mobile menu. Add a hamburger menu.
- Copy tweaks: "fleet" wording in the Service Area section; keep the phone number from wrapping on the hero "Call" button.

## Change log

- 2026-12-19: Restored the missing closing `</div>` on `equipment-modal` (footer and privacy policy were hidden). Replaced literal `**asterisks**` in the privacy policy with bold text.
- 2026-12-19: Added the About section (Justin's story, original CPO badge, quick facts) and an "About" menu link. Menu jumps now stop below the sticky header.
- 2026-12-19: Replaced the shield icon in the About certification badge with the official CPO logo.
