# PROJECTS — WEB / FRONTEND / FULL-STACK / BACKEND SERVICES
# LLM INPUT FILE — DO NOT SUMMARIZE OR PARAPHRASE THIS FILE
# Read `_index.md` for HOW TO READ, PROJECT GROUPS, and role slices.

---

### PROJECT: Career Assistant — Side Panel Extension (MV3)
**ROLE_SIGNAL:** frontend, full-stack, browser-extension, react, firebase
**GitHub:** https://github.com/Karthik-MP/career-assistant-extension

**tech_stack:**
React, TypeScript, Vite, Tailwind CSS, Firebase Auth, Firestore, Firebase Storage, Chrome Extension API (MV3), chrome.sidePanel, REST APIs, Signed URLs

**description:**
- Manifest V3 Chrome/Brave/Chromium browser extension with side panel UI for resume and cover letter generation
- Authentication via Email/Password (email verification) and Google OAuth using Firebase Auth with secure session management
- Resume ZIP upload-and-reuse system: upload LaTeX resumes once, leverage across all future applications
- Generation history tracking in Firestore storing company name, job title, job description preview, and generated artifacts per user
- Dual PDF download system (Resume + Cover Letter) with browser Save As dialogs, plus Email Draft clipboard copy for recruiter outreach
- Theme toggle (system/browser theme default) and responsive Tailwind CSS design optimized for narrow side panel layout
- Demo mode for offline UI testing without API connection; signed URL responses for PDF downloads

**metrics:**
- Supports Email/Password and Google authentication with email verification
- Enables unlimited resume reuse across all job applications
- Stores unlimited generation history with searchable job metadata
- Provides direct PDF downloads and clipboard email draft copy
- Includes demo mode for offline testing and user onboarding
- Responsive side panel UI with system theme integration

**GROUP:** Career Automation Suite (see _index.md)

---

### PROJECT: Social Media Analytics Platform
**ROLE_SIGNAL:** backend, full-stack, data-engineering, ai-agent, python, fastapi, rust, timescaledb
**GitHub:** https://github.com/Karthik-MP/smdsp-dashboard/

**tech_stack:**
Python, FastAPI, PostgreSQL, TimescaleDB, Rust, SQLX, Faktory, Docker, LangChain, CopilotKit, Google Perspective API, psycopg2, Pandas, Matplotlib, Uvicorn, Next, React, TypeScript, Tailwind CSS, ApexCharts, React Simple Maps, Axios, TanStack React Query

**description:**
- Cross-platform analytics platform comparing engagement patterns across 4chan and Reddit with AI-powered insights
- Continuously ingests posts from 4chan boards and Reddit subreddits, persists in TimescaleDB for time-series analysis
- Separate collectors for 4chan and Reddit with cold-start and incremental crawling, ETL pipelines, and configurable source lists
- Faktory for background job processing to enable long-running, hands-off ingestion and scoring workflows
- Google Perspective API for per-post toxicity scoring at ingest to enable moderation-aware analytics
- Dual PostgreSQL/TimescaleDB databases with SQLX/Rust migrations alongside Python tooling for reproducible deployments
- LangChain-based AI agents and CopilotKit integrations for natural-language SQL queries and automated insight generation
- Backend APIs with FastAPI; Next.js + TypeScript frontend with ApexCharts and React Simple Maps visualizations
- Plotting and analysis utilities for activity snapshots, toxicity comparisons, keyword trends, platform comparison dashboards

**metrics:**
- Supports continuous ingestion across multiple 4chan boards and Reddit subreddits
- Persists time-series data in TimescaleDB for efficient querying and analysis
- Applies toxicity scoring at ingest using Perspective API to enable moderation-aware analytics
- Built interactive dashboards for board/subreddit-level analytics and platform comparisons
- Added AI agent for natural-language SQL queries enabling non-technical analysts to explore data
- Provides migration scripts and repeatable deployment with Docker and Faktory workers

**GROUP:** Social Media Intelligence Suite (see _index.md)

---

### PROJECT: Kabaddi Event Management App
**ROLE_SIGNAL:** full-stack, backend, java, spring-boot, react
**GitHub:** https://github.com/Karthik-MP/kabaddi_event_management

**tech_stack:**
React, Spring Boot, Java, Spring Security, JWT, Spring Data JPA, MySQL, REST API, Axios, Maven, Postman

**description:**
- Full-stack web application for Kabaddi League management with React frontend and Spring Boot backend
- Role-based access control with JWT authentication for admin and user functionalities via Spring Security
- Admin features: managing referees, teams, venues with CRUD operations via REST APIs
- User-facing features: event booking, booking history, booking modifications with React and Axios
- MySQL database with Spring Data JPA for efficient data management and persistence

**metrics:**
- Successfully improved Kabaddi League management efficiency
- Enhanced user experience in online booking system
- Simplified event management workflow
- Implemented secure role-based authentication system

**GROUP:** none

---

### PROJECT: Flask Chat Application with WebSockets and MongoDB
**ROLE_SIGNAL:** backend, devops, docker, kubernetes, python
**GitHub:** https://github.com/Karthik-MP/Flask-Chat-Application

**tech_stack:**
Python, Flask, WebSockets, MongoDB, Docker, Kubernetes

**description:**
- Real-time Flask chat application using WebSockets for live messaging and MongoDB for message persistence
- Containerized Flask app and MongoDB with Docker; deployed to Kubernetes with 3-replica Flask deployment for high availability
- Scalable architecture using Kubernetes services and configuration for production-like orchestration

**metrics:**
- Multi-replica deployment (3 replicas) for high availability
- Persistent message storage in MongoDB
- Containerized images published to Docker Hub

**GROUP:** none
