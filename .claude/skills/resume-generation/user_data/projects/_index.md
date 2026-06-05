# KARTHIK M P — PROJECT INDEX
# LLM INPUT FILE — DO NOT SUMMARIZE OR PARAPHRASE THIS FILE
# Use exact tech_stack values, exact metrics, and exact project names when generating resume output.

This index is ALWAYS read. It holds group rules + role slices + the file map.
Project bodies (description / metrics / tech_stack) live in the domain files below.
Read ONLY the domain file(s) that match the classified role — see WHICH FILE TO READ.

---

## HOW TO READ PROJECT FILES

Each project entry contains:
- `ROLE_SIGNAL` — which role families this project best fits (use for selection)
- `tech_stack` — only these values may appear in \resumeProjectHeading
- `metrics` — use these verbatim as the quantified tail of STAR bullets
- `description` — context for writing bullet narratives
- `GROUP` — grouping rules are in the PROJECT GROUPS section below

---

## WHICH FILE TO READ (by classified role from Step 2)

| Classified role | Read these files |
|-----------------|------------------|
| ai_agent | `ai_agent.md` |
| backend | `web.md` + `ai_agent.md` |
| frontend | `web.md` |
| data_science | `data_science.md` |
| full_stack | `web.md` + `ai_agent.md` |
| systems / security | `systems.md` |

If JD spans domains (e.g. ML + backend), read the union of matching files.

### File → projects map
- `ai_agent.md` — Resume Tailoring Agent | Reddit & 4chan Knowledge-Graph RAG Index
- `web.md` — Career Assistant Extension (MV3) | Social Media Analytics Platform | Kabaddi Event Management App | Flask Chat Application
- `data_science.md` — AI Job Analyzer | Placement Prediction System | NYC Motor Vehicle Collisions | Fake News LSTM | Lane Detection (OpenCV)
- `systems.md` — Hashassin Password Cracking Suite

---

## PROJECT GROUPS

Group members may live in DIFFERENT files. When you read more than one domain file, the group rule still applies across them.

### GROUP: Social Media Intelligence Suite
**Members:** Social Media Analytics Platform (`web.md`) | Reddit & 4chan Knowledge-Graph RAG Index (`ai_agent.md`)
**Rule:** NEVER show both members in the same resume. If both would be selected, keep the one whose role_slice best fits the JD. Fill the second slot from a different group.

**Role slices:**

**frontend slice → use project: Social Media Analytics Platform**
Emphasize: Next.js + TypeScript dashboard, TanStack React Query, Axios, ApexCharts, React Simple Maps, UI performance, server-state management, dynamic chart rendering, responsive layout
De-emphasize: Rust ingestion workers, Faktory, TimescaleDB schema, LangChain agent internals

**backend slice → use project: Social Media Analytics Platform**
Emphasize: FastAPI services, TimescaleDB time-series schema, Faktory background workers, Rust SQLX ingestion pipeline, Google Perspective API integration, Docker deployment, incremental crawling with cold-start and resume strategies
De-emphasize: ApexCharts, React Simple Maps, frontend state management

**ai_agent slice → use project: Reddit & 4chan Knowledge-Graph RAG Index**
Emphasize: LangChain NL-to-SQL agent, LlamaIndex RAG pipeline, Neo4j knowledge graph construction, OpenAI triplet extraction, vector databases, incremental ingestion checkpointing, cross-platform discourse reasoning
De-emphasize: frontend dashboard, CSS, chart libraries

---

### GROUP: Career Automation Suite
**Members:** Career Assistant — Side Panel Extension (MV3) (`web.md`) | Resume Tailoring Agent (`ai_agent.md`)
**Rule:** NEVER show both members in the same resume. If both would be selected, keep the one whose role_slice best fits the JD. Fill the second slot from a different group.

**Role slices:**

**frontend slice → use project: Career Assistant — Side Panel Extension (MV3)**
Emphasize: Manifest V3 Chrome extension, React, TypeScript, Vite, Tailwind CSS, Firebase Auth (Email + Google OAuth), Firestore history tracking, signed-URL PDF download flow, demo mode, theme toggle, responsive side-panel layout optimized for narrow viewports
De-emphasize: LangGraph orchestration, LaTeX compilation, LLM provider routing, pdflatex internals

**backend slice → use project: Resume Tailoring Agent**
Emphasize: FastAPI server, Firebase Auth, Firestore job tracking, Firebase Storage for PDF hosting, MD5-keyed resume cache (44,000+ entries), LaTeX regex templating, multi-provider LLM fallback (OpenAI, Gemini, Moonshot), 99.8% pdflatex compilation success rate, Docker deployment
De-emphasize: Chrome extension UI, side-panel layout, Vite config

**ai_agent slice → use project: Resume Tailoring Agent**
Emphasize: LangGraph multi-step orchestration pipeline, JD analysis, company web research, batched project scoring via LLM, intelligent skill filtering with post-processing, LaTeX section generation without layout drift, multi-provider LLM support with graceful degradation, guaranteed 1-page ATS-optimized PDFs
De-emphasize: Chrome extension UI, Firebase Storage upload details, pdflatex compilation flags
