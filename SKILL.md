---
name: build-resume
description: Create, rewrite, tailor, translate, review, and format professional resumes or CVs from raw experience notes, an existing resume, or a job description. Use when the user asks for a 简历、履历、CV、resume, ATS optimization, job-specific resume, experience bullet rewriting, resume diagnosis, bilingual resume, or a polished DOCX/PDF resume.
---

# Build Resume

Produce credible, targeted resumes that are easy for recruiters and applicant tracking systems to scan. Treat the candidate's supplied facts as the only source of truth.

## Choose the mode

- **Create**: Turn notes, work history, or a profile into a resume.
- **Tailor**: Adapt an existing resume to a specific job description.
- **Review**: Diagnose weaknesses, then provide concrete rewrites.
- **Translate**: Localize a resume across Chinese and English; preserve facts and professional meaning instead of translating literally.
- **Format**: Deliver a polished Markdown, DOCX, or PDF version.

Combine modes when the request requires it.

## Gather the minimum context

Extract what is already available before asking questions. Prioritize:

1. Target role, industry, seniority, market, and language
2. Job description or representative requirements
3. Employment, project, education, and skills history with dates
4. Outcomes, scale, ownership, tools, collaborators, and constraints
5. Page limit, file format, and style preference

Ask only high-impact questions, preferably in one compact batch. If the user wants an immediate draft, continue with explicit placeholders such as `[待补充：影响指标]`; do not block on complete information.

## Build a fact bank

Before drafting, privately normalize the user's facts into roles, dates, responsibilities, actions, methods, results, skills, and evidence. Resolve conflicting dates or titles with the user when they materially affect credibility.

Never invent employers, titles, dates, degrees, certifications, technologies, responsibilities, metrics, team sizes, or outcomes. Do not turn an ordinary duty into an achievement unless evidence supports it. Keep uncertain claims marked as questions or placeholders outside the final resume.

Protect privacy. Do not add age, marital status, government identifiers, full street address, photos, salary history, or other sensitive details unless the user explicitly requests them and they are appropriate for the target market.

## Tailor to the role

When a job description is present:

1. Extract the role's core outcomes, must-have capabilities, tools, domain knowledge, and seniority signals.
2. Rank those requirements by importance and repetition.
3. Map each requirement to verified candidate evidence.
4. Move the strongest relevant evidence earlier and reuse the employer's natural terminology where accurate.
5. Leave unsupported requirements out; never keyword-stuff or imply experience the candidate lacks.

If useful, provide a short coverage table after the resume with `requirement`, `evidence used`, and `gap/question`. Keep this analysis outside the resume itself.

## Select the structure

- Default to reverse chronological order for most professionals.
- Use a project-led structure for students, early-career candidates, freelancers, or career changers when projects provide stronger evidence.
- Use an academic CV only for academic, research, medical, or grant contexts; preserve publications, teaching, research, awards, and service as appropriate.
- Keep the document to one page for most early-career candidates and one to two pages for experienced candidates unless the target convention requires more.

Use conventional headings that fit the requested language. Prefer a single-column layout for ATS-focused applications. Avoid tables, text boxes, icons, skill bars, headers/footers containing essential information, and decorative graphics unless the user explicitly prioritizes a design-forward human-readable version.

## Draft the content

Use this default order, omitting weak or irrelevant sections:

1. Name and contact details
2. Targeted professional summary
3. Experience
4. Selected projects
5. Education
6. Skills, certifications, publications, or awards

Write a summary only when it adds positioning value. Keep it to two to four lines and anchor it in role, domain, scope, strengths, and verified outcomes. Avoid generic objectives and personality adjectives.

For experience and project bullets:

- Lead with a specific action or outcome.
- Show scope, method, decision, or constraint.
- End with a verified result or significance when available.
- Prefer concrete nouns and verbs over self-evaluative language.
- Combine overlapping duties and delete low-value repetition.
- Use present tense for ongoing work and past tense for completed work in English.
- Preserve keywords only when the underlying experience supports them.

Read [references/writing-patterns.md](references/writing-patterns.md) when drafting bullets, summaries, bilingual versions, or a job-match analysis.

## Review an existing resume

Evaluate in this order:

1. Factual clarity and chronology
2. Relevance to the target role
3. Strength and specificity of evidence
4. Section hierarchy and scanability
5. ATS compatibility
6. Language, consistency, and mechanics

Lead with the few issues that most affect interview likelihood. Then provide exact rewrites, not only advice. Preserve the user's voice and facts. When the user requests a full revision, return the complete revised resume rather than a fragmentary list of suggestions.

## Create the deliverable

- If no file type is requested, provide a clean Markdown resume followed by a brief list of unresolved facts or optional improvements.
- For DOCX output, use the `documents` skill and follow its render-and-verify workflow.
- For PDF output, create a source document first, then use the `pdf` skill to render and inspect every page.
- For both ATS and designed versions, label them clearly and keep their content factually identical.
- Do not place commentary, keyword analysis, citations, or placeholders inside a supposedly final resume unless the user asks for them.

## Quality gate

Before delivery, verify:

- Every claim is supported by user-provided material.
- Dates, titles, capitalization, punctuation, and verb tense are consistent.
- The strongest role-relevant evidence appears in the top half.
- Bullets describe distinct contributions and fit on concise lines where possible.
- Important job-description terms appear naturally and truthfully.
- Contact details and links are complete if supplied.
- No placeholder remains in a final version without a clear warning.
- File output renders without clipping, overflow, blank pages, or broken characters.

End with at most three high-value questions when missing facts could materially improve the next version.
