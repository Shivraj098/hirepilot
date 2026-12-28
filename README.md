# HirePilot

**AI-assisted resume analysis and job application management.**

HirePilot helps users organize resumes and job opportunities, inspect resume-to-role alignment, and manage tailored versions as part of an application workflow. It combines document extraction and deterministic scoring logic with Gemini-generated analysis and recommendations.

> HirePilot is a career-support tool. Its scores and suggestions are heuristic outputs, not a hiring decision, a guarantee of ATS compatibility, or professional career advice.

## What it does

### Resume workspace

- Upload PDF and DOCX resumes (the upload action enforces a 5 MB limit and checks the declared file type).
- Extract document text and convert it into structured resume content.
- Store resumes as versioned records, including base and tailored version types.
- Keep parent/child relationships between versions so alternative resume iterations can be represented.
- Export resume content to PDF and DOCX.

### Resume analysis

- Calculate profile, content, skills, experience, and ATS-related scores.
- Compare resume skills and content with skills extracted from a job description.
- Identify matched, weak, and missing keywords.
- Generate additional strengths, weaknesses, missing-skill suggestions, and role recommendations through Gemini.
- Store analysis results and score history against resume versions.

### Job workflow

- Save jobs with company, role, location, source URL, and description.
- Import job details from a URL and extract structured job fields.
- Track application progress using SAVED, APPLIED, INTERVIEW, OFFER, and REJECTED statuses.
- Store job analyses, resume/job match results, and application records.
- Generate skill-gap and interview-preparation records associated with jobs.

The Prisma schema also models LinkedIn profile and portfolio analysis records, AI suggestions, activities, and a per-user AI result cache. Feature availability should be verified in the UI before treating every schema entity as a completed user workflow.

## Architecture

HirePilot is a Next.js App Router application with server actions and server-side feature modules. Prisma is used for persistence; the AI orchestration layer is separated from resume/job domain services.

~~~mermaid
flowchart TD
  U[Authenticated user] --> UI[Next.js App Router]
  UI --> ACT[Server actions]
  ACT --> AUTH[NextAuth session and ownership checks]
  ACT --> DOC[PDF / DOCX extraction]
  DOC --> PARSE[Structured resume content]
  PARSE --> DB[(PostgreSQL via Prisma)]
  PARSE --> SCORE[Deterministic scoring and ATS analysis]
  SCORE --> ORCH[Resume analysis orchestrator]
  ORCH --> AI[Gemini JSON completion]
  AI --> CACHE[User-scoped AI cache and request guard]
  CACHE --> DB
  SCORE --> DB
  UI --> JOB[Job tracking and URL import]
  JOB --> DB
  DB --> EXPORT[PDF / DOCX export]
~~~

### Engineering decisions visible in the code

- **Resume versions are first-class records.** Resume content is stored as JSON on ResumeVersion, with BASE and TAILORED version types and parent-child links.
- **Ownership is checked before document processing.** The upload action obtains the signed-in user and verifies resume ownership before parsing the uploaded file.
- **Scoring and narrative analysis are separated.** The analysis pipeline calculates numerical scores and keyword matches, then requests additional narrative intelligence from Gemini.
- **AI results are cached.** The orchestration layer builds a prompt hash and includes the user ID in the cache input when one is supplied.
- **AI requests have a guard.** The current guard counts recent AI-related activity records in a one-minute window.

## Technology

| Area | Technologies |
|---|---|
| Application | Next.js 16, React 19, TypeScript |
| UI | Tailwind CSS 4, Radix UI, Framer Motion |
| Authentication | NextAuth 4 credentials provider, JWT sessions, bcryptjs |
| Database | PostgreSQL, Prisma 7, Neon serverless adapter / Prisma Accelerate |
| AI | Google Gemini via @google/genai |
| Validation | Zod |
| Document processing | PDF parsing, Mammoth for DOCX input, PDF and DOCX export libraries |
| Tooling | ESLint, TypeScript |

## Getting started

### Requirements

- A Node.js version supported by the Next.js version in package.json
- npm
- A PostgreSQL-compatible database
- A Prisma Accelerate URL for runtime database access
- A Gemini API key for AI-powered workflows

### Install

~~~bash
git clone https://github.com/Shivraj098/hirepilot.git
cd hirepilot
npm ci
~~~

Create .env.local in the repository root. The repository currently does not include an env example file, so configure the variables referenced by the source:

| Variable | Purpose |
|---|---|
| DATABASE_URL | Prisma CLI datasource configured in prisma.config.ts |
| PRISMA_ACCELERATE_URL | Prisma Client runtime connection |
| AUTH_SECRET | NextAuth signing/encryption secret |
| GEMINI_API_KEY | Gemini API access for AI features |

Do not commit real credentials. Keep all service keys server-side.

### Prepare the database

Generate the Prisma client:

~~~bash
npx prisma generate
~~~

The current repository contains prisma/schema.prisma but no checked-in prisma/migrations directory. For a disposable local development database, synchronize the schema with:

~~~bash
npx prisma db push
~~~

Before using a shared or production database, establish and commit a proper migration history rather than treating db push as a deployment migration strategy.

### Run the application

~~~bash
npm run dev
~~~

Open http://localhost:3000.

### Available scripts

~~~bash
npm run dev
npm run lint
npm run build
npm run start
~~~

The current root package manifest does not define a test script or a dedicated typecheck script. This repository review did not execute the build or validate external AI/database services.

## Repository layout

~~~text
src/app/                  App Router pages, dashboard and API routes
src/components/           Shared interface components
src/lib/auth.ts           Current-user lookup
src/lib/db/               Prisma client configuration
src/server/actions/       Resume, job, analysis and interview actions
src/server/ai/core/       Gemini client, cache, guard and orchestration
src/server/ai/resume/     Resume extraction, ATS and profile analysis
src/server/ai/job/        Job extraction, analysis and matching
src/server/ai/skills/      Skill-gap analysis
src/server/features/      Resume, job, application, analysis and version services
src/server/resume-parser/ PDF and DOCX text extraction
src/server/export/        PDF and DOCX export
prisma/schema.prisma      Persistence model
~~~

## Deployment

No public deployment URL is currently recorded in the repository metadata. A deployment needs the database, Prisma Accelerate, authentication, and Gemini configuration described above.

## Security and operational notes

This repository is an active engineering project, not a security audit or a guarantee of production readiness.

- The Prisma client currently logs the first 50 characters of PRISMA_ACCELERATE_URL; remove this logging before using a credential-bearing URL in an environment where logs are retained or shared.
- Job import fetches a user-provided URL. Add SSRF protections (scheme and hostname allowlisting, private/reserved IP blocking, redirect validation, and response-size/time limits) before exposing this workflow to untrusted URLs.
- The AI request guard currently fails open when its database count fails; review whether AI operations should instead be blocked or bounded during guard outages.
- Add automated tests for ownership boundaries, upload validation, URL import, analysis/version lifecycle, and AI fallback behavior.

## License

No license file is currently present in this repository.
