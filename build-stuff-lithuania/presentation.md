---
marp: true
title: Over-Engineering globalGlob.dev: The Bad Ideas that got a 100 Lighthouse Score
paginate: true
theme: default
author: AL Rodriguez
footer: 'https://globalGlob.dev'
---

<style>
section::before {
  content: url('https://raw.githubusercontent.com/ProgrammerAL/Presentations-2026/main/common-images/duende-logo-rebranded.svg');
  transform: scale(.25);
  position: absolute;
  right: -320px;
  bottom: -65px;
}
</style>

# Over-Engineering globalGlob.dev: The Bad Ideas that got a 100 Lighthouse Score

with AL Rodriguez

![bg right 80%](presentation-images/presentation_link_qrcode.png)

---

# Shameless Self Promotion

- @ProgrammerAL and https://ProgrammerAL.com
- Freelance Affiliate at https://globalGlob.dev 
  - Index 0 for Dev News
- Customer Success Engineer
  - Duende Software

![bg right 80%](presentation-images/presentation_link_qrcode.png)

---

# Content Warning

- Bad Ideas Ahead

---

# globalGlob(*\*/\*)

- https://globalGlob.dev
- Articles/Videos/Newsletter
- Deployed December 18, 2025
- Open Secret: Satire

![bg right 100%](presentation-images/globalglob-socal-media-images.png)

---

# (Today) Typical Static Site Generator

- Astro/Hugo/Jekyll/11ty
- Build Time

![bg right 80%](presentation-images/rickroll-1.png)

---

# (Today) Typical CMS

- TinyCMS/Pico/WonderCMS/StaticCMS
- Live Edits

---

# (2018) What if I made my own static site generator?

- And made it crazy?!

---

# My Vision

- Blog Site
- Users upload a post
- Site generates the HTML, stores in cloud storage
- All requests receive that HTML
- Started work in 2018

---

# There were problems

- How do you update the HTML?
- How do you update styles?
- What does/doesn't get cached?
- Idea Abandoned: 2018
- Bonus: Personal Blog did small version of this

---

# 2025 - I want to make jokes

- Jokes...on the internet
- Can my 7 year old website idea work today?
  - Bad then...great now?

![bg right 60%](presentation-images/funke-delude-meme.jpg)

---

# Goals

- Fast Site for the User
- Do everything "right"
  - Security Headers, Static HTML, Minified and Cached Content
- Lighthouse Score 100
  - Not 99!

---

# What it Lighthouse?

- Audits Website Metrics
- Emphasis: User Experience
  - Fast server response, security headers, valid HTML, etc
- Developed by Google

![bg right 80%](presentation-images/lighthouse-image.png)

---

# Website - The Normal Way

- SPA Framework is Developer Default
- Bad for Lighthouse
  - Initial HTML empty
  - JS populates the page
  - Network/Computation Expensive

![bg right 80%](presentation-images/rickroll-2.png)

---

# SPA Social Media - Lighthouse Scores

- October 1, 2026 on Chrome Desktop

|           | Performance | Accessibility | Best Practices | SEO |
|-----------|-------------|---------------|----------------|-----|
| Bluesky   | 72          | 80            | 92             | 92  |
| Instagram | 67          | 79            | 58             | 92  |
| Twitter   | 69          | 63            | 77             | 92  |
| LinkedIn  | 65          | 90            | 73             | 83  |

---

# Static Astro Sites - Lighthouse Scores

- October 1, 2026 on Chrome Desktop

|                           | Performance | Accessibility | Best Practices | SEO |
|---------------------------|-------------|---------------|----------------|-----|
| designcember.web.app      | 99          | 88            | 96             | 100 |
| ikea.com                  | 98          | 96            | 100            | 100 |
| developers.cloudflare.com | 99          | 89            | 96             | 92  |
| docs.duendesoftware.com   | 98          | 100           | 77             | 92  |

---

# To Reach Maximum Lighthouse

- Make it Fast
  - Static HTML
- Make it Right
  - Use Valid HTML
  - Add Security Headers
- https://jsonld.com/perfect-lighthouse-100-scores

![bg right 80%](presentation-images/rickroll-3.png)

---

# globalGlob(*\*/\*) Website

- Frontend
  - Static site
  - Main Pages Static Code
    - /about, /staff, /disclaimer
  - Dynamic Pages are generated when published or updated
    - Articles, Index, and Category pages
  - Hosted by Cloudflare Pages

- Backend
  - Server-side functionality to retrieve data
  - Serverless Functions (Cloudflare Workers)

---

# Admin Functionality

- Accidental CMS
- Add/Remove content
- Re-generate static content
- Publisher Frontend
  - Blazor WASM
  - Don't care about lighthouse
  - Hosted in Cloudflare Pages
- Publisher Backend
  - ASP.NET Core on Azure Container Apps/Azure CosmosDB

---

# Pre-Rendered Site - The Normal Way

- Pages Written at Dev Time
- Mix Static with Dynamic Requests
- Pre-rendered HTML
  - Fast and SEO friendly

---

# Pre-Rendered Site - The globalGlob.dev Way

- Some Static Pages
  - /about, /disclaimer, /staff
- Some pages generated at runtime, placed in cloud storage
  - /index, /articles, every "paging" page
- Some Javascript
  - Some `Lit` modules
  - Some loose TypeScript

---

# Pre-Rendered Site - The globalGlob.dev Way - Static Pages

- Hand written
- Minimal '`Lit`' modules
  - Header and Footer
- CSS file per page
  - Reduces accidental bloat

---

# globalGlob.dev Dynamic Page Content Strategy

![bg right 90%](presentation-images/cache-architecture.svg)

<!-- 
architecture-beta
    service site(server)[Site]
    service siteApi(server)[Site API]
    service storageApi(server)[Storage API]
    service publisherApi(server)[Publisher API]
    service r2(disk)[Cloudflare R2]
    service kv(disk)[Cloudflare KV]

    site:R -- L:siteApi
    siteApi:T -- B:r2
    r2:R -- L:storageApi
    siteApi:T -- B:kv
    siteApi:R -- L:publisherApi
    publisherApi:T -- B:storageApi

    align row kv r2 storageApi
    align row site siteApi publisherApi
-->

---

# Dynamic Content - The globalGlob.dev Way

- Site Header is *sometimes* dynamic
  - Lit Component vs Handlebars at Runtime vs Static File Insertion
- Re-generate page when needed, or want to

---

# For Performance: Limit Dynamic Content

- Repaints Lower Performance Score
- Surprise Finding: Header repaint was costly

![bg right 80%](presentation-images/rickroll-4.png)

---

# Caching!

- Cache Data...Somewhere
- O(1) Lookup

---

# What to cache? And where?

- Cache responses in Client Browser
- Cache responses in CDN
- Cache HTML in Cloud Storage

![bg right 80%](presentation-images/rickroll-5.png)

---

# Cache Responses - The globalGlob.dev Way

1. Cache in Server Responses (ETag)
1. Cache in client browser (TTL Header)
1. Cache in CDN (Cloudflare Default)
1. Cache in Persistent Store (Cloud Storage)

---

# Cache Responses - The globalGlob.dev Way

- Use '`etag`' heavily
- Remove query string

---

# Cache Responses - The globalGlob.dev Way - ETag

- Arbitrary string for
  - Cache Id
  - globalGlob(*\*/\*) uses timestamp content is generated

![bg right 90%](presentation-images/cache-architecture.svg)

<!-- 
architecture-beta
    service site(server)[Site]
    service siteApi(server)[Site API]
    service storageApi(server)[Storage API]
    service publisherApi(server)[Publisher API]
    service r2(disk)[Cloudflare R2]
    service kv(disk)[Cloudflare KV]

    site:R -- L:siteApi
    siteApi:T -- B:r2
    r2:R -- L:storageApi
    siteApi:T -- B:kv
    siteApi:R -- L:publisherApi
    publisherApi:T -- B:storageApi

    align row kv r2 storageApi
    align row site siteApi publisherApi
-->

---

# globalGlob.dev Page Cache Strategy

![bg right 50%](presentation-images/cache-flow.svg)

<!-- 
flowchart TD
    A[Request] -\->|Load ETag| B(Load Version Number from Storage)
    B -\-> C{Version == ETag?}
    C -\->|Yes| D(Return 304 Not Modified)
    C -\->|No| E{Version Exists?}
    E -\->|No|F[Re-Generate Page - Store with Version]
    E -\->|Yes|G[Return HTML]
    F -\-> G
-->

---

# Cache Responses - The globalGlob.dev Way - Query String Problems

- Remove Query String
  - '`?a=123&b=456`' vs '`?b=456&a=123`'
  - https://calendar.perfplanet.com/2025/fixing-the-url-params-performance-penalty
- Anyone can add query string
  - https://community.cloudflare.com/t/facebook-now-adds-fbclid-query-string-to-urls-busting-cloudflares-cache/40355

---

# Cache Responses - The globalGlob.dev Way - Query String Fixes

- Use Cloudflare setting to ignore Query String for CDN Cache
- Don't use and Query String parameters
  - `https://globalglob.dev/categories/news/3` vs `https://globalglob.dev/categories/news?page=3`

---

# For Performance: Compress Content

- Choose compression Algorithm
  - Brotli and Zstandard
- From testing:
  - Brotli compresses smaller
  - Zstd compresses/decompresses faster, size pretty close to Brotli

![bg right 80%](presentation-images/rickroll-6.png)

---

# Compress Content - The globalGlob.dev Way

- Rely on Cloudflare to compress content per request
  - Text Only
  - HTML/CSS/JS/SVG
- Cloudflare doesn't compress images in realtime
  - Add code to pre-compress images - Brotli

---

# Javascript Frameworks

- From https://cdnjs.com or https://cdn.jsdelivr.net on September 30, 2026

| Framework                 | Raw Size | Brotli Compressed |
|---------------------------|----------|------------|
| React - 19.2.8 (minified) | 9.6 kB   | 3.5 kB     |
| Vue - 3.5.43              | 600.9 kB | 109 kB     |
| Ember - 6.12.0            |  2 MB    | 322 kB     |
| Preact - 10.29.6          |  11 kB   | 5.1 kB     |
| Lit - 3.3.3 (minified)    | 15.37 KB | 6.9 kB     |

---

# Javascript Frameworks - The globalGlob.dev Way

- JS per page
- Prefer pre-generated content over JS updates
- Copy/Paste where needed

---

# Static Content - The globalGlob.dev Way

- Make it small
- Make it load fast

---

# Static Content - The globalGlob.dev Way

1. Minify CSS
1. Minify JS
1. Inline CSS/JS into HTML
1. Generate HTML from template
1. Insert other inline HTML - if needed
1. Minify this
1. Reminder: This also gets compressed in response

---

# Images

- Smaller files are better
  - Content: Prioritize SVG
  - Otherwise, whatever's smaller
  - Use '`sizes`' property for "responsive" images
    - https://piccalil.li/blog/the-end-of-responsive-images
- Lazy Load
  - https://web.dev/articles/browser-level-image-lazy-loading

![bg right 80%](presentation-images/rickroll-7.png)

---

# Images - The globalGlob.dev Way

- Pre-compress with zstd
- Generate multiple images for size range (small, medium, large)
  - For non-SVG

---

# Fonts - The globalGlob.dev Way

- Use fonts already installed on device
- https://modernfontstacks.com

---

# Misc Lighthouse Rules

- Clean Site
  - No console errors, HTTPS for all scripts, no blocked scripts (trackers/analytics)
- Standards Compliant '`robots.txt`' file

![bg right 80%](presentation-images/rickroll-8.png)

---

# Review

- Pre-generate Content
- Responsive Images
- Minimize What's Downloaded

![bg right 80%](presentation-images/presentation_link_qrcode.png)
