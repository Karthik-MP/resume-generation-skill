# PROJECTS — AI / AGENT / RAG / LLM
# LLM INPUT FILE — DO NOT SUMMARIZE OR PARAPHRASE THIS FILE
# Read `_index.md` for HOW TO READ, PROJECT GROUPS, and role slices.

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

**GROUP:** Career Automation Suite (see _index.md)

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

**GROUP:** Social Media Intelligence Suite (see _index.md)
