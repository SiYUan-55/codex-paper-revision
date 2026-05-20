# Document Ingestion

## Purpose

Choose a parsing route that preserves the manuscript content needed for diagnosis and revision. For equation-heavy manuscripts, text-only conversion is not enough: formulas must be preserved, verified, or explicitly marked as uncertain.

## Route Selection

| Source Condition | Preferred Route | Why |
|---|---|---|
| Clean DOCX, few formulas | DOCX or Markdown extraction | Fast and adequate for prose diagnosis |
| DOCX with many equation-editor formulas | Extract DOCX text/formula objects first, then cross-check with MinerU PDF output | Equation objects often fail in generic converters |
| PDF generated from Word with formulas | Use MinerU formula-aware parsing when approved | Layout-based parsing can recover equations as LaTeX |
| Scanned PDF or image pages | Use MinerU OCR/formula-aware parsing when approved | Plain text extraction is unreliable |
| Multi-column or complex table layout | Use MinerU or another layout-aware parser | Reading order and table structure matter |
| Final submission layout check | PDF visual inspection | Layout, figure placement, and captions matter |

## MinerU Use

MinerU is the preferred optional parser when formula/table/layout quality affects the review. It is especially useful when ordinary DOCX/PDF extraction loses Word equation-editor content. Its documented capabilities include:

- PDF, image, DOCX, PPTX, and XLSX input.
- Formula recognition and conversion to LaTeX.
- Table conversion to HTML.
- OCR for scanned documents and many languages.
- Reading-order reconstruction and header/footer removal.
- CLI, API, WebUI, and local deployment options.

Use MinerU as an optional route, not a mandatory dependency. It has heavier installation and hardware requirements than simple DOCX/Markdown extraction. For exact procedure and quality checks, read `mineru-formula-workflow.md`.

## Recommended Hybrid Strategy

For formula-heavy drafts, prefer:

1. DOCX or Markdown for prose and section structure.
2. MinerU over the PDF export for LaTeX-style formula recognition and table HTML.
3. A formula audit table comparing DOCX extraction, MinerU output, and the author's intended formula.
4. Manual author confirmation for formulas that affect derivations, claims, or experimental metrics.

## Approval Rule

Before installing or running MinerU locally, ask the user for approval because it may:

- Download large packages or models.
- Require Python environment changes.
- Use significant disk space, memory, CPU, or GPU.
- Require WSL2/Docker or compatible local hardware for some deployment modes.

## Formula Verification

For equation-heavy manuscripts, create a formula audit table:

| Formula Location | Extracted Form | Status | Action |
|---|---|---|---|
| Section/page/nearby text | LaTeX/text/image placeholder | Verified / Uncertain / Missing | Keep / ask author / reparse |

Do not rewrite technical derivations based on uncertain formulas. If a formula is missing or garbled, ask the author to confirm or provide a clearer source.

## Output Rule

When parsing quality affects review quality, report the ingestion route in the diagnosis:

- Source file used.
- Parser/converter used.
- Known limitations.
- Formula/table items needing verification.
