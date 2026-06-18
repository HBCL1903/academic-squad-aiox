# Task: Draft Structured Academic Text

**Task ID:** academic-draft-workflow
**Version:** 1.0
**Purpose:** Draft structured academic text sections conforming to strict styling standards (APA, IEEE, etc.) with proper formatting, terminology, and logical transitions.
**Orchestrator:** @academic-copilot
**Mode:** Structured-drafting
**Quality Standard:** High Scholarly Standard (APA/IEEE conforming, active/formal vocabulary, clear headers)

---

## Inputs

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `outline` | string | Yes | The outline structure or themes of the sections to draft. |
| `style` | string | No | The formatting/citation style to use (APA, IEEE, Vancouver) (default: APA). |
| `sources` | array | No | List of bibliographic sources to reference and cite within the draft text. |
| `section_type` | string | No | The type of section to focus on (Abstract, Intro, Method, Discussion) (default: Intro). |

---

## Execution Steps

### Step 1: Outline and Source Alignment
Review the target outline and map the available sources to their respective sections. Confirm that the required facts have supporting citations in the source list.

### Step 2: Vocabulary and Tone Selection
Set the tone parameters. Academic writing requires formal, objective voice. Use scholarly vocabulary (e.g., *sintetizar*, *corroborar*, *evidenciar*). Avoid contractions, informal idioms, or overly emotional words.

### Step 3: Section Drafting
Draft the requested sections:
- **Abstract/Introduction:** State the problem, context, thesis, and structure.
- **Methodology:** Describe steps transparently, using passive/active voice balance correctly.
- **Results/Discussion:** Present findings logically, comparing them to findings of cited literature.

### Step 4: Inline Citation Formatting
Format all inline citations strictly according to the specified style:
- APA: (Author, Year) or Author (Year)
- IEEE: [Number]
- Vancouver: (Number) or superscript

### Step 5: Draft Validation Check
Verify text against veto conditions before exporting. Prepare output conforming to `templates/academic-draft-tmpl.md`.

---

## Veto Conditions (All must pass)

- **Veto Condition 1:** Presence of colloquialisms or contractions (e.g., "don't", "isn't", "super interesting", "a lot of").
  - *Action:* Revise text to formal equivalents ("do not", "is not", "highly relevant", "numerous").
  - *Reason:* Scholarly prose demands a formal, objective, and professional tone.
- **Veto Condition 2:** Plagiarism risk or verbatim copy-paste of source text without blockquote/quotation markers and page numbers.
  - *Action:* Rephrase/paraphrase the concept or wrap in quote blocks with a page number citation.
  - *Reason:* Academic integrity requires proper attribution and prevents plagiarism.
- **Veto Condition 3:** Text lacks logical transitions between paragraphs or presents disjointed arguments.
  - *Action:* Add transition sentences linking paragraph concepts.
  - *Reason:* Structural flow is essential for peer-reviewed readability.

---

## Output Format

Outputs must follow the structure defined in `templates/academic-draft-tmpl.md`.

---

## Completion Criteria

- [ ] All drafted sections contain appropriate sub-headers.
- [ ] Every citation matches a source entry in the bibliography.
- [ ] Language style passes the formal validation check (no contractions, objective tone).
- [ ] Veto conditions are successfully evaluated and resolved.
