# Backend, API & Data Layer Analysis — drnafisa.in

**Task:** TASK-3  
**Date:** 2026-12-17  
**Repository:** https://github.com/naveedhassan/drnafisa.in

---

## Overall Verdict

**This is a 100% static frontend website. There is zero backend, zero API, zero database, zero CMS, zero server-side code, and zero authentication.**

The site is a plain HTML5 + CSS3 + Vanilla JS single-page application. All content is hardcoded directly into `index.html`. There are no build tools, no package managers, no framework configuration files (no `package.json`, `next.config.js`, `vercel.json`, `netlify.toml`, `vite.config.js`, `tsconfig.json`, etc.).

---

## 1. Server-Side Code

**None.** There are no API routes, serverless functions, server-rendered pages, or any server-side processing whatsoever. The site is served as static files only. The README confirms "no server required" for local testing and lists deployment options as GitHub Pages, Netlify, or traditional FTP — all static hosting.

---

## 2. Data Fetching Patterns

**None.** The site makes zero HTTP requests to any API or backend. There are no calls to `fetch()`, `XMLHttpRequest`, `axios`, or any AJAX library. No usage of `getStaticProps`, `getServerSideProps`, `SWR`, React Query, or similar.

---

## 3. CMS Integration

**None.** There are zero references to Sanity, Contentful, Strapi, WordPress, Prismic, Ghost, or any other CMS. All content (doctor info, services, testimonials, blog posts, contact details, facility descriptions) is hardcoded in `index.html`. Updating content requires manually editing HTML.

---

## 4. Database Connections / Data Files

**None on the server side.** The only persistence mechanism is the browser's `localStorage`, used to store:

| Key | Purpose | Location |
|-----|---------|----------|
| `language` | Language preference (`en` / `hi`) | `js/script.js` line 145 |
| `milestoneDismissed` | Milestone banner dismissal state | `index.html` inline script |

There are no SQL databases, NoSQL databases, ORMs, JSON data files, MDX files, or any other data storage mechanisms.

---

## 5. Authentication

**None.** No login, passwords, JWT tokens, sessions, cookies (beyond `localStorage`), OAuth, or any authentication mechanism. The only CSS class containing "auth" is `.testimonial-author`, which is unrelated.

---

## 6. External Service Integrations

| Service | Status | Details |
|---------|--------|---------|
| **Google Analytics** | Integrated | Measurement ID `G-HKYP8XJZKH` via gtag.js in `index.html` |
| **WhatsApp** | Links only | `wa.me/917633880382` in hero and appointment CTAs |
| **Phone** | `tel:` links | `tel:+917633880382` |
| **Email** | `mailto:` links | `dr.nafisahassan@gmail.com` |
| **Analytics tracking** | Placeholder | `console.log` stubs in `js/script.js` for WhatsApp/phone clicks |

Not integrated: payment gateways, Google Maps, form handlers (Formspree etc.), chat widgets, social media APIs, email marketing, reCAPTCHA, cookie consent banners.

---

## 7. File Inventory

| File | Size | Role |
|------|------|------|
| `index.html` | 75 KB | Main website — all content + inline styles + inline scripts |
| `preview.html` | 6 KB | Preview page for new profile photo before upload |
| `js/translations.js` | 21 KB | Client-side i18n (~70 keys in `en` and `hi`) |
| `js/script.js` | 8 KB | Client-side interactivity (lang switch, mobile nav, animations) |
| `css/style.css` | 19 KB | External styles (partially overridden by inline styles) |
| `.gitignore` | 39 B | Excludes `vps_credentials.txt`, `.claude/`, `.DS_Store` |
| `README.md` | 5 KB | Project documentation |

---

## 8. Architecture Diagram

```
┌──────────────────────────────────────────────────────┐
│                     BROWSER                           │
│                                                       │
│  index.html                                           │
│  ├── Inline <style> (brown/rose/gold theme)           │
│  ├── Google Analytics (gtag.js, ID: G-HKYP8XJZKH)     │
│  ├── <link css/style.css> (purple/teal theme)         │
│  ├── <img> / <video> (local files)                    │
│  ├── js/translations.js                               │
│  ├── js/script.js                                     │
│  └── Inline <script> (milestone, counter animation)   │
│                                                       │
│  localStorage: { language, milestoneDismissed }       │
│                                                       │
│  External Links Only:                                 │
│    - WhatsApp (wa.me/917633880382)                    │
│    - Phone (tel:+917633880382)                        │
│    - Email (mailto:dr.nafisahassan@gmail.com)         │
└──────────────────────────────────────────────────────┘
```

---

## 9. Notable Observations

1. **Two color schemes:** External `css/style.css` uses purple/teal; inline `<style>` in `index.html` uses brown/rose/gold. Inline styles take precedence.
2. **Phone number mismatch:** README lists `+91 9470565009`; HTML/JS consistently use `+91 76338 80382`.
3. **No contact form:** Appointment booking is WhatsApp/phone only.
4. **No build step:** Zero dependencies. Edit HTML directly, deploy as static files.
5. **`vps_credentials.txt` in .gitignore** suggests the developer may manage a VPS, but the current site has no server-side component.

---

## 10. Recommendations (If a Backend Were Added)

- **CMS:** Strapi or Sanity for managing services, testimonials, blog posts
- **Appointment system:** Form + Node.js/Python backend + database (PostgreSQL/MongoDB)
- **Auth:** JWT or session-based admin panel for content management
- **API:** REST or GraphQL layer
- **Payment:** Razorpay for any paid services
- **Form handling:** Server-side endpoint with email notifications
