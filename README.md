# Marmeto — Frontend Developer (Marketing) Assignment

**Candidate:** Dnyandeo Shekade  
**Target Role:** Frontend Developer – Marketing (`React / Next.js`)  
**Audited Site:** [https://marmeto.com](https://marmeto.com)  
**PDF Report:** [marmeto_assignment_all_tasks.pdf](./marmeto_assignment_all_tasks.pdf)

---

## 1. Quick Audit (`https://marmeto.com`) — 85 words

1. **Stop CSS & fonts from blocking the screen:** A large Webflow stylesheet (113.8 KiB, 1,350 ms) and `webfont.js` (780 ms) delay when the page first appears on mobile—and 106.5 KiB of that CSS isn't used above the fold. I would load only the critical top-screen CSS first, defer the rest, and self-host fonts.
2. **Delay/clean up tracking scripts (GTM):** PageSpeed shows 695 KiB of unused JS, mostly from Google Tag Manager (1,217.7 KiB loaded, 534.4 KiB unused). I would remove duplicate tags and load tracking after the page is interactive.

### PageSpeed Insights Summary (Mobile vs Desktop)

| Metric | Mobile | Desktop | What It Means |
| :--- | :---: | :---: | :--- |
| **Performance Score** | **84 / 100** | **91 / 100** | Desktop is fast; Mobile can be improved |
| **First Contentful Paint (FCP)** | 1.8 s | 0.5 s | Phones wait longer before anything appears |
| **Largest Contentful Paint (LCP)** | 3.0 s | 0.5 s | Should be under 2.5 s on mobile |
| **Total Blocking Time (TBT)** | 350 ms | 250 ms | Extra JS keeps the main thread busy |
| **Cumulative Layout Shift (CLS)** | 0 | 0.001 | Layout stays steady (no jumping) |

### Proof Screenshots

**Proof 1 — Render-blocking CSS (1,350 ms) & `webfont.js` (780 ms):**  
![Proof 1 - Render Blocking](./screenshots/proof-1-render-blocking.png)

**Proof 2 — Unused CSS (107 KiB) & Unused JS / Google Tag Manager (695 KiB):**  
![Proof 2 - Unused JS and CSS](./screenshots/proof-2-unused-js-css.png)

---

## 2. Your Work — OneFusion Website

- **Live Link:** https://www.myonefusion.com
- **My Part:**  
  OneFusion was a 4-developer team project (3 backend, 1 frontend). I independently built all the frontend pages using **Next.js, React.js, and Tailwind CSS**—creating reusable components, responsive layouts, and integrating backend REST APIs with Axios.
- **What I Would Improve Today:**  
  Based on a fresh PageSpeed check (Mobile 55, LCP 8.3 s, CLS 0.287), I would:
  1. Remove `loading="lazy"` and add `priority` on above-the-fold images plus `sizes` for smaller mobile payloads.
  2. Add fixed skeleton heights and move initial banner/event fetching to Next.js Server Components to eliminate layout shifts.
  3. Defer Google Maps, GTM, and Facebook Pixel (`557 KiB` unused JS) with `lazyOnload`/dynamic imports.
  4. Fix mobile horizontal overflow and remove auto-triggered signup/notification popups on load.

---

## 3. A Real Bug (86 words — under 100-word limit)

I faced a responsive layout issue on one of my project pages. The layout looked fine on desktop, but some content containers became too wide and misaligned on mobile and tablet screens. The actual cause was fixed-width styling that did not adapt to smaller screen sizes. I used Chrome DevTools to test different screen sizes and inspect the problematic elements. I fixed the issue by replacing fixed widths with responsive Tailwind CSS classes like `w-full`, `md:w-10/12`, and `lg:w-9/12`, along with `mx-auto` to keep the content centered.

---

## 4. Short Video (2-Minute Loom Script for OneFusion)

**Video Link:** https://drive.google.com/file/d/1YCC6fgUrfjkrtEJZSlIfOiFROHqfau_L/view?usp=sharing

> **0:00 – 0:30 | Intro & Overview**  
> *"Hi Saurav, I'm Dnyandeo. Today I'm walking you through **OneFusion**, a multi-service lifestyle and travel platform I built with Next.js, React, and Tailwind CSS. It covers 8 different service verticals—like events, travel, wellness, and accommodation—all powered by REST APIs through Axios."*
>
> **0:30 – 1:15 | One Decision I'm Proud Of**  
> *"The decision I'm proudest of is building a modular, reusable component system paired with image lazy-loading and CDN caching. Because all 8 verticals share clean, lightweight components, we achieved an 80+ Lighthouse score, sub-0.4s First Contentful Paint, and 100/100 SEO on desktop."*
>
> **1:15 – 2:00 | One Thing I'd Change Now**  
> *"If I rebuilt it today, I'd move non-interactive sections into Next.js Server Components so mobile users download less JavaScript, and add `next/image` priority preloading on hero banners along with Core Web Vitals tracking on booking flows. Thanks for watching!"*

---

## 5. AI in Your Work (58 words — under 80-word limit)

I use AI tools like Antigravity, Claude Code, Kiro, GitHub Copilot, and Cline as coding assistants. They help me with code suggestions, component development, debugging, and understanding errors. I don't blindly copy AI-generated code. I review it, understand the logic, and test it before implementation. I use AI to improve productivity while keeping control of the development process.

---

## 6. Logistics

> *Question: Current CTC, expected CTC, notice period, and the city you're based in. The role is remote, with a preference for tier 2/3 cities. Please also confirm you're okay with the ₹4–5.2 LPA fixed range.*

1. **Current CTC:** ₹3.12 LPA
2. **Expected CTC:** ₹5 LPA
3. **Notice Period:** Immediate joiner
4. **City:** Akurdi, Pune, Maharashtra
5. **₹4–5.2 LPA Fixed Range Confirmation:** Yes, I confirm I am okay with the ₹4–5.2 LPA fixed range.
