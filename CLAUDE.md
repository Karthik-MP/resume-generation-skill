# Resume Generation Skill

Claude skill that generates ATS-friendly LaTeX documents for job applications.

Skill lives at `.claude/skills/resume-generation/`. Auto-loads when cwd is this project. Entry: `SKILL.md` → delegates to `main_prompt.md`.

## Output

Exactly two files at project root, always:
- `content.tex` — resume body with `<<...>>` tokens filled; no preamble, no `\documentclass`
- `job_specific.tex` — cover letter content with `<<...>>` tokens filled; no preamble

User's `resume.tex` does `\input{content}` and `cover_letter.tex` does `\input{job_specific}` — preambles are user-owned, never generated.

## Rules

- Fill `<<...>>` placeholder tokens only — never regenerate preamble or document structure
- Read `template/content.tex` and `template/job_specific.tex` as source; output is those files with tokens replaced
- Generate `.tex` files only — never PDF
- User compiles and edits after LLM generation
- End every run with exactly those two files and nothing else
- Never modify files under `.claude/skills/resume-generation/template/` or `.claude/skills/resume-generation/user_data/`

## User Data

Source files in `.claude/skills/resume-generation/user_data/`:

| File | Content |
|------|---------|
| `about me.md` | Personal summary, background, bio |
| `profile_projects.md` | Projects with descriptions |
| `Skills.json` | Technical and soft skills |
| `Work Experience.json` | Job history, roles, responsibilities |

Always read all four files before generating output. Single source of truth for user content.

## Why

User controls final output. Compiles LaTeX themselves, edits as needed post-generation.
