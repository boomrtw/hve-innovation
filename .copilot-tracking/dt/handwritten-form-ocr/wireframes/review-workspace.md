<!-- markdownlint-disable-file -->
# Annotated Lo-fi Wireframe: Review Workspace

## Artifact Context

* Project: handwritten-form-ocr
* Subject: Reviewing full-page images and extracted values
* Evidence type: original text-only lo-fi sketch and interaction annotations
* Date: 2026-11-30
* Status: assumed; not an actual system screen or usability-test result
* Source S1: [handwritten-form-ocr-research.md](../../../../copilot-tracking%20/handwritten-form-ocr-research.md), dated 2026-11-30, F1-F5 and D1-D6
* Source S2: [User research](../user-research.md), dated 2026-11-30, A1-A3 and Q1-Q5
* Source S3: [Journey notes](../journey-notes.md), dated 2026-11-30, J2-J6 and UX1-UX7
* Review status: draft; every placeholder was invented to illustrate placement, not taken from customer forms

All sketches, annotations, and states below are dated 2026-11-30. Their status is assumed unless marked reported or open question.
No Figma URL is included because no approved source is available. No content was created or published to an external service.

## Observed

There are no observations of screen use, product screenshots, or user-test results.

## Reported

Reviewers must see entire pages, margins, and text not associated with a field. A person reviews every field. Processing is local/on premises only (S1 D1, D3-D4).

## Assumed

Side-by-side images, per-field states, and holding ambiguous cases are proposals that require testing (S2 A1-A3; S3 UX4-UX6).

## Unresolved

Target screen size, focus order, adding regions missed by OCR, escalation routes, and final approval criteria remain unconfirmed (S2 Q1, Q3, Q5).

## Sketch W1

Evidence type: synthetic layout concept; status: assumed; source: S3 J2-J6
English text in the sketch serves only as ASCII placement labels, not a decision about the interface language.

```text
+--------------------------------------------------------------------------+
| [A] LOCAL REVIEW | <document reference> | INCOMPLETE | Pages <n>/<total>    |
+-------------------+------------------------------+-----------------------+
| [B] PAGE LIST     | [C] FULL PAGE + MARGINS       | [D] FIELD REVIEW      |
| <page> <state>    |                              | <field label>         |
| <page> <state>    |   <synthetic page outline>   | Extracted: <value>    |
| <missing/error>  |   <region> --> <field area>  | Source: <page/region> |
|                   |   <strikeout/replacement>    | Reviewed: <edit>      |
|                   |                              | <status>              |
|                   | [Zoom] [Full page]           | [Confirm] [Correct]   |
|                   |                              | [Blank] [Unresolved]  |
+-------------------+------------------------------+-----------------------+
| [E] UNMATCHED: <region list> | [Add missed region] | [Page check pending]  |
+--------------------------------------------------------------------------+
| [F] <reviewed>/<required> | <open items> | [Save draft] [Review summary]   |
+--------------------------------------------------------------------------+
```

## Annotations

| Marker | Proposed meaning and behavior | Evidence type | Status | Source |
|---|---|---|---|---|
| A | Show local-work context without claiming the label proves network isolation or authorization to use documents | context proposal | assumed | S1 D3, D6; S3 J1 |
| B | List every page, distinguishing missing, processing failed, and unreviewed states; do not hide problematic pages | coverage proposal | assumed | S1 F1; S3 J2 |
| C | Preserve the full-page view including margins and allow zoom; arrows/strikeouts in the sketch are placeholders only | layout proposal | assumed | S2 A1; S3 UX1, UX4 |
| D | Separate OCR-proposed values from human-confirmed values; selecting a field highlights its source when actual coordinates exist | review proposal | assumed | S1 F2-F5; S3 J3-J4 |
| E | Show unmatched text and a way to add content missed by OCR; an empty list still requires full-page inspection | omission-recovery proposal | assumed | S1 F1, D4; S3 J5 |
| F | Show pending items; do not declare completion because OCR succeeded; closure criteria still require confirmation | completion proposal | assumed | S3 J6, UX7 |

## Interaction States

Evidence type: proposed state behavior; status: assumed; source: S3 J2-J6, UX5
The following names describe UI work states, not artifact evidence statuses.

| State | Visible information | Proposed action/exit |
|---|---|---|
| unreviewed | A value or field not yet reviewed; confidence does not replace confirmation | Open the source and select a review outcome |
| confirmed | A value a person has checked against its source | Allow editing by returning it to a state requiring review |
| corrected | A human-corrected value and the region supporting the decision | Recheck consistency with the field |
| blank | A person has checked that the field contains no data | Distinguish from unreadable content or missing OCR results |
| unresolved | Unreadable content, uncertain field association, or unclear intended replacement | Hold the work; do not force entry or close as successful |
| source unavailable | No source image or coordinates available for review | Show an explicit error; open the full page if the image exists, otherwise hold the work |
| page failed/missing | An unprocessed or missing page | Request an approved document source; do not report partial results as complete |

## Concept Review Tasks

Evidence type: proposed usability tasks; status: assumed; source: S2 Study Goals; S3 PP1-PP4
These tasks have not been conducted and require approved participants and test documents first.

* Find overflow text missed by OCR without relying solely on the unmatched list.
* Select a field containing mixed Thai-English text and trace it back to its source.
* Encounter an arrow that could point to either of two fields and hold the work without guessing a value.
* Distinguish genuinely blank fields from unreadable text and find pages with incomplete review.
* Revisit all states before completing work. Record only approved aggregates and findings, not actual values or images in the repository.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
