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
2. Benchmark reliable comparable literature and target-journal papers.
3. Diagnose the manuscript before rewriting.
4. Revise the Chinese technical logic first.
5. Stop after Chinese finalization for Chinese-journal targets.
6. Require author confirmation before English translation.
7. Translate and polish paragraph by paragraph only for English targets.
8. Produce submission-readiness checklists.

## Safety Principles

The skill explicitly instructs Codex not to:

- fabricate references, experiments, or journal requirements
- overstate novelty
- treat preprints as formally published papers without verification
- translate to English before the Chinese technical content is confirmed
- claim that a paper is guaranteed to be accepted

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
