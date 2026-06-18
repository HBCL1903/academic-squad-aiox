# Task: Audit Citations and References

**Task ID:** citation-audit-workflow
**Version:** 1.0
**Purpose:** Audit draft papers to ensure 100% consistency between inline citations and the bibliography, verifying styling standards and logical integrity of assertions.
**Orchestrator:** @academic-copilot
**Mode:** Verification-and-audit
**Quality Standard:** High Rigor (zero mismatched citations, correct style templates, claim validation)

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `draft_path` | string | Yes | The file path containing the academic draft to audit. |
| `style` | string | No | The formatting/citation style standard (APA, IEEE, Vancouver) (default: APA). |

---

## Execution Steps

### Step 1: Document Parsing and Extraction
Read the draft file contents. Scan the text to extract:
- All inline citations (e.g. "(Smith, 2020)" or "[1]").
- All references in the bibliography list at the end of the document.

### Step 2: Cross-Reference Mapping
Construct a map linking every inline citation to its corresponding reference entry. Identify:
- Inline citations that have no reference in the bibliography (orphan citations).
- References in the bibliography that are never cited in the text (unused references).

### Step 3: Formatting & Style Verification
Validate each citation and reference against the target style rules:
- **APA:** Check alphabetical ordering of bibliography, author initials, italics for journal/book titles, and DOI inclusion.
- **IEEE:** Check numeric sequence of citations and bibliography matching sequence of appearance, bracket format, and publication formatting.

### Step 4: Claim Integrity Assessment
Verify that quotes and direct claims match the sources. Check for vague attributions (e.g., "many authors agree" without specific references).

### Step 5: Report Generation
Generate a detailed Citation Audit Report listing orphans, unused references, style violations, and general recommendations.

---

## Veto Conditions (All must pass)

- **Veto Condition 1:** Any inline citation lacks a corresponding entry in the bibliography (orphan citation).
  - *Action:* Flag the citation, list as a critical error, and veto draft approval.
  - *Reason:* Missing references violate basic academic publication requirements.
- **Veto Condition 2:** Bibliography references are out of order (e.g., APA not alphabetical, or IEEE not sequential).
  - *Action:* Mark as a formatting issue, generate correct ordered list.
  - *Reason:* Strict compliance with structural styles is required for submission gates.

---

## Output Format

The output is a Markdown report structured as follows:
- **Executive Summary:** Pass/Fail status and counts of issues.
- **Discrepancy Details:** Tables for orphan citations and unused references.
- **Style Deviations:** Detailed list of formatting errors with correction recommendations.

---

## Completion Criteria

- [ ] Every inline citation is mapped to the bibliography.
- [ ] Orphan citations are flagged with locations.
- [ ] Unused references are listed.
- [ ] Format deviations are clearly identified.
- [ ] Audit report is generated and saved.
