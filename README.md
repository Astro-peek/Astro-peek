# Hi, I'm Paras Gupta

**Computer Science Undergraduate · Full-Stack Developer · Open-Source Enthusiast** · Bhopal, India

---

## About Me

I'm a Computer Science undergraduate focused on building reliable full-stack web applications and practical AI-assisted systems. I enjoy working across the stack—from clean, responsive frontends to structured backend APIs—and I'm particularly interested in pairing deterministic backend logic and rule engines with modern web interfaces and LLMs so systems stay predictable, testable, and maintainable.

I'm actively exploring open source to learn from real-world codebases, follow strong engineering and code-review conventions, and contribute meaningfully through bug fixes, documentation, tests, and feature development. My core interests include developer tools, web platforms, and applied civic and software engineering projects.

---

## Core Technologies

- **Main Stack:** `C++` · `JavaScript` · `TypeScript` · `React` · `Next.js` · `Node.js`
- **Backend & Data:** `Express.js` · `FastAPI` · `Python` · `PostgreSQL` · `Supabase` · `Prisma` · `Firebase`
- **Frontend & Tooling:** `Tailwind CSS` · `Vite` · `Git` · `GitHub` · `Playwright`

---

## Open Source Contributions

### [FOSSASIA – LoungeMesh](https://github.com/fossasia/loungemesh)

1. **In-Lobby Sign-In & Access Refresh**
   - **Issue:** [#340](https://github.com/fossasia/loungemesh/issues/340)
   - **Pull Request:** [#341](https://github.com/fossasia/loungemesh/pull/341)
   - **Contribution:** Re-checked room role/access after in-lobby sign-in or sign-up so invited guests, hosts, and moderators enter without refreshing, prefilled Request Entry for non-invited users, and guarded auth/config refreshes against stale responses, room changes, and timeouts.
   - **Status:** Open

2. **Safe Base64 Encoding & Chunked Transfer Isolation for Large Yjs Notes**
   - **Issue:** [#265](https://github.com/fossasia/loungemesh/issues/265)
   - **Pull Request:** [#338](https://github.com/fossasia/loungemesh/pull/338)
   - **Contribution:** Replaced spread-based `String.fromCharCode(...bytes)` encoding across all four Yjs sync paths to prevent `RangeError` on large notes, chunked oversized incremental updates, and isolated concurrent chunked transfers by sender and transfer ID with 160 KiB regression tests.
   - **Status:** Open

3. **Full Session State Reset on Room Leave**
   - **Issue:** [#333](https://github.com/fossasia/loungemesh/issues/333)
   - **Pull Request:** [#336](https://github.com/fossasia/loungemesh/pull/336)
   - **Contribution:** Reset 14 leaked room-scoped Pinia fields in `resetForLeave()` (active polls, reactions, hand raise, whiteboard snapshots, lobby approvals, notes, and feature flags) and added a monotonic fetch generation guard against stale rejoin responses.
   - **Status:** Open

4. **Local Camera Video Reattachment After Leaving Stage**
   - **Issue:** [#331](https://github.com/fossasia/loungemesh/issues/331)
   - **Pull Request:** [#332](https://github.com/fossasia/loungemesh/pull/332)
   - **Contribution:** Fixed black local camera sphere after stepping down from stage/presenter mode by watching `showAvatar` changes, avoiding stopping live tracks during handoff, and guarding async DOM reattachment against rapid stage toggles.
   - **Status:** Open

5. **Preserve Meeting Limit Setting When Editing Scheduled Meetings**
   - **Issue:** [#329](https://github.com/fossasia/loungemesh/issues/329)
   - **Pull Request:** [#330](https://github.com/fossasia/loungemesh/pull/330)
   - **Contribution:** Selected `enforceLimit` in `GET /api/meetings/upcoming` (Prisma/Express), added stale-poll sequencing in `HomePage.vue`, and added unit and PostgreSQL integration tests.
   - **Status:** Open

---
## Featured Projects

1. **[GiftAI (Giftara)](https://github.com/Astro-peek/Gift-Ai-Shop)** · [Live Demo](https://gift-shop-ai.vercel.app)  
   AI-powered gift recommendation and e-commerce platform featuring a Gemini-driven conversational gift concierge, group split payments via Razorpay, and order notifications.  
   *Stack:* `Next.js 14` · `React` · `JavaScript` · `PostgreSQL / Supabase` · `Prisma` · `Google Gemini` · `Razorpay`

2. **[SchemeMatch](https://github.com/Astro-peek/schemematch-)**  
   Civic-tech platform helping citizens discover eligible Indian government welfare schemes through a deterministic weighted rule-based eligibility engine, condition-level explanations, Firestore caching, Google Sheets audit logging, and admin analytics.  
   *Stack:* `React` · `Vite` · `Tailwind CSS` · `Node.js` · `Express` · `Firebase Auth / Firestore / Cloud Functions`

3. **[Red Thread](https://github.com/Astro-peek/red_thread)**  
   AI-driven detective investigation game (EPAM Centre of Excellence, LNCT) where a deterministic FastAPI Case Engine owns progression and truth while a local Ollama LLM streams leak-checked suspect interrogations.  
   *Stack:* `React 19` · `Vite` · `Python` · `FastAPI` · `Pydantic` · `Ollama` · `SSE`

---

## Other Notable Projects

| Project | Description | Stack |
|---|---|---|
| **[Swiggy Mess+](https://github.com/Astro-peek/swiggy-mesh-)** | Campus food discovery and hostel mess digitization platform with prepaid meal subscriptions, HMAC-signed QR meal passes, RBAC, and multilingual support. | `TypeScript` · `Next.js 15` · `React 19` · `Supabase` · `Tailwind CSS` · `Playwright` |
| **[SafeKosh (DhanRaksha)](https://github.com/Astro-peek/DhanRaksha-web-app-)** ([Live](https://dhan-raksha-web-app.vercel.app)) | Micro-savings and microfinance platform for gig workers with UPI AutoPay vaults, chit fund circles, and Polygon blockchain-verified income certificates. | `JavaScript` · `TypeScript` · `Supabase` · `Solidity` · `Razorpay` |
| **[NetSage AI](https://github.com/Astro-peek/NetSageAI_CISCO)** | Human-in-the-loop network diagnostic console for Cisco IOS and Packet Tracer faults using a deterministic rule engine with Gemini fallback. | `Python` · `Streamlit` · `Google Gemini` |
| **[Oil Spill Detection & Polluter Tracing](https://github.com/Astro-peek/Oil_Spill)** | SAR satellite imagery oil-slick detection, drift prediction, backward trajectory tracing, and AIS polluter vessel ranking (SIH 26143). | `Python` · `JavaScript` · `Computer Vision` |
| **[IntelliRide](https://github.com/Astro-peek/EV-charge)** ([Live](https://ev-charge-iota.vercel.app)) | Smart EV charging station finder and trip planner with an integrated Gemini AI assistant. | `React` · `Vite` · `JavaScript` · `Google Gemini` |

---

## Connect

- **LinkedIn:** [linkedin.com/in/paras-gupta-766593200](https://www.linkedin.com/in/paras-gupta-766593200/)
- **Email:** parasgupta548@gmail.com
- **GitHub:** [github.com/Astro-peek](https://github.com/Astro-peek)
