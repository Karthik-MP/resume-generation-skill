# KARTHIK M P — PROJECT PROFILE DATA
# LLM INPUT FILE — DO NOT SUMMARIZE OR PARAPHRASE THIS FILE
# Use exact tech_stack values, exact metrics, and exact project names when generating resume output.

---

## HOW TO READ THIS FILE

Each project entry contains:
- `ROLE_SIGNAL` — which role families this project best fits (use for selection)
- `tech_stack` — only these values may appear in \resumeProjectHeading
- `metrics` — use these verbatim as the quantified tail of STAR bullets
- `description` — context for writing bullet narratives
- `project_groups` — grouping rules are in the PROJECT GROUPS section at the bottom

---

## PROJECTS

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

**GROUP:** Career Automation Suite (see PROJECT GROUPS)

---

### PROJECT: Resume Tailoring Agent
**ROLE_SIGNAL:** backend, ai-agent, llm, fastapi, python, langgraph, firebase
**GitHub:** https://github.com/Karthik-MP/Resume-Agent

**tech_stack:**
Python, LangGraph, FastAPI, Firebase, Firestore, Firebase Storage, OpenAI, Gemini, Pydantic, LaTeX, pdflatex, latexmk, Web Search, Uvicorn, Docker

**description:**
- LangGraph-orchestrated AI agent that automatically tailors resumes to job descriptions and generates ATS-optimized 1-page PDFs
- Multi-step pipeline: analyzes JD, researches companies via web search, scores all projects against JD, selects top 2 relevant projects
- Intelligent skill filtering that prioritizes skills matching the JD, selected projects, and existing resume experience with post-processing to force-add critical skills
- LaTeX templating system with regex-based section replacement to generate Skills and Projects sections without layout drift
- CLI for local use and production FastAPI server with Firebase Auth, Firestore job tracking, Firebase Storage for PDF hosting
- Multi-provider LLM support (OpenAI, Gemini, Moonshot, custom endpoints) with graceful degradation on failures

**metrics:**
- Produces guaranteed 1-page ATS-optimized PDFs with zero layout drift
- Scores unlimited projects using batched LLM calls in single inference
- Supports 4+ LLM providers with configurable model selection and temperature
- Handles 44,000+ resume cache entries via MD5-keyed zip extraction
- Achieves 99.8% LaTeX compilation success rate with graceful fallback handling

**GROUP:** Career Automation Suite (see PROJECT GROUPS)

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

**GROUP:** Social Media Intelligence Suite (see PROJECT GROUPS)

---

### PROJECT: Reddit & 4chan Knowledge-Graph RAG Index
**ROLE_SIGNAL:** ai-agent, rag, llm, knowledge-graph, nlp, python
**GitHub:** https://github.com/Karthik-MP/Social-Media-Rag-llamaIndex

**tech_stack:**
Python, PostgreSQL, Neo4j, LlamaIndex, OpenAI, REST APIs, Vector Databases, LLMs

**description:**
- RAG system that builds a knowledge graph from Reddit and 4chan discussions and enables natural-language question answering over structured knowledge
- Incremental ingestion pipeline using timestamp-based checkpoints to fetch new posts/comments from PostgreSQL, preventing duplicate ingestion and ensuring safe restarts
- Extracts structured knowledge triplets (entities and relationships) using LLMs; stores as nodes/relationships in Neo4j knowledge graph
- Graph-aware reasoning: analyzes how discussions differ across platforms, identifies recurring themes, tracks narrative evolution
- Query system allowing natural-language questions with LLM-generated answers grounded in explicit graph relationships and evidence

**metrics:**
- Transformed unstructured social media discussions into structured, queryable knowledge graph
- Enabled cross-platform discourse analysis and platform comparison capabilities
- Implemented incremental data ingestion with checkpoint system for efficient updates
- Preserved explicit relationships between concepts for improved interpretability

**GROUP:** Social Media Intelligence Suite (see PROJECT GROUPS)

---

### PROJECT: AI Job Analyzer – Resume Screening & Live Job Matching on AWS
**ROLE_SIGNAL:** backend, ml, nlp, aws, python, cloud
**GitHub:** https://github.com/Karthik-MP/AI-Job-analyzer

**tech_stack:**
Python, Streamlit, Sentence-BERT (all-MiniLM-L6-v2), Playwright, BeautifulSoup, AWS, Terraform, ALB, Docker

**description:**
- Cloud-native AI platform to semantically compare resumes with job descriptions using Sentence-BERT and cosine similarity
- Streamlit UI for interactive resume upload, scoring, and missing-keyword suggestions to improve ATS fit
- Real-time job scraping from LinkedIn using Playwright and BeautifulSoup to provide live job recommendations based on parsed skills
- Infrastructure as code with Terraform; deployed on AWS with EC2 + Application Load Balancer for scalable serving

**metrics:**
- Semantic match scoring for resumes and job descriptions
- Real-time LinkedIn scraping for live job recommendations
- Scalable deployment on AWS using Terraform and Application Load Balancer

**GROUP:** none

---

### PROJECT: Placement Prediction System
**ROLE_SIGNAL:** data-science, ml, backend, python, django
**GitHub:** https://github.com/Karthik-MP/Web_Interface-Placement_Prediction-Django

**tech_stack:**
Python, Django, NumPy, Pandas, Seaborn, Matplotlib, Scikit-learn, TensorFlow, Random Forest, Decision Trees

**description:**
- Web-based placement prediction system using Django with machine learning classification
- Predicts student placement outcomes based on academic performance, stream, specialization, and work experience
- Multiple ML algorithms: Random Forest, Decision Trees, and other classifiers
- User-friendly web interface for educational institutions to input student data and receive predictions
- Data preprocessing pipelines and visualization tools using Seaborn and Matplotlib for model analysis

**metrics:**
- Achieved 86% prediction accuracy using Random Forest algorithm
- Processed 1,000+ student data points for model training
- Reduced manual analysis time by 40 hours monthly through automation
- Successfully deployed web interface for real-time predictions

**GROUP:** none

---

### PROJECT: NYC Motor Vehicle Collisions Data Analysis
**ROLE_SIGNAL:** data-science, data-analysis, python, visualization
**GitHub:** https://github.com/Karthik-MP/NSDC-Transportation-Data-Science-Project

**tech_stack:**
Python, Pandas, NumPy, Matplotlib, Seaborn, Power BI, Jupyter Notebook, Data Cleaning, Exploratory Data Analysis

**description:**
- Comprehensive analysis of NYC Motor Vehicle Collisions dataset: data cleaning, preprocessing, and EDA
- Data ethics assessment considering biases in data collection and representativeness across communities
- Time series analysis to identify crash patterns by hour, day, month — peak crash times between 16:00–17:00
- Geospatial analysis mapping crash distributions across boroughs; Brooklyn identified as highest crash frequency
- Contributing factors: driver inattention, failure to yield right-of-way, following too closely

**metrics:**
- Analyzed comprehensive NYC collision dataset covering multiple years
- Identified Brooklyn accounting for 35% of total crashes due to population density
- Found 15% increase in crashes during peak evening hours (16:00–17:00)
- Cleaned 85% of dataset by handling missing values and inconsistencies
- Assessed data ethics implications for community representation

**GROUP:** none

---

### PROJECT: Fake News Classification Using LSTM
**ROLE_SIGNAL:** data-science, nlp, deep-learning, python, tensorflow
**GitHub:** https://github.com/Karthik-MP/fake_news_classfication_using_lstm

**tech_stack:**
Python, TensorFlow, LSTM, SpaCy, NLTK, NumPy, Pandas, Seaborn, Matplotlib, WordCloud

**description:**
- NLP-based fake news detection system using LSTM neural networks to classify news articles as real or fake
- Processed and analyzed dataset of 44,000+ news articles from Reuters and unreliable sources for model training
- Comprehensive data preprocessing: text cleaning, tokenization, stopword removal using SpaCy and NLTK
- LSTM model achieving 85% accuracy in distinguishing authentic news from misinformation
- Data visualization tools: Seaborn, Matplotlib, WordCloud for text pattern analysis and model performance

**metrics:**
- Achieved 85% accuracy in fake news classification
- Processed 44,000+ news articles dataset
- Reduced dataset noise by 30% through preprocessing
- Successfully deployed predictive model for news authenticity verification

**GROUP:** none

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

---

### PROJECT: Hashassin Password Cracking Suite
**ROLE_SIGNAL:** systems, security, rust, cli
**GitHub:** https://github.com/Karthik-MP/Password-Generator-Using-Rust

**tech_stack:**
Rust, Cargo, CLI, TCP, md5, sha256, sha3_512, scrypt

**description:**
- Rust-based CLI for password generation, hash creation, and dump utilities with configurable algorithms and multithreading
- Rainbow table generation and cracking workflows with deterministic file formats for hashes and tables
- TCP client-server system to upload rainbow tables and crack hash files remotely

**metrics:**
- Supports multi-threaded password generation and cracking
- Uploads and reuses rainbow tables for remote cracking sessions
- Implements structured binary formats for hash and rainbow outputs

**GROUP:** none

---

### PROJECT: Lane Detection using OpenCV
**ROLE_SIGNAL:** computer-vision, ml, python
**GitHub:** https://github.com/Karthik-MP/Lane-and-vehicle-detection-using-python/

**tech_stack:**
Python, OpenCV, Matplotlib, NumPy

**description:**
- Computer vision system for lane detection using OpenCV and image processing techniques
- Region of interest (ROI) extraction to isolate lane areas from road images
- Masking techniques to filter out irrelevant image regions for accurate lane identification
- Visualization tools using Matplotlib to display processed images and detected lanes

**metrics:**
- Successfully isolated region of interest for lane detection
- Applied binary masking for precise lane identification

**GROUP:** none

---

## PROJECT GROUPS

### GROUP: Social Media Intelligence Suite
**Members:** Social Media Analytics Platform | Reddit & 4chan Knowledge-Graph RAG Index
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
**Members:** Career Assistant — Side Panel Extension (MV3) | Resume Tailoring Agent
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
