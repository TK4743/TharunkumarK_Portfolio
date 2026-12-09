<div align="center">

# TharunkumarK_Portfolio — Interactive Developer Showcase & Systems Architecture Portfolio

[![React](https://img.shields.io/badge/Frontend-React_18-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Build-Vite_6_SSR_Prerender-646CFF?style=flat-square&logo=vite)](https://vite.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind_CSS_v3-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Deployment](https://img.shields.io/badge/Deployment-Netlify_%26_Vercel-success?style=flat-square&logo=netlify)](https://tharunkumark4743.netlify.app/)
[![License](https://img.shields.io/badge/License-Proprietary_%2F_Permission_Required-red?style=flat-square)](LICENSE.md)

**TharunkumarK_Portfolio** is the official production developer portfolio web application for Tharunkumar K. Deployed at [tharunkumark4743.netlify.app](https://tharunkumark4743.netlify.app/) (with pre-configured `netlify.toml` and `vercel.json`), it is a statically prerendered React 18 + Vite 6 showcase highlighting 7 flagship engineering projects (alongside 33 GitHub repositories tracked in `contributionData.ts`), architectural breakdowns, interactive 20-palette theming, command navigation, and a dedicated VSB Engineering College GitHub showcase route.


</div>

---

## 1. 📌 Problem Statement & Context

Standard developer portfolio templates are generic and uninformative:
- **Surface-Level Project Displays**: Most portfolios show simple project cards with screenshots and a generic 'View Demo' button without explaining architectural design decisions.
- **Poor Performance & Slow SPA Hydration**: Client-only React SPAs without build-time HTML prerendering delay initial content paint for recruiters and search crawlers.
- **Broken Links & Stale Demos**: Unmaintained portfolios often contain broken links to inactive demo deployments.

---

## 2. 🔍 Existing Solutions & Critical Gaps

| Portfolio Platform | Architectural Depth | Delivery Mechanism | Verification Rigor |
| :--- | :--- | :--- | :--- |
| **Generic Template Sites** | Shallow descriptions | Client-only bundle with unindexed routes | Unverified claim assertions |
| **Tharunkumar K Portfolio** | **Deep architectural case studies across 7 flagship systems** | **Vite 6 build-time SSR prerendering (`prerender.js`) for instant HTML** | **Direct GitHub repository & live deployment links** |

---

## 3. 💡 Proposed Solution & Architectural Innovation

The portfolio delivers a **Static-Prerendered Engineering Showcase**:
- **Bright Slate Design & 20 Color Palettes**: Clean `bg-slate-50` visual system featuring 20 switchable color themes (`THEMES`), custom cursor spotlight, `TiltCard` interactions, and `CommandPalette` (`Ctrl+K`).
- **Filterable Systems Showcase**: Allows visitors to filter curated projects across `All Projects`, `Full-Stack & Web`, `AI & Systems`, and `IoT & Embedded` (`src/constants.ts`).
- **Build-Time SSR & Dedicated Routes**: Uses `src/entry-server.tsx` and `prerender.js` (`ReactDOMServer.renderToString`) to pre-generate static HTML for `/` and `/vsb-engineering-college-github-profiles/` (`VsbShowcase.tsx`).
- **Interactive On-Device Assistant & Telemetry**: Embeds a client-side keyword-matched `AIChatbot` (`QA_DATABASE`, zero external LLM API calls) and contribution snapshot data (`src/contributionData.ts`: 33 repos, 6,081 commits, 6,266 total contributions) with JSON-LD Schema metadata.

---

## 4. ⚙️ Technical Approach & System Architecture

```mermaid
flowchart TD
    Visitor["Recruiter / Technical Lead"] --> CDN["Netlify / Vercel Static CDN Edge"]
    CDN --> HTML["Prerendered Static HTML (Vite 6 SSR via prerender.js)"]
    HTML --> ReactApp["React 18 Client Hydration (src/App.tsx)"]
    ReactApp --> PortfolioView["Main Portfolio View (/)"]
    ReactApp --> VsbView["VSB Showcase Route (/vsb-engineering-college-github-profiles/)"]
    PortfolioView --> FilterProjects["4-Category Project Grid (7 Flagship Projects)"]
    PortfolioView --> ThemeCmd["20-Palette Theme Switcher & Command Palette (Ctrl+K)"]
    PortfolioView --> ChatBot["Client-Side AIChatbot (QA_DATABASE)"]
```

### 📐 High-Level Architectural Flowchart:

1. **Build-Time SSR Prerendering (`src/entry-server.tsx`, `prerender.js`)**: Runs `vite build && vite build --ssr` followed by `node prerender.js` to serialize static HTML routes directly into `dist/` with JSON-LD SEO markup and Google Tag Manager support.
2. **Interactive Client State (`src/App.tsx`, `src/constants.ts`)**: Manages theme palette selection across 20 presets, `Ctrl+K` `CommandPalette` search, 3D tilt cards (`TiltCard`), and client-side project filtering without requiring a backend database.
3. **Resilient Offline Keyword Assistant (`AIChatbot.tsx`)**: Answers recruiter queries instantaneously against a structured local `QA_DATABASE` with zero API latency or token failures.

---

## 5. 📈 Quantifiable Impact & Measurable Benefits

- **Fast Initial Contentful Paint**: Build-time SSR HTML prerendering serves complete markup immediately before React hydration.
- **High Recruiter Engagement**: Technical recruiters inspect architectural rationales, `Ctrl+K` quick-jump targets, and the dedicated VSB College GitHub showcase route in one place.
- **Zero Backend Failure Surface**: Pure static React 18 + Vite 6 bundle runs seamlessly across Netlify CDN (`netlify.toml`) and Vercel (`vercel.json`).

---

## 6. 🚀 Feasibility, Operational Viability & Scalability

- **Continuous Deployment**: Automated git push deployments via Netlify and Vercel static build pipelines (`npm run build`).

---

## Author & Engineering Credentials
<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🔍 <b>FINDORA AI</b> — 6-Signal Campus Lost &amp; Found Intelligence Network &amp; Telegram Bot &nbsp;<a href="https://github.com/Tharun4743/findora-ai"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://findoravsbec.vercel.app"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🧠 <b>TK-Vault (AURA)</b> — Sovereign Document Intelligence &amp; Air-Gapped Local RAG Engine &nbsp;<a href="https://github.com/Tharun4743/TK-Vault"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a><br/>
        • 🛡️ <b>SecureMailScope</b> — AI-Assisted Cryptographic Email Security Posture Engine &amp; MV3 Extension &nbsp;<a href="https://github.com/Tharun4743/SecureMailScope"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>
      </p>
      <p>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>
