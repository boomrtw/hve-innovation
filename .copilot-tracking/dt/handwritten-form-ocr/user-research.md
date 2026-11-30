<!-- markdownlint-disable-file -->
# User Research: Handwritten Form OCR

## Artifact Context

* Project: handwritten-form-ocr
* Subject: Reviewing extracted data from whole handwritten forms
* Evidence type: desk-research synthesis and user-evidence collection plan
* Date: 2026-11-30
* Status: reported for requirements recorded in the source; assumed for proposals; open question for missing information
* Source S1: [handwritten-form-ocr-research.md](../../../copilot-tracking%20/handwritten-form-ocr-research.md), dated 2026-11-30, Findings F1-F7 and Decisions D1-D6
* Source S2: User request dated 2026-11-30 to add design evidence without storing customer or regulated data in the repository
* Review status: draft; not validated by actual users or authorized decision makers

All entries below are dated 2026-11-30 unless otherwise stated. This is the synthesis date, not an interview or user-testing date.
S1 is a supplied document awaiting human review, not evidence of observed work. Provider documentation was not reverified for this task.

## Observed

The supplied source contains no evidence of user observation, interviews, task timing, or usability testing. Reading S1 does not count as observed user behavior.

## Reported

* R1: Read entire pages and margins, not only predefined field boxes (S1, D1).
* R2: Support Thai and English handwriting, including mixed text (S1, D2).
* R3: Process locally/on premises only; billing-only connectivity still requires approval (S1, D3, D6).
* R4: A person reviews every field and must also see text not yet associated with a field. No automatic acceptance is used (S1, D4).
* R5: No vendor has been selected, and accuracy on actual work has not been measured (S1, D5, F5-F7).

## Assumed

* A1: Reviewers may need a full-page image alongside extracted values and source regions to interpret arrows and corrections. Validate through authorized test tasks (inferred from S1, F1-F5).
* A2: Distinguishing unreadable, blank, and unreviewed states may prevent incorrect conclusions that data is absent. No test results support this yet (inferred from S1, F4-F5).
* A3: Holding ambiguous cases without forcing a guessed value may be appropriate. The responsible role and escalation route remain unconfirmed (S1, F4).

## Unresolved

* Q1: Who actually receives documents, reviews them, and resolves ambiguous cases? Are these separate roles (open question; process owner)?
* Q2: Which evidence is authorized for the study, and where is its approved storage location (open question; data owner)?
* Q3: What accuracy, omission, and review-workload targets are acceptable (open question; process owner, S1 D4)?
* Q4: Who approves billing-only egress, and what is its permitted scope (open question; system/network owner, S1 D6)?
* Q5: How do reviewers discover entire text regions missed by OCR, and what tools do they need (open question; reviewer role not yet confirmed)?

## Study Goals

The following are proposed study goals, not study findings (evidence type: proposed study; status: assumed; source: S1 F1-F5).

* Understand the current process from form receipt to data confirmation, including how missing pages or text are discovered.
* Study how reviewers interpret overflow text, arrows, strikeouts, and replacement values, separating transcription from field association.
* Check whether reviewers can trace extracted values back to source images and hold uncertain cases.
* Collect workload and error baselines before agreeing on evaluation criteria, without inventing numerical targets.

## Participants

S1 provides no participant list, count, consent records, or study schedule. The actual participant count evidenced by this set is unknown.
The roles below are recruitment proposals, not participants already interviewed. No personal names or contact details are recorded.

| ID | Proposed role | Learning goal | Evidence type | Status | Source |
|---|---|---|---|---|---|
| P1 | Form reviewer | Image comparison, value correction, and discovery of overflow text | recruitment proposal | assumed | S1 D4; A1 |
| P2 | Process owner | Completion criteria and authority for resolving ambiguous cases | recruitment proposal | assumed | Q1, Q3 |
| P3 | Data owner/evidence-use approver | Access scope, retention, and evidence permitted for study | recruitment proposal | assumed | S1 D3; Q2 |

## Observations To Collect

No observations have been collected. This is a collection guide for use after approval (evidence type: observation plan; status: assumed; source: S1 F1-F5).

* Ask participants to explain their actual review process without copying document content out of approved systems.
* Observe discovery of overflow text, arrows in multiple directions, strikeouts, replacements, and cross-page content.
* Include cases where OCR misses an entire text region to examine whether full-page images help reviewers discover omissions.
* Record only approved behavioral summaries and aggregates, not form values, actual screenshots, or identifiable transcripts.
* Associate each finding with a non-disclosing reference ID and study date in the authorized evidence system.

## Themes

| ID | Theme | Evidence type | Status | Source | Next validation step |
|---|---|---|---|---|---|
| T1 | Completeness must cover entire pages and margins | documented requirement | reported | R1; S1 F1 | Observe discovery of missed regions |
| T2 | Correct transcription does not establish correct field association or replacement selection | technical-research synthesis | reported | S1 F2, F4-F5 | Test ambiguous cases using approved evidence |
| T3 | A person reviews every field; speed and workload remain unknown | documented policy and gap | reported | R4; Q3 | Collect baselines with actual reviewers |
| T4 | Side-by-side images and explicit states may support review | design hypothesis | assumed | A1-A2 | Test the concept with confirmed users |

## Evidence Handling

* Data-handling requirements come from S2 (reported). Being gitignored does not authorize storage of sensitive data.
* This set contains only synthesized prose and invented placeholders, with no actual form images, customer data, or regulated data.
* Approved evidence reference: not supplied (open question; Q2). Do not invent a URL or claim approval has occurred.
* Once approved, record only reference IDs authorized for disclosure and token-free links to access-controlled systems. Keep original files and access-control records exclusively in those systems.
* This artifact creates no Figma content, uploads no documents, invokes no OCR, installs no models, and authorizes no network traffic.

## Related Artifacts

* [Journey notes](journey-notes.md): proposed future flow, pain points, and decisions awaiting testing
* [Annotated lo-fi wireframe](wireframes/review-workspace.md): text sketch for concept review, not a tested screen

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
