# Interview Master — AI-Powered Interview Preparation Platform

**Interview Master** is a full-stack Generative AI application that analyzes a candidate's resume (PDF) and/or self-description against a target job description using **Google Gemini** to produce an evidence-grounded interview readiness report, an interactive answer practice loop with voice dictation, a checkable 7-day preparation roadmap, a streaming follow-up AI coach, and a tailored ATS-friendly Jake's Resume (LaTeX source + A4 PDF export).

> **Repository & Deployment Layout:** This combined repository showcases both the **Frontend** (deployed separately on **Vercel**) and **Backend** (deployed separately on **Render**) together in one place.

---

## Architecture Overview

```mermaid
flowchart LR
    U["User Browser (Vercel / React 19 + Analytics)"] -->|"httpOnly JWT Cookie + REST / SSE"| API["Express 5 API (Render)"]
    API -->|"OTP, JWT Blacklist, Atomic Token Buckets"| R["Redis"]
    API -->|"Users, Reports & 24h TTL Demo Sessions"| M["MongoDB (Mongoose)"]
    API -->|"Structured JSON + SSE Streaming"| G["Google Gemini (@google/genai)"]
    API -->|"OTP Emails (HTTPS API)"| E["Brevo / Resend"]
    API -->|"Jake's Resume HTML to PDF"| P["Puppeteer"]
```

---

## Core Workflow & Features

### 1. Authentication, Email OTP & Isolated Demo Mode
- **Registration Email OTP:** New signups store a hashed password and SHA-256 hashed 6-digit OTP in **Redis** (`10 min` TTL, `60s` resend cooldown, max `5` attempts) and send verification codes via Brevo/Resend HTTPS API before persisting verified users in MongoDB.
- **Session Auth:** Passwords hashed with `bcryptjs`; JWT stored in `httpOnly`, `sameSite` cookies with Redis token blacklisting on logout.
- **Isolated 24-Hour Demo Mode (`POST /api/auth/demo`):** Each Demo visitor receives an isolated ephemeral account and pre-seeded sample report (`demoExpiresAt` sparse MongoDB TTL index, auto-deleted after 24 hours) so concurrent visitors never share chat history or progress, while still guarding PDF export and keeping sample seeding safe.
- **Atomic Redis Token Bucket Rate Limiting (`rateLimit.middleware.js`):**
  - **Verified users** are keyed by account ID (`req.user.id`); **Demo users** and **auth routes** are keyed by IP (`req.ip` with `trust proxy` enabled) with automatic in-memory fallback.
  - Configured buckets for standard API (`30` cap, `1/s`), auth (`10` cap, `1/min`), cached resume reads (`15` cap, `1/4s`), interactive AI coach/eval (`10` cap / `1/30s`, Demo `5` cap / `1/2m`), and AI report/resume generation (`5` cap / `1/6m`, Demo `2` cap / `1/30m`).
- **Silent Cold-Start Wakeup:** The frontend quietly pings `GET /health` when auth views load so Render wakes up in the background.

### 2. Hardened AI Analysis Pipeline (`POST /api/interview`)
- **Input Caps & Sanitization (`textSanitizer.js`):** Enforces `<= 3MB` and `<= 10 pages` on PDF resumes (`pdf-parse`), `<= 5000` chars on job descriptions, `<= 2500` chars on self-descriptions, and strips invisible/control characters.
- **Prompt-Injection Defense:** System rules and rubrics live strictly in `systemInstruction`, while untrusted user inputs are escaped and wrapped inside `<resume_data>`, `<self_description_data>`, and `<job_description_data>` XML delimiters.
- **Strict Zod Gate + Deterministic Post-Checks:** Gemini structured JSON output is parsed through Zod (`strictInterviewReportSchema`) and checked for score ranges (`0–100`), non-empty grounded evidence/question arrays, sequential 7-day roadmap structure, and `MAX_TOKENS` truncation—triggering **at most 1 conditional repair retry** on failure.

### 3. Interactive Interview Workspace (`/interview/:interviewId`)
- **Evidence-Grounded Scoring & Skill Gaps:** Collapsible `Grounded Breakdown` (`skillsMatch`, `experienceMatch`, `projectRelevance`, `domainFit` with quoted evidence) and collapsible `Skill Gaps` with clickable `JD / Profile / Bridge` details.
- **Practice "My Answer" Evaluation (`1–10`) + Voice Dictation:** Candidates type or dictate answers (via Web Speech API voice-to-text mic) in any question card and click **Evaluate My Answer**. Gemini grades it (`1–10`), lists strengths and missing points, updates the card's `Model Answer` to a tailored rewrite of the user's response (while keeping `originalAnswer` available to compare), and scrolls the card smoothly into view.
- **Checkable 7-Day Roadmap:** Fixed-header scrollable 7-day plan with time budgets, concrete deliverables, atomic MongoDB task checkboxes (`$addToSet` / `$pull`), live `Study Progress` bar, and green checkmarks for completed days.
- **Streaming Follow-Up Interview Coach:** Slide-over drawer supporting explicit question pinning (**Ask Coach**), automatic `Q#` / `Day #` reference resolution, true **Server-Sent Events (SSE)** token streaming (`generateContentStream`) paired with a smooth word-by-word typewriter renderer, formatted Markdown output, and collapsible suggested follow-ups.
- **Tailored Jake's Resume (LaTeX + PDF) & Data Privacy:** Generates an authentic, zero-hallucination tailored resume mapped to Jake Gutierrez's LaTeX template (`resumeTemplate.js`) with in-app preview, copy/download `.tex`, revision-prompt regeneration, and Puppeteer PDF export (cached reads skip heavy AI generation). Users can permanently delete any report and its stored resume data (`DELETE /api/interview/report/:interviewId`).
- **Global Error Toasts & Analytics:** Opaque floating toast notifications (`ToastProvider`) keep backend, rate-limit, and AI messages clean without breaking layouts, paired with `@vercel/analytics/react`.

---

## Folder Structure

```text
interview-gen-ai/
├── README.md                          # Unified showcase overview (this file)
├── .gitignore
├── Backend/                           # Express 5 + MongoDB + Redis + Gemini API
│   ├── server.js
│   ├── package.json
│   └── src/
│       ├── app.js                     # CORS allowlist, trust proxy, global error handler
│       ├── config/                    # database.js, redis.js
│       ├── middlewares/               # auth, multer PDF upload, Redis token-bucket limiter
│       ├── models/                    # user.model.js, interviewReport.model.js
│       ├── routes/                    # auth.routes.js, interview.routes.js
│       ├── controllers/               # auth.controller.js, interview.controller.js
│       ├── services/                  # ai.service.js, demoSeed.service.js, email.service.js, temp.js
│       └── utils/                     # resumeTemplate.js, textSanitizer.js
└── Frontend/                          # React 19 + Vite + SCSS SPA
    ├── README.md
    ├── index.html
    ├── package.json
    ├── vercel.json                    # SPA fallback rewrites
    ├── public/logo.svg
    └── src/
        ├── App.jsx                    # Providers + RouterProvider + Vercel Analytics
        ├── app.routes.jsx
        ├── components/toast/          # Global ToastProvider, useToast, Toast.scss
        ├── style/
        └── features/
            ├── auth/                  # AuthContext, useAuth, auth.api, Login, Register, Protected
            └── interview/             # InterviewContext, useInterview, interview.api, Home, Interview
```

---

## Environment Variables

### Backend (`Backend/.env`)
```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
REDIS_URL=your_redis_connection_url
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
CLIENT_URL=https://interview-gen-ai-frontend.vercel.app

# Registration Email OTP (Brevo recommended for Render; Resend also supported)
BREVO_API_KEY=your_brevo_api_key
EMAIL_FROM=your_verified_sender_email
EMAIL_FROM_NAME=Interview Master
```

### Frontend (`Frontend/.env` / `Frontend/.env.production`)
```env
VITE_API_URL=http://localhost:3000
```

---

## Local Development

1. **Start Backend:**
   ```bash
   cd Backend
   npm install
   npm run dev
   ```
2. **Start Frontend:**
   ```bash
   cd Frontend
   npm install
   npm run dev
   ```
3. **Verify Frontend Lint & Build:**
   ```bash
   cd Frontend
   npm run lint
   npm run build
   ```
