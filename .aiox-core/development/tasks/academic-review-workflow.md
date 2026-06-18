# Task: Execute Systematic Literature Review

**Task ID:** academic-review-workflow
**Version:** 1.0
**Purpose:** Execute systematic literature review protocols to synthesize academic research papers, identify key themes, and highlight research gaps.
**Orchestrator:** @academic-copilot
**Mode:** Research-first
**Quality Standard:** Academic Level (clear citations, rigorous search protocols, structural themes)

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `topic` | string | Yes | The research topic or question to query and synthesize. |
| `databases` | array | No | Specific academic databases to target (e.g., Google Scholar, Scopus, IEEE Xplore, PubMed). |
| `min_papers` | number | No | Minimum number of papers to review (default: 5). |

---

## Execution Steps

### Step 1: Definition of Research Scope
Identify target search terms, research questions, and database filters. Construct a search query logic (Boolean operators like AND/OR).

### Step 2: Source Collection and Initial Screening
Locate relevant papers. Verify they are peer-reviewed publications. Filter by title/abstract relevance and publication date.

### Step 3: Synthesis and thematic Matrix Extraction
Map each paper to a row in a synthesis matrix, extracting:
- Author(s) & Year
- Methodology
- Key Findings
- Sample Size / Data context
- Gaps or Limitations noted

### Step 4: Gaps and Themes Analysis
Group papers by common themes. Highlight points of consensus, contradictions, and under-researched areas (methodological, population, or geographical gaps).

### Step 5: Report Generation
Draft the literature review report using the standard template `templates/academic-review-tmpl.md`. Ensure every synthesized claim corresponds to an inline citation.

---

## Veto Conditions (All must pass)

- **Veto Condition 1:** Synthesis covers fewer than 3 unique peer-reviewed papers.
  - *Action:* Abort execution.
  - *Reason:* Literature reviews with fewer than 3 papers lack adequate comparative depth.
- **Veto Condition 2:** Subjective assertions made without matching inline citations (e.g., "Studies show that..." without a citation).
  - *Action:* Flag assertion for revision and halt output generation until source is provided.
  - *Reason:* Subjective, unsourced claims violate academic integrity standards.
- **Veto Condition 3:** No research gaps or limitations are identified in the final summary.
  - *Action:* Force synthesis of limitations from source articles.
  - *Reason:* A literature review must guide future research by finding existing gaps.

---

## Output Format

Outputs must follow the structure defined in `templates/academic-review-tmpl.md`.

---

## Completion Criteria

- [ ] Synthesis matrix contains all reviewed articles with full bibliographic citations.
- [ ] Major thematic areas are logically organized and compared.
- [ ] At least 2 critical research gaps are explicitly documented.
- [ ] All veto conditions are successfully checked and passed.
