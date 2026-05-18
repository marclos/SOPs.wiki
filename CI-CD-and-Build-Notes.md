# CI/CD and Build Notes

## Overview

The GitHub Actions workflow (`.github/workflows/build-deploy-sops.yml`, currently v0.03) runs on every push to `master` that touches SOP files, `_quarto.yml`, templates, or the merge script. It can also be triggered manually via `workflow_dispatch`.

## What the workflow does

1. Checks out the repository
2. Installs and caches TinyTeX with the required LaTeX packages
3. Installs and caches R 4.4.1 with `knitr`, `rmarkdown`, and `qpdf`
4. Installs Quarto
5. Runs `quarto render` to build the full HTML site and individual PDFs
6. Collects all PDFs into `docs/pdfs/`
7. Runs `merge_sop_pdfs.R` to produce `docs/EA-Program-SOPs-Complete.pdf` with a TOC cover page
8. Uploads the `docs/` directory as a GitHub Pages artifact
9. Deploys to GitHub Pages

## Caching

Three things are cached to speed up builds:

| Cache | Key includes | Invalidated by |
|:------|:-------------|:---------------|
| TinyTeX + LaTeX packages | OS, workflow file hash | Editing the workflow file |
| R packages | OS, R version, workflow file hash | Editing the workflow file or changing R version |
| Quarto | Handled by `quarto-dev/quarto-actions/setup@v2` | Quarto version updates |

If a build fails due to a missing LaTeX package, add it to the `tlmgr install` list in the workflow and push. The TinyTeX cache will be rebuilt.

## Forcing a rebuild

Go to **Actions > Build and Deploy SOPs > Run workflow** and click the green button. This triggers a full rebuild regardless of whether any files changed.

## Node.js 24 deprecation warning

If you see a warning about Node.js 20 actions being deprecated, add this to the `build` job's `env` block:

```yaml
env:
  FORCE_JAVASCRIPT_ACTIONS_TO_NODE24: true
```

This is already included in v0.03 of the workflow. The warning comes from a transitive dependency inside `actions/upload-pages-artifact`, not from our direct action pins.

## Common build failures

| Symptom | Cause | Fix |
|:--------|:------|:----|
| "LaTeX Error: File `xxx.sty' not found" | Missing LaTeX package | Add the package to the `tlmgr install` list |
| PDF renders but HTML fails (or vice versa) | Format-specific Quarto syntax | Check for raw LaTeX that does not translate to HTML |
| R chunk error | Missing R package or data file | Add the package to the `pak::pkg_install()` call; check file paths |
| "qpdf: command not found" during merge | `qpdf` R package not installed | Should not happen with v0.03; verify the install step |
| Deploy fails with 404 | GitHub Pages not configured | Settings > Pages > Source > GitHub Actions |

## The merge script (`merge_sop_pdfs.R`)

This script lives in the repository root. It reads every PDF from `docs/pdfs/`, counts pages, generates a TOC cover page via a temporary `.Rmd`, and concatenates everything into `docs/EA-Program-SOPs-Complete.pdf` using the `qpdf` R package. SOPs appear in alphabetical filename order (which matches the numbering scheme).

To run locally after `quarto render`:

```bash
Rscript merge_sop_pdfs.R
# or specify a custom PDF directory:
Rscript merge_sop_pdfs.R docs/pdfs
```
