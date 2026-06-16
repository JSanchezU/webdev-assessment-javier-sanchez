# Search Atlas — Web Dev Assessment
**Candidate:** Javier Sanchez
**Track:** Senior
**Duration:** 60 min (40 min Segment 1 · 20 min Segment 2)

---

## Submission Links

| | |
|---|---|
| **Live page (starter-page.html)** | https://javiers238.sg-host.com/ |
| **Screen recording** | `https://drive.google.com/file/d/1tKNLbW4Xv_CjDTutZJR67pA7P93ew-N8/view?usp=sharing` |
| **Performance Debugging report** | `https://drive.google.com/file/d/17scSb78cmxVOUIOGG7ADlljmeckxaTVf/view?usp=sharing` |
| **Live WordPress theme (bonus)** | https://searchatlastest.sanchezwebdev.com/ |
| **WordPress theme repo (bonus)** | https://github.com/JSanchezU/webdev-assessment-theme-javier-sanchez |
| **Bonus work walkthrough (Loom)** | https://www.loom.com/share/1c60fc68e6134e37bcd6d9abe67cd033 |

---

## Segment 1 — Practical Build with Claude Code

Working file: `segment-1/starter-page.html`

### Task A — Match the Figma section (~15 min)

Built the missing **Getting Started** section from `segment-1/figma-spec-section.html` into `starter-page.html` at the `<!-- SECTION PLACEHOLDER -->` comment.

**What was built:**
- Section wrapper using existing `.section` / `.section-inner` classes
- `<h2 class="section-heading">` heading and `<p class="section-subheading">` subheading
- 3-column `.steps-grid` with three `.step-card` cards
- Each card contains `.step-card-top`, `.step-num` (01 / 02 / 03), `.step-title`, `.step-desc`, and a full-width `.btn-primary` CTA

**CSS approach:** Zero new CSS written. All classes (`steps-grid`, `step-card`, `step-card-top`, `step-num`, `step-title`, `step-desc`, `btn-primary`) were already defined in the existing `<style>` block. `width:100%; justify-content:center` were added as inline styles on the buttons to match the spec's full-width button behavior without touching the stylesheet.

**Content (from figma-spec-section.html):**

| Card | Step title | CTA label |
|---|---|---|
| 01 | Describe your page in a single prompt | Get Started Now |
| 02 | Edit with commands or visual controls | Explore Editing Tools |
| 03 | Publish and Launch instantly | Launch Your Page |

---

### Task B — Fix heading hierarchy & SEO structure (~13 min)

Full audit of `starter-page.html` produced **14 issues across 4 categories**. All were fixed.

#### Heading Hierarchy Fixes

| Issue | Location | Fix |
|---|---|---|
| Duplicate `<h1>` | "What Is Website Studio?" section | Changed `<h1>` → `<h2 class="what-is-heading">` |
| H1 contains no target keyword | Hero section | Updated to `Meet Website Studio — AI Landing Page Builder` |
| H4 used directly under H2, skipping H3 | All 4 FAQ questions | Changed all `<h4 class="faq-question-text">` → `<h3>` |

**Final heading hierarchy on the page:**
```
h1 — Meet Website Studio — AI Landing Page Builder (hero)
  h2 — What Is Website Studio? (what-is)
  h2 — What Makes Website Studio the Best AI Landing Page Builder (features)
  h2 — Getting Started with Website Studio AI Landing Page Builder
  h2 — Why Website Studio Outperforms Every Landing Page Builder (comparison)
  h2 — Frequently Asked Questions
    h3 — What is an AI landing page builder?
    h3 — How does an AI landing page builder work?
    h3 — Who is Website Studio built for?
    h3 — Do I need coding experience to use Website Studio?
  h2 — Ready to Build Your First Page? (form)
```

#### Meta / Technical SEO Fixes

| Issue | Fix |
|---|---|
| Title was `Page Title Here` (placeholder) | `Website Studio — AI Landing Page Builder by Search Atlas` |
| Meta description missing | Added 155-char keyword-rich description |
| No canonical tag | `<link rel="canonical" href="https://searchatlas.com/website-studio/">` |
| No Open Graph tags | Added `og:type`, `og:title`, `og:description`, `og:url`, `og:image`, `og:site_name` |
| No Twitter Card tags | Added `twitter:card`, `twitter:title`, `twitter:description`, `twitter:image` |
| No favicon | `<link rel="icon" type="image/x-icon" href="/favicon.ico">` |

#### Structured Data Fixes

| Schema added | Purpose |
|---|---|
| `SoftwareApplication` JSON-LD | Establishes Website Studio as a named entity with category, description, and brand |
| `FAQPage` JSON-LD | Enables expandable FAQ rich results in SERPs — all 4 Q&As included |

#### Image Fixes

| Image | Before | After |
|---|---|---|
| Testimonial avatar | `alt=""` | `alt="Bruce Beck, CEO at DB&R"` |
| What Is product screenshot | `alt=""` | `alt="Website Studio AI landing page builder interface showing prompt-based page creation"` |
| Both images | No lazy loading | Added `loading="lazy"` |

> **Note:** The canonical URL, OG image path, and favicon href use `searchatlas.com` as production placeholders — replace with real values before deploying.

---

### Task C — HubSpot form embed + GTM tracking (~12 min)

Replaced the `<div id="hubspot-form-target">[ HubSpot form loads here ]</div>` placeholder with a live HubSpot embed.

**Implementation:**
- HubSpot Forms SDK (`//js.hsforms.net/forms/embed/v2.js`) is loaded dynamically via `document.createElement` inside the existing `<script>` block
- `hbspt.forms.create()` is called inside `onload` to guarantee the SDK is available before initialization — avoids race conditions vs. a static `<script src>` tag followed immediately by `hbspt.forms.create()`
- Portal ID and Form ID are placeholder strings (`YOUR_PORTAL_ID` / `YOUR_FORM_ID`) — replace with values from HubSpot > Settings > Marketing > Forms > Embed

**GTM DataLayer events wired up:**

| Event name | Fires when |
|---|---|
| `hs_form_ready` | HubSpot form is rendered and mounted in the DOM (`onFormReady`) |
| `hs_form_submit` | User submits the form (`onFormSubmit`) |

**GTM setup (walk-through):**
- Trigger type: **Custom Event** matching `hs_form_submit` — more reliable than a generic form submit listener because it fires from inside the HubSpot SDK lifecycle, after HubSpot's own validation passes, not on every form submit on the page.
- In GTM: create a **Custom Event trigger** → Event Name: `hs_form_submit`, then attach any tag (GA4 event, Meta Pixel, etc.) to that trigger.

---

## Segment 2 — Performance Debugging

**Site audited:** linkgraph.com
**Stack:** WordPress (Otto v2.6.1) + Cloudflare CDN
**Data source:** Google PageSpeed Insights — Chrome UX Report (CrUX), 28-day window May 18 – Jun 14, 2026, 75th percentile
**Format:** Live staging URL handed over cold — no prep time. Diagnosed with Chrome DevTools and Lighthouse.

Full report: `https://drive.google.com/file/d/17scSb78cmxVOUIOGG7ADlljmeckxaTVf/view?usp=sharing`

---

### Core Web Vitals Results

| Metric | Mobile | Threshold | Status |
|---|---|---|---|
| LCP | 6.1 s | ≤ 2.5 s | Poor |
| INP | 225 ms | ≤ 200 ms | Needs Improvement |
| CLS | 0.01 | ≤ 0.1 | Good |
| FCP | 4.8 s | ≤ 1.8 s | Poor |
| TTFB | 3.7 s | ≤ 0.8 s | Poor |
| **CWV Assessment** | | | **FAILED** |

Desktop (this URL) **passed** (LCP 2.3s, INP 159ms, CLS 0.02). Desktop origin **failed** — LCP 2.6s, just 0.1s over threshold, indicating inconsistency across page templates.

---

### Root Cause Diagnostics

| Finding | Severity | Metrics affected |
|---|---|---|
| No server-side page caching — every request executes a full PHP + MySQL cycle | Critical | TTFB, LCP, FCP |
| No CSS/JS minification — render-blocking stylesheets and synchronous scripts in `<head>` | Critical | FCP, LCP, INP |
| Hero video assets not lazy-loaded — browser downloads large video files before first paint | Critical | LCP |
| No browser cache headers on static assets — repeat visitors re-download unchanged files | Critical | LCP, FCP |
| Synchronous 3rd-party ad scripts blocking main thread (AppNexus, Perfect Audience ×7, DoubleClick, AddThis, Yahoo IDSYNC) | High | INP, FCP, LCP |
| No image optimization pipeline — no WebP conversion, no compression, oversized above-fold images | High | LCP, FCP |
| GTM, HubSpot, Hotjar loading synchronously in `<head>` | High | FCP, INP |
| No object cache (Redis/Memcached) — repeated DB lookups on every request | Medium | TTFB |
| Color contrast failures on 6 elements — fails WCAG 2.1 AA (minimum 4.5:1 ratio) | High | Accessibility |

---

### Top Fix

Install and configure **WP Rocket** ($59/yr). This single step resolves all three Critical findings — no caching, no minification, no lazy-load — through a GUI with no coding required. Expected impact: TTFB drops 70–85%, LCP improves 50–60%.

---

### Prioritized Action Plan

**Week 1 — Core infrastructure (WordPress Developer)**

| # | Task | Est. time | Expected outcome |
|---|---|---|---|
| 1 | Install WP Rocket — enable page cache + separate mobile cache | 30 min | TTFB: 3.7s → 0.5–0.8s |
| 2 | Enable CSS/JS minification + defer JS (exclude GTM, HubSpot) | 1–2 hrs | FCP: 4.8s → 1.4–1.8s |
| 3 | Enable lazy-load for images and video (exclude above-fold hero) | 15 min | LCP improves significantly |
| 4 | Add `poster=` image + `loading="lazy"` to all `<video>` tags | 1 hr | Hero video no longer blocks LCP |
| 5 | Set browser cache expiry to 1 year via WP Rocket or Cloudflare | 15 min | Repeat visitors load significantly faster |
| 6 | Enable Cloudflare Add-on in WP Rocket | 30 min | CDN auto-purges on publish |
| 7 | Add `<link rel="preconnect">` hints for fonts, GTM, HubSpot, Hotjar | 30 min | Reduces 3rd-party waterfall delays |

**Week 2 — Scripts, accessibility & advanced (Developer + Marketing)**

| # | Task | Est. time | Expected outcome |
|---|---|---|---|
| 9 | Audit GTM container — remove synchronous / blocking tags | 2–3 hrs | INP toward < 200ms |
| 10 | Move HubSpot + Hotjar to GTM `Window Loaded` trigger | 1 hr | Eliminates render-blocking tracking scripts |
| 11 | Remove AddThis (deprecated) — replace with native share buttons | 30 min | Removes one unnecessary 3rd-party domain |
| 12 | Audit Perfect Audience + AppNexus with Marketing — defer or remove | Half day | Eliminates 7+ PA cookies blocking main thread |
| 13 | Fix 6 color contrast failures in theme CSS (WCAG 2.1 AA) | 2–3 hrs | Lighthouse accessibility score improves |
| 15 | Enable WebP conversion (Imagify, ShortPixel, or Cloudflare) | 1 hr | Images 25–35% smaller |
| 16 | Request Redis/Memcached object cache from hosting provider | 1 hr | TTFB further reduced on uncached pages |

---

### Expected Outcomes After Full Implementation

| Metric | Current (Mobile) | Target (Mobile) | Primary fix |
|---|---|---|---|
| TTFB | 3.7 s (Poor) | 0.4 – 0.7 s | Server-side page cache |
| FCP | 4.8 s (Poor) | 1.2 – 1.7 s | CSS minify + defer JS |
| LCP | 6.1 s (Poor) | 1.8 – 2.4 s | Lazy-load + video poster image |
| INP | 225 ms (NI) | < 200 ms | Defer/remove blocking 3rd-party scripts |
| CLS | 0.01 (Good) | Maintain | No action needed |
| **CWV Result** | **FAILED** | **PASS** | All three metrics within thresholds |

---

## Bonus — WordPress Theme (ACF Pro Blocks)

Beyond the 60-minute assessment scope, I converted the `starter-page.html` design into a fully dynamic WordPress theme to demonstrate real production workflow.

| | |
|---|---|
| **Live site** | https://searchatlastest.sanchezwebdev.com/ |
| **Theme repo** | https://github.com/JSanchezU/webdev-assessment-theme-javier-sanchez |
| **Walkthrough video** | https://www.loom.com/share/1c60fc68e6134e37bcd6d9abe67cd033 |

### What was built

Every section of the landing page is an independently editable **Gutenberg block** registered with ACF Pro. All field group definitions are stored as **ACF Local JSON** files in the theme for version control.

| Section | Block name | Key ACF fields |
|---|---|---|
| Nav | `nav` | CTA label, CTA URL |
| Hero | `hero` | Badge label, headline, subheading, primary CTA, secondary CTA |
| Testimonial | `testimonial` | Quote text, highlight text, author name, author title, avatar image |
| Stats | `stats` | Repeater — up to 4 stat cards (number + label) |
| What Is | `what-is` | Heading, body (wysiwyg), CTA, product screenshot image |
| Features | `features` | Section heading, repeater — icon class, title, description |
| Getting Started | `getting-started` | Section heading, subheading, repeater — 3 step cards with CTA |
| Comparison table | `comparison` | Section heading, subheading, row repeater per competitor |
| FAQ | `faq` | Tab repeater, Q&A repeater with tab index |
| Form section | `form-section` | Heading, subheading, HubSpot portal ID, form ID, region |
| Footer | `footer` | Column repeater (title + link repeater), social links, copyright |

### Technical decisions

- **ACF Local JSON** — field groups auto-save to `/acf-json/` on every save, keeping field definitions version-controlled alongside template code
- **No new CSS** — the verbatim `<style>` block from `starter-page.html` was carried over to `assets/css/theme.css` unchanged; all block templates use the same class names
- **Blade-style partials** — each block template is isolated in `/blocks/block-{name}.php`; no logic in `functions.php` beyond block registration and asset enqueue
- **HubSpot embed** — portal ID and form ID are pulled from ACF fields at render time, so the form can be changed from the WordPress editor without touching code
