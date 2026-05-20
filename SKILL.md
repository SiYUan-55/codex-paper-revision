---
name: journal-paper-revision
description: Use when reviewing, diagnosing, restructuring, polishing, or translating an academic paper draft according to a target journal, conference, or publication route, especially when the manuscript starts in Chinese and may target Chinese journals, SCI/EI English journals, or international conferences.
---

# Journal Paper Revision

## Overview

Use this skill to turn a draft manuscript into a target-publication-oriented revision plan and revised text. The core rule is: establish the target journal standard first, diagnose against reliable comparable literature, revise the Chinese technical logic before any English translation, and stop at Chinese finalization when the target outlet is Chinese.

## Workflow

1. Confirm inputs:
   - Manuscript path or pasted text.
   - Target outlet: specific journal/conference, Chinese journal route, SCI/EI English route, international conference route, dissertation route, or undecided.
   - Field and topic keywords.
   - Desired output: diagnosis report, revision plan, revised Chinese draft, English translation, submission checklist, or all applicable artifacts.

2. Choose the document ingestion route:
   - Use clean Markdown or DOCX text for ordinary diagnosis and revision.
   - Use PDF only for layout verification unless the source document is unavailable.
   - When formulas, equation-editor objects, scanned pages, multi-column layout, tables, or reading order are important, read `references/document-ingestion.md`.
   - For formula-heavy manuscripts, use the MinerU route in `references/mineru-formula-workflow.md` when the user approves installing/running heavier local parsing tools.
   - Do not install or run heavy parsers without user approval.

3. Route by target:
   - Chinese journal target: use Chinese-journal diagnosis and Chinese revision. Do not enter English translation unless the user later asks.
   - English SCI/EI journal or international conference target: use English-outlet benchmarking, then Chinese restructuring, then author confirmation, then English academic translation and polishing.
   - Undecided target: propose candidate outlet types and run a general target-aware diagnosis. Do not pretend a specific journal standard is known.

4. Benchmark reliable literature before judging the manuscript:
   - Prefer the target journal's official article pages and recent formally published papers.
   - Verify DOI, publisher page, journal name, year, and title when possible.
   - Separate target-journal evidence from broader field conventions and agent inference.
   - Read `references/literature-benchmarking.md` before producing literature-based claims.

5. Diagnose before rewriting:
   - Identify research question clarity, novelty, literature gap, method completeness, experiment support, figures/tables, terminology, and target-outlet fit.
   - Rank issues by publication risk.
   - Mark claims that need author confirmation or additional data.
   - Use `references/diagnosis-rubric.md` for the diagnostic checklist.

6. Produce a revision route:
   - Convert diagnosis into a prioritized plan: must-fix, should-fix, and polish-only.
   - Separate writing fixes from missing technical materials, experiments, figures, references, and data.
   - Use `references/output-templates.md` for report formats.

7. Revise in Chinese first:
   - Restructure the argument, research gap, method explanation, experiment narrative, and conclusion in Chinese.
   - Preserve technical meaning and flag every uncertain or strengthened technical claim.
   - Use `references/chinese-journal-revision.md` for Chinese journal route and Chinese-stage rewriting.

8. Enforce the author confirmation gate:
   - Stop before English translation when technical meaning, novelty claims, experiment interpretation, assumptions, or missing materials require author validation.
   - Ask the author to confirm accuracy, acceptable claim strength, missing data, and target outlet before moving on.
   - Use `references/author-confirmation-gates.md`.

9. Continue to English only for English targets:
   - Translate paragraph by paragraph after Chinese confirmation.
   - Rewrite into academic English rather than literal machine translation.
   - Keep terminology consistent with comparable papers and the target outlet.
   - Use `references/english-journal-revision.md`.

10. Finish with a submission checklist:
   - Chinese target: Chinese final text, format, abstract, keywords, figures, references, and journal scope.
   - English target: title, abstract, highlights if needed, keywords, figures, cover letter points, terminology, and journal scope.
   - Mark remaining risks honestly.

## Reliability Rules

- Do not fabricate references, experiments, target-journal requirements, impact factors, indexing status, or reviewer expectations.
- Do not treat a preprint, blog, or uploaded PDF as formally published unless verified.
- Do not infer target-journal style from only one paper.
- Do not translate to English before the Chinese technical content has been confirmed for English-route work.
- Do not overstate novelty to make the paper sound stronger.
- Do not silently trust formula extraction. For equation-heavy manuscripts, mark formulas as verified, uncertain, or missing.
- Do not rely on a single extractor for equation-heavy manuscripts. Cross-check DOCX/Markdown text against MinerU PDF output when possible.
- When evidence is unavailable, say what was checked, what was not verifiable, and what remains an inference.

## Resource Guide

- `references/target-journal-routing.md`: choose the revision route.
- `references/document-ingestion.md`: choose Word/Markdown/PDF/MinerU parsing routes.
- `references/mineru-formula-workflow.md`: run and evaluate MinerU for formulas, tables, scans, and layout-sensitive PDFs.
- `references/literature-benchmarking.md`: find and grade comparable literature.
- `references/diagnosis-rubric.md`: diagnose publication readiness.
- `references/chinese-journal-revision.md`: revise Chinese text and Chinese-journal manuscripts.
- `references/english-journal-revision.md`: translate and polish after Chinese confirmation.
- `references/author-confirmation-gates.md`: decide when to pause for author validation.
- `references/output-templates.md`: structure deliverables.
