<!-- markdownlint-disable-file -->
# RPI Plan: Whole-Form Handwritten Application Extraction

## Task Metadata

* Task ID: P01
* Task slug: whole-form-handwritten-application-extraction
* Plan date: 2026-11-30

## Executive Summary

* Bottom line: Create a readiness-gated implementation plan for a hybrid extraction pipeline that uses Azure Document Intelligence for grounded OCR and stable form-field extraction, with Azure Content Understanding reserved for variable layouts and semantic annotation cases.
* Why this matters: Handwriting recognition is not enough. The implementation must preserve text spans and coordinates, associate overflow text with the correct field, distinguish intended text from crossed-out text, and route ambiguous cases to human review.
* Planning result: Partial. The architecture is sufficiently established for planning, but representative samples, field contracts, production data controls, and measurable review thresholds remain decision-critical evidence gaps.
* Confidence and uncertainty: High confidence in the proposed service roles and pipeline boundaries. Medium confidence in accuracy, training size, and automation thresholds until approved samples are evaluated.

### What You May Not Know

* OCR confidence does not establish that text belongs to the correct field. Field association, reading order, crossed-out text, and corrections require separate layout and interpretation evidence.
* No applicant form, image, extracted customer text, production region, field catalog, or retention policy is available in the repository.

## Phase Checklist

The plan adds a validation-and-contract phase before extraction implementation, changes the pipeline from an OCR-only assumption to staged OCR, field extraction, interpretation, and review, and removes uncontrolled direct-to-database behavior.

<!-- rpi:phase id=P01 -->
### [ ] P01: Establish the evidence and field contract

Goals:
* Establish approved synthetic or controlled test evidence and a field contract that can be used to test extraction without exposing applicant data.

Dependencies:
* Approved human-owned evidence source and a production data boundary.

Changes in the map: Adds the test corpus and field contract that gate all implementation.

<!-- rpi:task id=P01-T01 -->
#### [ ] P01-T01: Define the approved evidence corpus

Goals:
* Create a controlled test set that covers stable fields, overflow, arrows, crossed-out text, corrections, poor scans, and ambiguous associations.

Requirements:
* FR-001
* NFR-001
* NFR-003

Details:
* Use synthetic or approved controlled forms only. Do not copy applicant data or real personal information into repository files.
* The corpus should include page images or references to the approved evidence location, field-level expected values, text spans, bounding regions, intended/crossed-out status, reading order, and ambiguity labels.
* Preserve an evidence index that distinguishes synthetic fixtures, approved public fixtures, and controlled production-derived fixtures.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): The evidence boundary and recommended architecture.
* [docs/getting-started/partner-workshop-setup.md](../../../docs/getting-started/partner-workshop-setup.md): Workshop data boundary and handwritten-form scenario.

Dependencies:
* Requires human approval of the evidence location and corpus.

<!-- rpi:task id=P01-T02 -->
#### [ ] P01-T02: Define the normalized extraction contract

Goals:
* Define a versioned output contract that retains original text, coordinates, confidence, reading order, field association, correction status, and review disposition.

Requirements:
* FR-002
* FR-003
* NFR-002

Details:
* Every text span should retain the transcription, page, polygon or bounding region, OCR confidence, and source method.
* Every field candidate should include its field identifier, candidate value, field confidence, source span identifiers, candidate-assignment reason, and competing-candidate evidence.
* Add explicit span statuses for intended, crossed-out, continuation, ambiguous, and rejected text.
* Mark no field value as final until the interpretation and review stages accept it.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Finding that field association is separate from OCR.

Dependencies:
* P01-T01

<!-- rpi:phase id=P02 -->
### [ ] P02: Implement grounded OCR and stable field extraction

Goals:
* Produce grounded layout evidence and stable field candidates for repeatable application forms.

Dependencies:
* P01 and approved Azure region and service credentials.

Changes in the map: Adds OCR and layout extraction plus custom field-model inference before interpretation.

<!-- rpi:task id=P02-T01 -->
#### [ ] P02-T01: Implement document intake and layout extraction

Goals:
* Convert supported uploads into normalized images or PDFs and extract words, lines, paragraphs, tables, page geometry, and layout regions.

Requirements:
* FR-004
* NFR-001
* NFR-002

Details:
* Use Azure Document Intelligence Layout or Read through a pinned API version approved for the target region.
* Preserve page sequence and original text spans so downstream interpretation never has to reconstruct coordinates from flattened text.
* Reject unsupported formats and inputs outside image, page, and size limits without silently lowering document fidelity.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Azure Read and Layout findings.

Dependencies:
* P01-T01
* P01-T02

<!-- rpi:task id=P02-T02 -->
#### [ ] P02-T02: Train or configure stable custom field extraction

Goals:
* Extract common fields from a repeatable application template while preserving field-level confidence and source spans.

Requirements:
* FR-003
* FR-005
* NFR-002

Details:
* Start with Azure Document Intelligence custom neural fields for the known template.
* Label at least the minimum supported training set with representative variations, then expand from held-out failures rather than inventing accuracy estimates.
* Record model ID, API version, training dataset identity, field schema version, and evaluation result in controlled operational metadata.
* Split visually distinct layouts into separate models or composed paths if held-out evidence shows structural variation.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Custom neural model and training findings.

Dependencies:
* P01-T01
* P01-T02
* P02-T01

<!-- rpi:phase id=P03 -->
### [ ] P03: Interpret relationships and corrections

Goals:
* Associate overflow and continuation text, preserve reading order, distinguish crossed-out text, and identify ambiguous cases.

Dependencies:
* P02 and representative evidence from P01.

Changes in the map: Adds spatial interpretation and semantic fallback between field extraction and final review.

<!-- rpi:task id=P03-T01 -->
#### [ ] P03-T01: Implement spatial candidate association

Goals:
* Assign candidate continuation spans to the correct field without changing the underlying OCR evidence.

Requirements:
* FR-002
* FR-006
* NFR-001

Details:
* Combine field regions, labels, nearby text, page columns, continuation boxes, and arrows. Prefer explanations and coordinates over a flat text-position heuristic.
* Emit candidate uniqueness, candidate distance, reading-order consistency, and competing-field evidence.
* Route weak or competing candidates to review instead of silently choosing the nearest field.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Reading-order and overflow findings.

Dependencies:
* P02-T01
* P02-T02

<!-- rpi:task id=P03-T02 -->
#### [ ] P03-T02: Implement correction and annotation interpretation

Goals:
* Preserve crossed-out text as an annotation and determine intended final values only with supporting evidence.

Requirements:
* FR-007
* NFR-002

Details:
* Preserve OCR spans and polygons before correction interpretation.
* Use layout and annotation signals first; add Azure Content Understanding or another governed semantic pass only when the layout result is ambiguous or the layout varies.
* Mark crossed-out, corrected, and ambiguous spans explicitly. Never let a visible crossed-out span become a final value without a grounded intended-value decision.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Crossed-out text and Content Understanding findings.

Dependencies:
* P03-T01

<!-- rpi:phase id=P04 -->
### [ ] P04: Add review, evaluation, and release gates

Goals:
* Prevent unreviewed ambiguous values from becoming downstream application data and establish measurable release evidence.

Dependencies:
* P03 and approved NFR thresholds.

Changes in the map: Adds confidence and ambiguity review gates before application data output.

<!-- rpi:task id=P04-T01 -->
#### [ ] P04-T01: Implement composite review routing

Goals:
* Automatically accept only validated candidates and send transcription, association, correction, or policy ambiguity to human review.

Requirements:
* FR-008
* NFR-001
* NFR-004

Details:
* Compute a composite review decision from OCR confidence, field confidence, candidate uniqueness, source-span quality, reading-order consistency, annotation state, and business validation.
* Do not assume an internal numeric threshold is correct until calibrated on the controlled test corpus.
* Human review should expose original text spans and coordinates, candidate alternatives, correction status, and the reason for review.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Confidence and human-review findings.

Dependencies:
* P03-T01
* P03-T02

<!-- rpi:task id=P04-T02 -->
#### [ ] P04-T02: Establish measured evaluation and release gates

Goals:
* Verify field transcription, field assignment, reading order, correction handling, and human-review routing against a held-out labeled corpus.

Requirements:
* FR-009
* NFR-001
* NFR-003
* NFR-004

Details:
* Measure field exact match and normalized match, span association correctness, reading-order correctness, crossed-out/intent status correctness, ambiguous-case recall, straight-through acceptance, and reviewer correction rate.
* Require held-out evidence and human approval before a production release. Do not use repository-free benchmark claims as release evidence.
* Add a drift and retraining trigger for new layout variants and recurring review reasons.

References:
* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Remaining evidence gaps and production-readiness blockers.

Dependencies:
* P01-T01
* P02
* P03
* P04-T01

## User Decisions and Requirements

### Confirmed User Direction

* Planning should proceed with a readiness-gated implementation plan.
* The repository must not contain applicant forms, personal information, or extracted customer text without approval.
* The architecture should preserve OCR evidence and route ambiguous cases for human review.

### Planning Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Planning impact |
|-------|---------------------------|--------|-------|----------------------------|----------|-----------------|
| D1 | Approved evidence source and controlled corpus | Unresolved | User/evidence | Needed to validate layouts, handwriting, overflow, corrections, and thresholds | C1 | Gates P01-T01, P04-T02 |
| D2 | Production data boundary, Azure region, retention, and review process | Unresolved | User/security/platform | Needed to confirm service use and data handling | C1 | Gates P02-T01 and deployment follow-up |
| D3 | Application field catalog and final reading-order authority | Unresolved | User/domain owner | Needed to define FR-002 and normalize output | C1 | Gates P01-T02 and P03 |

#### D1: Approved evidence source

Provide the approved synthetic corpus or controlled evidence location.

* A: Approved synthetic or public evidence with no PII (recommended)
* B: Approved private evidence accessible through a controlled source system

No form contents or personal data should be copied into the repository.

#### D2: Production boundary and Azure region

Confirm the approved Azure region, data-processing boundary, retention policy, and human-review owner.

* A: Approve a specific Azure region and controlled workflow (recommended)
* B: Defer all production configuration and limit planning to an evaluation-only design

#### D3: Field catalog and reading-order authority

Provide or approve the authoritative application field catalog and reading-order rules.

* A: Use a domain-owned field catalog and page map (recommended)
* B: Define a workshop-only catalog for an evaluation prototype

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Planning execution and readiness | Partial; Not ready for implementation accuracy and release decisions |
| Decision participation | user-owned; current group answers are required before implementation |
| Blockers | Representative evidence, production boundary, region, field catalog, and objective thresholds |
| Latest critique | [.copilot-tracking/reviews/plans/2026-11-30/whole-form-handwritten-application-extraction-plan-critique.md](../../reviews/plans/2026-11-30/whole-form-handwritten-application-extraction-plan-critique.md) with Revise |
| Relevant research | [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md) |
| Plan | `.copilot-tracking/plans/2026-11-30/whole-form-handwritten-application-extraction-plan.md` |
| Changes-record role | `.copilot-tracking/changes/2026-11-30/whole-form-handwritten-application-extraction-changes.md` is implementation evidence |
| Continuation owner | User |
| Required gates or confirmations | Approved evidence source, field catalog, Azure region and data boundary, review owner, and objective thresholds |
| Next action | Supply D1-D3 evidence and objective acceptance thresholds, then revise P04-T01 and P04-T02 |

## Goals

* Build an auditable whole-form extraction pipeline that preserves grounded OCR evidence.
* Associate overflow text and corrections with the correct application fields.
* Route uncertain values to human review instead of silently accepting them.
* Measure field accuracy, association correctness, correction handling, and straight-through-processing behavior.

## Scope and Non-Goals

### In Scope

* Azure Document Intelligence Layout/Read and custom neural field extraction.
* Azure Content Understanding as a semantic fallback for variable layouts or annotation-heavy documents.
* Synthetic or controlled evidence setup.
* Normalized field and span contracts.
* Reading-order, overflow, correction, human-review, and evaluation design.

### Non-Goals

* Processing real applicant data in this repository.
* Selecting a production service region or retention policy without approval.
* Selecting final accuracy thresholds without a held-out corpus.
* Implementing an application database, UI, or downstream decision logic.
* Deploying or committing Azure credentials.

## Functional Requirements

* FR-001: Preserve a controlled test corpus and explicit field, span, status, and ambiguity labels.
* FR-002: Associate continuation text with exactly one candidate field or mark the association ambiguous.
* FR-003: Preserve original text, page, coordinates, confidence, and source method for each extraction.
* FR-004: Intake supported documents and produce grounded layout evidence.
* FR-005: Extract configured application fields through a pinned, metadata-recorded model configuration.
* FR-006: Preserve reading order and competing candidate evidence.
* FR-007: Preserve crossed-out text as an annotation and only output a grounded intended final value.
* FR-008: Route low-confidence or ambiguous fields to human review.
* FR-009: Evaluate and report field, span, reading-order, correction, and review-routing performance.

## Non-Functional Requirements

* NFR-001: High-risk or ambiguous extraction must fail toward human review, not automatic acceptance.
* NFR-002: All extracted values must be traceable to source text spans and page coordinates.
* NFR-003: Test evidence must follow the approved no-copy and PII boundary.
* NFR-004: Release thresholds must be derived from representative held-out evidence before production use.

## Risks and Open Questions

| Priority | Type | Risk, question, or planning item | Affected work | Impact | Smallest action or evidence needed | Owner |
|----------|------|---------------------------------|---------------|--------|-----------------------------------|-------|
| H | Risk | No representative form corpus exists | P01-T01, P04-T02 | Cannot validate handwriting or threshold behavior | Provide synthetic or approved controlled samples | User |
| H | Open question | Field catalog and reading order are undefined | P01-T02, P03 | Cannot define authoritative output | Provide field map and reading-order rules | User/domain owner |
| H | Risk | PII or applicant text enters repository prompts or artifacts | Plan-wide | Privacy and compliance breach | Preserve approved source-system boundary | User/security |
| M | Risk | A layout variation exceeds custom neural model coverage | P02-T02 | Field extraction accuracy can degrade | Add visually distinct held-out layouts | Downstream |
| M | Open question | Azure region and service availability are unknown | P02-T01 | Deployment or API assumptions may be invalid | Confirm approved region and API version | User/platform |
| M | Risk | Confidence thresholds become arbitrary | P04-T01, P04-T02 | Automation or review routing becomes unreliable | Calibrate composite thresholds on held-out evidence | Downstream |

## Dependencies

* Approved evidence location or synthetic corpus: required for implementation validation.
* Domain field catalog and reading-order rules: required for field contract and interpretation tests.
* Azure subscription, resource, region, and credentials: required for document analysis and model training.
* Human-review process: required for ambiguous values and release approval.

## Sources

* [.copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md](../../research/2026-11-30/whole-form-handwritten-application-extraction-research.md): Evidence-backed Azure service comparison and recommended hybrid architecture.
* [docs/getting-started/partner-workshop-setup.md](../../../docs/getting-started/partner-workshop-setup.md): Workshop scenario, evidence boundary, and production-output constraint.

## Critique Disposition

* Critique setting and provenance: standard; default selected because no deep or skip direction was supplied
* Critique status: Complete
* Latest critique and verdict: [.copilot-tracking/reviews/plans/2026-11-30/whole-form-handwritten-application-extraction-plan-critique.md](../../reviews/plans/2026-11-30/whole-form-handwritten-application-extraction-plan-critique.md) with Revise
* Earlier critiques: none
* Limitations: Actual OCR accuracy and production behavior remain unassessed without representative evidence

| Critique run and finding | Disposition | Action owner | Exact resolving evidence | Decision route | Plan response or residual risk |
|--------------------------|-------------|--------------|--------------------------|----------------|--------------------------------|
| PC-001 | open | User and planner | Approved thresholds and held-out evaluation evidence | Significant threshold decision plus direct plan revision | Add objective review and release thresholds to NFR-001, NFR-004, P04-T01, and P04-T02 |

## Artifact Self-Check

* [ ] Executive Summary, What You May Not Know, and the Phase Checklist come first and are understandable without reading the supporting sections
* [ ] Confirmed direction, grouped decisions, readiness, goals, scope, requirements, risks, and dependencies are current and consistent with the Phase Checklist
* [ ] Planning decision participation and provenance are recorded; user-owned decisions require the evidence and constraints listed in D1-D3
* [ ] Functional and non-functional requirements are current, and every FR-nnn and NFR-nnn is cited by at least one task
* [ ] Every Pxx has Goals, Dependencies, and a Changes in the map line; every Pxx-Txx has Goals, Requirements, Details, References, and Dependencies
* [ ] Open decisions, risks, and questions live in their tables with affected Pxx-Txx named
* [ ] Existing research and workshop documentation are linked from this plan
* [ ] Paths that do not exist yet, including the changes record, remain plain paths or code spans
* [ ] Risks, open questions, blockers, and unresolved decisions have owners and next actions
* [ ] Planning execution, readiness, continuation owner, gates, next action, and implementation paths are complete and consistent
* Checked sections: Executive Summary, Phase Checklist, User Decisions and Requirements, Planning Readiness and Next Step, Goals, Scope and Non-Goals, Requirements, Risks, Sources
* Missing or limited sections: Representative evidence, field catalog, production boundary, objective thresholds, and critique result

## Follow-Up Items

* None

## Handoff

* Authoritative implementation handoff: Planning Readiness and Next Step
