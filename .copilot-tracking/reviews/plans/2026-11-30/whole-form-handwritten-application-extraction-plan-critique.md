<!-- markdownlint-disable-file -->
# RPI Plan Critique: Whole-Form Handwritten Application Extraction

## Metadata

* Task ID: P01
* Critique date: 2026-11-30
* Plan: .copilot-tracking/plans/2026-11-30/whole-form-handwritten-application-extraction-plan.md
* Critique execution: Complete
* Critique depth: standard
* Depth provenance: default
* Critique type: initial
* Earlier critique: not applicable

## Inputs and Criterion Boundary

* Task context and caller requirements: Plan a readiness-gated implementation for grounded handwritten application-form extraction with human review.
* Research and evidence considered: .copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md and the implementation plan.
* Decisions, dependencies, task Goals, and task Requirements considered: D1-D3, P01-P04, FR-001 through FR-009, and NFR-001 through NFR-004.
* Assessment boundary: Supplied plan and evidence only. No representative application forms or production configuration were assessed.

## Lens Assessments

| Lens | Scope | Reasoning effort and source | Status | Candidates |
|------|-------|-----------------------------|--------|------------|
| Coverage | P01-P04 and FR-001 through FR-009 | low (direct host default) | Complete | 1 adopted; 3 rejected as already gated |
| Evidence | Plan claims, Details, References, and the supplied research | medium (direct host default) | Complete | 0 adopted; 2 rejected as missing evidence rather than false evidence |
| Executability | P01-P04 dependencies and implementation sequence | medium (direct host default) | Complete | 0 adopted; 2 rejected as locally resolvable implementation choices |
| Risk | P01-P04 risks, safety, PII, and human-review gates | medium (direct host default) | Complete | 0 adopted; 1 rejected because PII handling is already a blocking constraint |

## Coverage Assessment

| Requirement, research, phase, or task ID | Coverage | Evidence or concern |
|------------------------------------------|----------|---------------------|
| FR-001 through FR-009 | Partial | P01-P04 cover each functional requirement, but P04-T02 records metrics without objective pass thresholds |
| NFR-001 | Partial | The fail-to-review behavior is stated, but the conditions and threshold source are unresolved |
| NFR-002 | Covered | P01-T02, P02-T01, and P03 require spans and coordinates |
| NFR-003 | Covered | P01-T01 and D1-D3 keep evidence and PII controls explicit |
| NFR-004 | Partial | Held-out evidence is required, but the NFR has no objective threshold or verification split |
| P01-T01 | Covered | Evidence corpus scope and privacy boundary are explicit |
| P01-T02 | Covered | Output traceability and span status requirements are explicit |
| P02-T01, P02-T02 | Covered | Grounded layout extraction and custom field extraction are explicit |
| P03-T01, P03-T02 | Covered | Association, reading order, correction, and ambiguity behavior are explicit |
| P04-T01, P04-T02 | Partial | Review routing and metrics are explicit, but release gates require supplied thresholds |

## Verdict

* Verdict: Revise
* Rationale: The phases and requirements are internally coherent, but NFR-001 and NFR-004 remain non-verifiable without an objective threshold set and a representative held-out evidence split. This prevents a final implementation-ready gate.

## Earlier Finding Reconciliation

Not applicable.

<!-- rpi:critique id=PC-001 -->
### PC-001 [High]: Release and review gates lack objective acceptance thresholds

* Related IDs: NFR-001, NFR-004, P04-T01, P04-T02, D1
* Evidence: .copilot-tracking/plans/2026-11-30/whole-form-handwritten-application-extraction-plan.md
* Concern: P04-T01 says to combine signals and P04-T02 says to measure metrics, but neither specifies an objective minimum field-association accuracy, ambiguity recall, false-acceptance limit, or held-out evaluation split.
* Impact: Review routing and production release could remain subjective and cannot be tested consistently.
* Smallest useful change: Add objective threshold fields and held-out split requirements to NFR-001 and NFR-004 after the controlled corpus establishes them, and cite those thresholds in P04-T01 and P04-T02.
* Action owner: User for domain or privacy thresholds, planner for recording exact values and verification conditions
* Exact resolving evidence: Approved NFR thresholds plus a held-out labeled corpus and an evaluation report showing each threshold
* Decision route: Significant or divergent user decision for acceptance thresholds; direct planner correction once the values are supplied

## Strengths and Residual Risk

* The plan preserves grounded source spans and coordinates and fails uncertain associations toward human review.
* Representative evidence, Azure region, PII boundary, and field authority are explicitly modeled as blockers rather than silent assumptions.

## Questions or Blocking Evidence Gaps

* D1: Provide the approved evidence source and controlled corpus.
* D2: Confirm the production data boundary, Azure region, retention policy, and review owner.
* D3: Provide or approve the field catalog and reading-order authority.

## Limitations

* The critique did not assess actual OCR accuracy, model behavior, or production availability because no representative forms or Azure configuration were supplied.

## Recommended Next Action

* Highest-impact finding: PC-001
* Action owner: User for acceptance thresholds and evidence; planner for plan reconciliation
* Smallest next action: Supply D1-D3 and the objective acceptance thresholds, then revise the plan and rerun the critique
* User response required: yes
