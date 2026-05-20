# Codex Paper Revision Skill

`journal-paper-revision` is a Codex skill for target-journal-oriented academic paper diagnosis, restructuring, polishing, and translation workflows.

It is designed for drafts that may start in Chinese and later target:

- Chinese academic journals
- SCI/EI English journals
- International conferences
- Dissertation-to-paper revision
- Undecided publication routes

## What It Does

The skill guides Codex to:

1. Identify the author's target publication route.
2. Choose an appropriate document-ingestion route.
3. Use the MinerU formula workflow when formulas, tables, scans, or complex layouts matter.
4. Benchmark reliable comparable literature and target-journal papers.
5. Diagnose the manuscript before rewriting.
6. Revise the Chinese technical logic first.
7. Stop after Chinese finalization for Chinese-journal targets.
8. Require author confirmation before English translation.
9. Translate and polish paragraph by paragraph only for English targets.
10. Produce submission-readiness checklists.

## Safety Principles

The skill explicitly instructs Codex not to:

- fabricate references, experiments, or journal requirements
- overstate novelty
- treat preprints as formally published papers without verification
- translate to English before the Chinese technical content is confirmed
- claim that a paper is guaranteed to be accepted

## Formula-Heavy Manuscripts

For manuscripts with Word equation-editor content, the skill recommends a hybrid route:

1. Use DOCX or Markdown for prose, headings, and author-editable text.
2. Use MinerU on a PDF export for LaTeX-style formula recognition and table HTML.
3. Create a formula audit table before making technical judgments.
4. Ask the author to confirm formulas that affect derivations, claims, metrics, or conclusions.

## Installation

Copy this repository folder into your Codex skills directory, for example:

```text
~/.codex/skills/journal-paper-revision
```

Then ask Codex to use `journal-paper-revision` when reviewing or revising an academic manuscript.

## Example Prompts

```text
Use journal-paper-revision to diagnose this Chinese paper draft for a target SCI journal.
```

```text
Use journal-paper-revision to revise my manuscript for a Chinese core journal. Stop after the Chinese version is finalized.
```

```text
Use journal-paper-revision to compare my draft against similar papers in the target journal and produce a revision plan.
```

## License

MIT License.
