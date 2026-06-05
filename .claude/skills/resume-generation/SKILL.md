---
name: resume-generation
description: Generate ATS-friendly LaTeX resume and cover letter tailored to a job description. Reads user_data/ as source of truth, uses template/ LaTeX skeletons, outputs exactly content.tex + job_specific.tex. Trigger when user asks for resume, CV, cover letter, job application docs, or pastes a job description asking for tailored application materials.
---

# Resume Generation

Orchestrator skill. Fills `<<...>>` tokens in templates. Outputs only the requested file(s): `content.tex` and/or `job_specific.tex`. No PDFs, no intermediate files.

## Entry point

Read `main_prompt.md` — the full execution spec (all section rules + Steps 1–11). Follow it in order. All inputs, output contract, and hard rules live there.

Required runtime input: target role title + company + JD text. If missing, stop and ask.
