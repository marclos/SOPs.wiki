# SOP Style Guide

This page documents the editorial conventions used across all EA Program SOPs. Following these conventions ensures that every SOP has a consistent look and feel, whether it was written in 2016 or yesterday.

## File naming

```
SOP-[F or L][number]-[short-description].qmd
```

Examples: `SOP-F05-random-sampling-design.qmd`, `SOP-L29-shimadzu-toc-l.qmd`

Field SOPs use the `F` prefix; lab SOPs use `L`. The number corresponds to the category ranges in the [SOP index](https://marclos.github.io/SOPs/).

## YAML header

Every SOP starts with a YAML block. Use the template (`lab_sops/SOP-TEMPLATE.qmd`) as your starting point. Required fields:

```yaml
title: "Human-Readable Title"
sop-number: "SOP-LXX"
author:
  - name: "First Last"
    affiliation: "EA Program, Pomona College"
date: last-modified
date-format: "YYYY-MM-DD"
revision: "1.0"

revision-history:
  - version: "1.0"
    date: "2025-01-15"
    author: "First Last"
    changes: "Initial release"
```

Optional fields: `approved-by`, additional authors.

## Section structure

Use this order. Delete sections that do not apply, but do not renumber the remaining ones.

1. Purpose
2. Scope
3. Acknowledgements (if applicable)
4. Responsibilities
5. Safety and Hazards
6. Definitions (if applicable)
7. Required Materials / Equipment
8. Reagents and Standards (if applicable)
9. Estimated Time (if applicable)
10. Procedure
11. Data Analysis and Calculations (if applicable)
12. Quality Control
13. Waste Disposal
14. Troubleshooting (if applicable)
15. References
16. Training Record
17. Appendices (if applicable)

## Writing conventions

- **Spelling:** US English (e.g., "analyze" not "analyse", "color" not "colour")
- **Punctuation:** Avoid em-dashes. Use commas, semicolons, or parentheses instead.
- **Dates:** YYYY-MM-DD everywhere (2025-05-17, not May 17, 2025)
- **Units:** Metric (SI) preferred. Spell out on first use, then abbreviate (e.g., "milliliters (mL)"). Use a space between the number and unit (10 mL, not 10mL). Temperature: write "680 C" (the degree symbol is handled by Quarto rendering).
- **Abbreviations:** Spell out on first use with the abbreviation in parentheses. Example: "non-dispersive infrared (NDIR) detector"
- **Chemical formulas:** Use Quarto subscript/superscript notation: `CO~2~`, `NO~3~^-^`, `H~2~O`
- **Numbers:** Spell out one through nine in running text; use numerals for 10 and above, and for all measurements (e.g., "3 mL", "5 samples")
- **Procedures:** Write as numbered steps. Each step should begin with an action verb. Keep one action per step where possible.
- **Cross-references:** Link to other SOPs using relative paths: `[SOP-L01](SOP-L01-laboratory-safety.qmd)`. For SOPs in a different directory, use `../field_sops/SOP-F01-field-safety.qmd`.

## Formatting

- **Tables:** Use Quarto pipe tables with left-aligned text columns and right-aligned numeric columns.
- **Callout boxes:** Use `{.callout-warning}` for hazards, `{.callout-important}` for critical steps, `{.callout-tip}` for helpful hints, and `{.callout-note}` for supplementary information.
- **PPE checklists:** Use checkbox syntax: `- [ ] Safety glasses`
- **Equations:** Use LaTeX math in `$$` blocks for display equations. Keep inline math (`$...$`) for simple expressions.
- **R code:** Use Quarto code chunks with `echo: true` for code that readers should see (e.g., calculation examples) and `echo: false` for code that generates tables or figures silently. Set chunk labels with `#| label: descriptive-name`.
- **Images:** Place in the `images/` directory. Reference with `![Alt text](../images/filename.jpg){width=70% fig-align="center"}`. Use `.jpg` or `.png`.
- **TBD items:** Mark incomplete sections with italic `*TBD*` and, where possible, wrap in a `{.callout-note}` explaining what is needed.

## Things to avoid

- Do not use bold for emphasis in running text (it clutters the PDF). Reserve bold for table headers, callout titles, and defined terms.
- Do not use bullet points for procedures; use numbered steps.
- Do not duplicate content from other SOPs. Cross-reference instead.
- Do not include passwords, personal phone numbers, or other sensitive information in SOPs. These change and create security risks.