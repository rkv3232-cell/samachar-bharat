# 📰 Samachar Bharat & Automatic Newspaper Generator

[![Live Portal](https://img.shields.io/badge/Live_Portal-samachar--bharat--liard.vercel.app-0878F9?style=for-the-badge&logo=vercel&logoColor=white)](https://samachar-bharat-liard.vercel.app)
[![SHARV Demo](https://img.shields.io/badge/SHARV_Demo_Page-View_Full_Info-F5C64C?style=for-the-badge)](https://sharv-systems.web.app/demos/samachar-bharat)
[![Next.js 15](https://img.shields.io/badge/Next.js-15.1-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org)
[![React 19](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

> **Media & Publishing Technology flagship under [SHARV SYSTEMS](https://sharv-systems.web.app).**
>
> A complete digital Hindi newsroom portal paired with an **AI-Powered Automatic Newspaper Generator (ई-अखबार निर्माता)**—turning real field journalist notes, DOCX/PDF/TXT files, and photos into structured web stories and print-ready multi-page newspaper PDFs.

---

## 🌟 Core Modules

### 1. 🗞️ Automatic Newspaper Generator (`/admin/newspaper`, `/editor`, `/newspaper`)
- **Multi-Format Ingestion**: Supports `.txt` (UTF-8 Devanagari), `.docx` (`mammoth`), `.pdf` (`pdf-parse` + Gemini OCR), high-res images, and direct reporter note paste.
- **Multi-Report Boundary Detection**: Automatically splits single field-note dumps containing multiple reports (using dividers `---`, datelines, or `संवाददाता -` headers) while preserving original text.
- **AI Editorial Desk with Factual Guardrails**:
  - Generates polished Hindi news drafts, 3 headline tiers (*Short*, *Standard*, *Descriptive*), and 3 story lengths (*Brief*, *Standard*, *Feature*).
  - Flags missing dates, unverified claims, or lacking hospital/police attribution rather than inventing facts.
  - Automatic offline heuristic fallback when AI limits are reached.
- **Print-Ready PDF Suite**: Exports high-DPI masthead & multi-column Hindi newspaper editions via `jsPDF` & `html-to-image`.

### 2. 📱 Digital News Portal & Press Verification
- **Public Portal**: Category sorting (`uttar-pradesh`, `desh`, `videsh`, `rajniti`, `crime`, `karobar`, `dharm`, `sports`, `lifestyle`), `/explore`, `/live`, `/bookmarks`, `/community`, and `/post/[id]`.
- **Press ID Verification (`/verify-press-id`)**: Digital credential verification for reporters and editorial staff.
- **Role-Based Newsroom (`/admin`, `/editor`)**: Strict separation between `owner`/`admin`, `editor`, and `reporter` workflows.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework** | Next.js 15.1 (App Router), React 19, TypeScript |
| **Styling & Motion** | Tailwind CSS, `@tailwindcss/typography`, Framer Motion, Lucide React |
| **AI & Editorial** | `@google/generative-ai` (Gemini), `react-quill-new`, `sanitize-html`, `react-markdown` |
| **Document & PDF Pipeline** | `jspdf`, `html-to-image`, `mammoth`, `pdf-parse`, `rss-parser`, `recharts` |
| **Backend & Media** | `firebase`, `firebase-admin`, `cloudinary`, `hls.js` |
| **Mobile App** | `@capacitor/core`, `@capacitor/android` |

---

## 📁 Project Highlights

```text
samachar-bharat/
├── src/
│   ├── app/
│   │   ├── admin/newspaper/       # Admin Automatic Newspaper Generator
│   │   ├── editor/                # Editor workspace & layout composer
│   │   ├── newspaper/             # Public E-Paper / Newspaper view
│   │   ├── api/                   # Auth verify, newspaper, and posts APIs
│   │   ├── post/[id]/             # Article detail view
│   │   └── verify-press-id/       # Reporter Press ID verification
│   ├── components/                # AIAssistant, Navbar, newspaper/ & home/ UI
│   └── lib/                       # ai/ (Gemini router), newspaper/, posts.ts
├── scripts/                       # PDF suite & regression verification scripts
├── NEWSPAPER_GENERATOR_GUIDE.md   # Full newsroom production system manual
├── firebase.json & firestore.rules
└── package.json
```

---

## 🚀 Quickstart

```bash
# 1. Clone & install dependencies
git clone https://github.com/rkv3232-cell/samachar-bharat.git
cd samachar-bharat
npm install

# 2. Configure .env.local (Firebase, Gemini, Cloudinary)

# 3. Run development server
npm run dev

# 4. Build for production
npm run build
npm run start
```

---

<p align="center">
  <strong>Samachar Bharat</strong> · Part of the <a href="https://sharv-systems.web.app">SHARV SYSTEMS</a> Ecosystem · <a href="https://sharv-systems.web.app/demos/samachar-bharat">View Demo Page</a>
</p>
