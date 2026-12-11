# Marmeto — Frontend Developer (Marketing) Assignment

**Candidate:** Dnyandeo Shekade  
**Role:** Frontend Developer – Marketing (`React / Next.js`)  
**Target Site:** `https://marmeto.com`

---

## Copy-Paste Email Reply (Questions 1–6)

> Hi Saurav,
>
> Here are my answers for the assignment:
>
> **1. Quick audit (`https://marmeto.com`)**
> 1. **Stop CSS & fonts from blocking the screen:** A large Webflow stylesheet (113.8 KiB, 1,350 ms) and `webfont.js` (780 ms) delay when the page first appears on mobile—and 106.5 KiB of that CSS isn't used above the fold. I would load only the critical top-screen CSS first, defer the rest, and self-host fonts.
> 2. **Delay/clean up tracking scripts (GTM):** PageSpeed shows 695 KiB of unused JS, mostly from Google Tag Manager (1,217.7 KiB loaded, 534.4 KiB unused). I would remove duplicate tags and load tracking after the page is interactive.
>
> *(Attached: `proof-1-render-blocking.png` and `proof-2-unused-js-css.png`)*
>
> **2. Your work**
> - **Live link:** https://www.myonefusion.com
> - **My part:** OneFusion was a 4-developer team project (3 backend, 1 frontend). I independently built all the frontend pages using Next.js, React.js, and Tailwind CSS—creating reusable components, responsive layouts, and integrating backend REST APIs with Axios.
> - **What I would improve today:** Based on a fresh PageSpeed check (Mobile 55, LCP 8.3 s, CLS 0.287), I would: (1) remove `loading="lazy"` and add `priority` on above-the-fold images plus `sizes` for smaller mobile payloads, (2) add fixed skeleton heights and move initial banner/event fetching to Next.js Server Components to eliminate layout shifts, (3) defer Google Maps, GTM, and Facebook Pixel (`557 KiB` unused JS) with `lazyOnload`/dynamic imports, and (4) fix mobile horizontal overflow and remove auto-triggered signup/notification popups on load.
>
> **3. A real bug**
> I faced a responsive layout issue on one of my project pages. The layout looked fine on desktop, but some content containers became too wide and misaligned on mobile and tablet screens. The actual cause was fixed-width styling that did not adapt to smaller screen sizes. I used Chrome DevTools to test different screen sizes and inspect the problematic elements. I fixed the issue by replacing fixed widths with responsive Tailwind CSS classes like `w-full`, `md:w-10/12`, and `lg:w-9/12`, along with `mx-auto` to keep the content centered.
>
> **4. Short video (2 min Loom)**
> - **Video link:** https://drive.google.com/file/d/1YCC6fgUrfjkrtEJZSlIfOiFROHqfau_L/view?usp=sharing
>
> **5. AI in your work**
> I use AI tools like Antigravity, Claude Code, Kiro, GitHub Copilot, and Cline as coding assistants. They help me with code suggestions, component development, debugging, and understanding errors. I don't blindly copy AI-generated code. I review it, understand the logic, and test it before implementation. I use AI to improve productivity while keeping control of the development process.
>
> **6. Logistics**  
> *Question: Current CTC, expected CTC, notice period, and the city you're based in. Please also confirm you're okay with the ₹4–5.2 LPA fixed range.*
> 1. **Current CTC:** ₹3.12 LPA
> 2. **Expected CTC:** ₹5 LPA
> 3. **Notice period:** Immediate joiner
> 4. **City:** Akurdi, Pune, Maharashtra
> 5. **₹4–5.2 LPA fixed range confirmation:** Yes, I confirm I am okay with the ₹4–5.2 LPA fixed range.
>
> Best regards,  
> Dnyandeo Shekade

---

## 2-Minute Loom Speaking Script (OneFusion)

- **0:00 – 0:25 | Intro (Stay on the homepage):**  
  *"Hi Saurav, my name is Dnyandeo. Today I am showing you **OneFusion**, a travel and lifestyle website I worked on. We were a team of four developers—three handled the backend, and I built the entire frontend by myself using Next.js, React, Tailwind CSS, and Axios."*
- **0:25 – 1:10 | Proud Decision (Scroll slowly through the page and cards):**  
  *"One decision I am proud of is how I built reusable components and responsive layouts with Tailwind CSS. Because this platform has many sections—like banners, events, and trip tools—I created clean, reusable cards and layouts instead of repeating code. That made it much easier to build new pages fast and keep the design clean on both laptop and mobile."*
- **1:10 – 1:50 | One Thing I'd Change Now:**  
  *"One thing I would change today is when the signup popup appears. Right now, it opens automatically as soon as the page loads, which interrupts the user. I would keep the screen clean on load and only open the signup popup when the user clicks a button. Thank you for watching!"*

---

## OneFusion Live Audit (`https://www.myonefusion.com`) & How to Solve It

- **Mobile:** Performance **55/100** | LCP **8.3 s** | CLS **0.287** | FCP **1.2 s** | TBT **120 ms** | SEO **100**
- **Desktop:** Performance **74/100** | LCP **1.8 s** | CLS **0.233** | FCP **0.3 s** | TBT **70 ms** | SEO **100**

1. **Slow Mobile LCP (8.3 s):** Remove `loading="lazy"` from above-the-fold images, add `priority` on Next.js `<Image />` for hero/LCP assets, and fetch initial banner/event data on the server (SSR / Server Components).
2. **Layout Shifts (CLS 0.287 Mobile / 0.233 Desktop):** Add fixed `min-height` or `aspect-ratio` skeleton placeholders for dynamic sections (`"Your Trip Toolkit"`, banners, events) and set explicit `width` and `height` on `<Image />` (including `OneFusion Logo`).
3. **557 KiB Unused JavaScript:** Dynamically import Google Maps (`395.8 KiB`) only when needed, and load Google Tag Manager (`490.6 KiB`) and Facebook Pixel (`177.3 KiB`) with `<Script strategy="lazyOnload" />`.
4. **Oversized Images & `http/1.1`:** Add accurate `sizes` props on `next/image` (to avoid `w=1920` images on `308px` mobile cards), and enable HTTP/2 or HTTP/3 on hosting/CDN (74 requests currently use `http/1.1`).
5. **Mobile UX (`390×844`):** Fix horizontal overflow in DevTools, make the cookie banner a compact bottom bar, trigger the *"Create an Account"* modal only on user click, and avoid requesting notification permission on page load (`FCM: Initialization error`).
