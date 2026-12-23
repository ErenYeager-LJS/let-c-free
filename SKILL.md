---
name: let-c-free
description: "Use when a task may create temporary, rendered, extracted, compiled, cached, or intermediate files on Windows and the user wants to keep the C drive free. Route scratch work into the project/result folder's buffer directory instead of %TEMP%, and migrate or remove any accidental C: temporary files before completion."
---

# Let_c_free

## Overview

Use this skill to avoid filling the user's C drive during local document, PDF, LaTeX, image, data extraction, rendering, or compilation workflows.

## Core Rule

Prefer a project-local scratch directory:

```text
<result_or_project_dir>/buffer/
  temp/
  render_checks/
  extraction/
  compile/
```

Do not use `%TEMP%`, `C:\Users\<user>\AppData\Local\Temp`, or other C-drive scratch locations unless a tool absolutely requires it.

## Workflow

1. Identify the result folder or project folder.
2. Create a `buffer/` subdirectory if it does not already exist.
3. Put temporary files under `buffer/temp/`, rendered PDF pages under `buffer/render_checks/`, extracted text under `buffer/extraction/`, and compiler intermediates directly under `buffer/` or `buffer/compile/`.
4. If an external tool defaults to C-drive temp output, explicitly pass an output path inside `buffer/`.
5. Before finishing, scan for scratch directories or files created on C during the task.
6. Move useful diagnostics into the relevant `buffer/` folder, then delete any redundant C-drive copies.
7. Report where temporary files were stored or migrated.

## Examples

For PDF rendering:

```powershell
$renderDir = Join-Path $resultDir 'buffer\render_checks'
New-Item -ItemType Directory -Path $renderDir -Force | Out-Null
pdftoppm -png -r 120 -f 1 -l 1 $pdf (Join-Path $renderDir 'page1')
```

For PDF text extraction:

```powershell
$extractDir = Join-Path $resultDir 'buffer\extraction'
New-Item -ItemType Directory -Path $extractDir -Force | Out-Null
pdftotext -layout $sourcePdf (Join-Path $extractDir 'source_text.txt')
```

## Completion Check

Before claiming completion:
- Confirm no task-created scratch files remain under `%TEMP%` or `C:\Users\<user>\AppData\Local\Temp`.
- Keep only useful logs/check artifacts in the relevant project `buffer/`.
- Do not move unrelated user/system temp files.
