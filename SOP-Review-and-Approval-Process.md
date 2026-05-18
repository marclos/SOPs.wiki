# SOP Review and Approval Process

## Who can write an SOP?

Anyone in the EA Program (students, staff, faculty) can draft or revise an SOP. Contributions from students working on research projects are especially encouraged.

## Review workflow

1. **Draft.** The author creates or edits a `.qmd` file and previews it locally.
2. **Self-check.** The author reviews against the [[SOP Style Guide]] and confirms the document renders to both HTML and PDF without errors.
3. **Peer review.** For new SOPs or major revisions, the author opens a Pull Request on GitHub. At least one other trained person (the lab manager, a senior student, or the PI) reviews the content for technical accuracy, completeness, and style.
4. **PI approval.** The PI (Marc Los Huertos) reviews the final version. Once approved, the `approved-by` field in the YAML header is updated.
5. **Merge.** The Pull Request is merged to `master`. The CI/CD pipeline rebuilds and deploys the site automatically.

For minor corrections (typos, updated catalog numbers, small clarifications), a direct push to `master` is acceptable without a full Pull Request, but the author should still preview locally first.

## Version numbering

| Change type | Version bump | Examples |
|:------------|:-------------|:---------|
| Initial draft (incomplete, placeholders remain) | 0.1, 0.2, ... | "Initial release (LaTeX)" |
| First complete, reviewed version | 1.0 | "Converted to Quarto; all sections complete" |
| Minor correction or clarification | x.y + 0.01 | "Fixed typo in step 5"; "Updated reagent catalog number" |
| Substantive revision (new steps, changed methods) | x.y + 0.1 | "Added TNM-L nitrogen module procedures" |
| Major rewrite or structural change | x+1.0 | "Restructured as broad instrument SOP" |

Always add an entry to the `revision-history` in the YAML header when incrementing the version.

## The `approved-by` field

- Leave blank or set to "TBD" during drafting
- Set to the PI's name once the PI has reviewed and approved the content
- A previously approved SOP does not need re-approval for minor corrections, but does need re-approval for substantive revisions

## Retiring an SOP

If a procedure is no longer used:

1. Add a callout at the top of the SOP: `{.callout-important} This SOP has been retired as of [date]. See [replacement SOP] for the current procedure.`
2. Update `index.qmd` to mark it as retired
3. Do not delete the file; it may be needed for historical reference
