# MinerU Formula Workflow

## When To Use

Use MinerU when a manuscript has any of these conditions:

- Word equation-editor formulas are missing, blank, garbled, or stripped during conversion.
- PDF text extraction produces replacement characters or broken mathematical symbols.
- Tables contain formula parameters.
- The document is scanned, image-heavy, multi-column, or layout-sensitive.
- A paper diagnosis depends on exact equations, variables, or parameter tables.

Do not use MinerU for ordinary prose-only drafts unless the user asks. It is heavier than DOCX/Markdown extraction.

## Approval Gate

Before installing or running MinerU, tell the user it may download large packages and models and can take several minutes on CPU. Continue only after approval.

## Preferred Inputs

Use a pair of files when possible:

- DOCX or clean Markdown: prose, headings, captions, and author-editable text.
- PDF exported from the same DOCX: formula recognition, layout, images, and tables.

If only one file exists, use it and state the limitation.

## Windows Setup Notes

MinerU on Windows may try to write model/cache/config files under user-home paths. To keep the run reproducible and avoid permission failures, set local working paths before running:

```powershell
$env:MINERU_TOOLS_CONFIG_JSON = "<workdir>\\mineru.json"
$env:MINERU_MODEL_SOURCE = "modelscope"
$env:MODELSCOPE_CACHE = "<workdir>\\modelscope"
$env:MODELSCOPE_CREDENTIALS_PATH = "<workdir>\\modelscope-credentials"
$env:HF_HOME = "<workdir>\\hf"
$env:HF_HUB_CACHE = "<workdir>\\hf\\hub"
$env:TEMP = "<workdir>\\tmp"
$env:TMP = "<workdir>\\tmp"
```

If HuggingFace fails with symlink permissions on Windows, prefer `modelscope` and local model configuration.

## Installation

Use an isolated virtual environment. A lightweight route for local pipeline parsing is:

```powershell
python -m venv .venv-mineru
.\.venv-mineru\Scripts\python.exe -m pip install --no-cache-dir -U "mineru[pipeline]"
```

Pre-download pipeline models when possible:

```powershell
.\.venv-mineru\Scripts\mineru-models-download.exe -s modelscope -m pipeline
```

Then parse with local models:

```powershell
$env:MINERU_MODEL_SOURCE = "local"
.\.venv-mineru\Scripts\mineru.exe -p "<input.pdf>" -o "<output_dir>" -b pipeline -l ch -f true -t true
```

Use short ASCII paths for input/output if Windows path, permission, or Chinese-filename issues appear.

## Outputs To Inspect

Primary files:

- `<output_dir>/<name>/auto/<name>.md`
- `<output_dir>/<name>/auto/<name>_content_list.json`
- `<output_dir>/<name>/auto/<name>_content_list_v2.json`
- `<output_dir>/<name>/auto/<name>_model.json`
- `<output_dir>/<name>/auto/images/*`

Use Markdown for human review and JSON files for formula/table audits.

## Quality Expectations

MinerU can recover formulas as LaTeX-style text, but output often needs cleanup:

- `s l i p` should usually become `slip`.
- `m e a n` should usually become `mean`.
- `t o t a l` should usually become `total`.
- `3 5 ^ { \circ }` should usually become `35^\circ`.
- `o r` inside conditions may need normalization to `or` or `\lor`.
- Inline formula boundaries may be imperfect.

Do not silently normalize formulas that affect meaning. Mark them for author confirmation.

## Formula Audit

Create this table for formula-heavy manuscripts:

| Location | DOCX/Markdown Extraction | MinerU Output | Suggested Normalization | Status |
|---|---|---|---|---|
| Section/page/nearby text | Raw extracted formula or missing | LaTeX-style formula | Cleaned formula | Verified / uncertain / missing |

Use statuses:

- `Verified`: DOCX, MinerU, and context agree.
- `Uncertain`: formula exists but spacing, variable names, operators, or function names may be wrong.
- `Missing`: one extractor lost the formula.
- `Author confirm`: the formula affects technical meaning and needs author validation.

## Decision Rule

Use the best source by content type:

- Prose and headings: DOCX/Markdown usually wins.
- Display equations: MinerU usually wins when PDF is clear.
- Inline equations: compare DOCX and MinerU; either may miss short variables.
- Tables with formula parameters: MinerU HTML is useful, but verify values and symbols.
- Images: DOCX original media or MinerU images can both be useful; prefer the sharper original.

When reporting results, state the parser route and known extraction limits before making technical judgments.
