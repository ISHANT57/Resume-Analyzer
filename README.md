# ResumeAI: Resume Analyzer

Upload a PDF or DOCX resume and get an ATS-readiness score, a list of concrete issues, job-description matching and AI-assisted rewrites.

**Live:** https://resume-ai-frontend-8f88.onrender.com (the API runs on Render's free tier, so the first request after a while can take some time to wake it up)

![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black)
![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google&logoColor=white)

![ResumeAI home page](artifacts/resume-analyzer/public/opengraph.jpg)

## Overview

ResumeAI parses an uploaded resume, scores it with a rule-based engine and explains what is holding it back with an applicant tracking system (ATS). The core scoring, ATS checks and keyword matching run on the server without AI. Google Gemini is used for the rewrite and deeper analysis tools. Every analysis is saved, so you can come back to past results and see how your scores change over time.

## Features

- **Upload** PDF or DOCX files up to 10 MB, or load a built-in demo resume.
- **Scores**: an overall score combining section completeness (20%), content quality (30%), ATS compatibility (35%) and tailoring (15%; currently a fixed baseline value).
- **ATS checks**: parse quality, formatting problems, section headings, keyword density, link issues and simulated recruiter filters.
- **Job match**: paste a job description to see matched and missing keywords.
- **AI improvements** (Gemini): rewrites of weak bullet points and a personalised action plan.
- **Power tools** (Gemini): Role Analyzer, Recruiter Simulation, Benchmarking, Bullet Improver, Red Flag Scanner, Padding Detector and Career Trajectory.
- **History**: past analyses with a score trend chart.

## Tech stack

- **Frontend:** React, Vite, Tailwind CSS, shadcn/ui (Radix), Framer Motion, Recharts, Wouter, TanStack Query
- **Backend:** Node.js, Express 5, Multer, pdf-parse, Mammoth, Pino
- **Database:** PostgreSQL with Drizzle ORM
- **AI:** Google Gemini (`@google/genai`)
- **API contract:** OpenAPI spec with Orval-generated React Query hooks and Zod schemas
- **Tooling:** pnpm workspaces, TypeScript, esbuild
- **Hosting:** Render, as a Node web service for the API and a static site for the frontend (`render.yaml`)

## How it works

```mermaid
flowchart LR
    UI[React frontend] -->|upload / analyze| API[Express API]
    API --> P[pdf-parse / Mammoth]
    P --> S[Rule-based scoring + ATS engine]
    API -->|AI tools| G[Gemini]
    API --> DB[(PostgreSQL)]
```

The uploaded file is stored in PostgreSQL (base64-encoded, so no disk storage is needed) and text is extracted with pdf-parse or Mammoth. The scoring module and ATS engine produce the scores and issue list, which are saved as an analysis record. The AI endpoints send the extracted resume text to Gemini and return structured suggestions.

There are no user accounts: the history view lists recent analyses from everyone using the same deployment.

## Getting started

### Prerequisites

- Node.js 24
- pnpm (installing with npm or yarn is blocked)
- A PostgreSQL database
- A Google AI Studio API key for Gemini

### Install

```bash
git clone https://github.com/ISHANT57/Resume-Analyzer.git
cd Resume-Analyzer
pnpm install
```

### Environment variables

The servers read these from the shell environment (no `.env` file is loaded automatically).

**API server**

| Variable | Required | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Yes | PostgreSQL connection string |
| `GEMINI_API_KEY` | Yes | Gemini API key; the server will not start without it |
| `PORT` | Yes | Port for the API server |
| `ALLOWED_ORIGINS` | No | Comma-separated frontend origins allowed by CORS (all origins are allowed if unset) |

**Frontend**

| Variable | Required | Purpose |
| --- | --- | --- |
| `VITE_API_URL` | Yes, unless the API is served from the same origin | Base URL of the API server |
| `PORT` | No | Dev server port (defaults to 5173) |
| `BASE_PATH` | No | Base path for the app (defaults to `/`) |

### Run locally

```bash
# 1. Create the database tables
DATABASE_URL=<your connection string> pnpm --filter @workspace/db run push

# 2. Start the API server (builds, then runs on PORT)
DATABASE_URL=<...> GEMINI_API_KEY=<...> PORT=8080 pnpm --filter @workspace/api-server run dev

# 3. In another terminal, start the frontend
VITE_API_URL=http://localhost:8080 pnpm --filter @workspace/resume-analyzer run dev
```

Then open `http://localhost:5173`.

To regenerate the API client after changing `lib/api-spec/openapi.yaml`:

```bash
pnpm --filter @workspace/api-spec run codegen
```

## Project structure

```
artifacts/
  api-server/        Express API; resume routes, parser, scoring and ATS engine in src/routes/resume/
  resume-analyzer/   React frontend (Home, Analyze, Improve, Tools, History pages)
lib/
  api-spec/          OpenAPI spec and Orval config
  api-client-react/  Generated React Query hooks
  api-zod/           Generated Zod schemas
  db/                Drizzle schema (resumes, analysis_results) and database client
  integrations-gemini-ai/  Gemini client
render.yaml          Render deployment config
```
