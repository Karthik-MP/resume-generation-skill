---
name: resume-generation
description: Generate ATS-friendly LaTeX resume and cover letter tailored to a job description. Reads user_data/ as source of truth, uses template/ LaTeX skeletons, outputs exactly resume.tex + cover_letter.tex. Trigger when user asks for resume, CV, cover letter, job application docs, or pastes a job description asking for tailored application materials.
---

# Resume Generation

Orchestrator skill. Produces exactly two files per run: `resume.tex` + `cover_letter.tex`. No PDFs. No intermediate files.

## Entry point

Read `main_prompt.md` at project root. It is the full execution spec — load all sub-prompts and user data files it lists, then follow Steps 1–10 in order.

## Required inputs from user

- Target role title + company name
- Job description (JD) text

If either missing, stop and ask. Do not guess.

## Source files (read every run, do not modify)

- `user_data/about me.md`
- `user_data/Work Experience.json`
- `user_data/profile_projects.md`
- `user_data/Skills.json`
- `template/resume.tex`
- `template/cover_letter.tex`

## Sub-prompts (read and apply, do not inline)

- `prompt_for_professional_summary.md`
- `prompt_for_technical_skills.md`
- `resume_project_prompt.md`

## Output contract

End every run with exactly `resume.tex` + `cover_letter.tex` at project root. Nothing else. Never run `pdflatex`. Never modify `template/` or `user_data/`.

## Hard rules

See `main_prompt.md` § HARD RULES. Never invent metrics, skills, tech, or projects.
