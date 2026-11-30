<!-- markdownlint-disable-file -->
# Task Research: Handwritten Form Extraction Validation

| Field              | Value |
|--------------------|-------|
| Date               | 2026-11-30 |
| Researcher / agent | rpi-research |
| Output mode        | analysis |

## Executive Summary

* Bottom line: Pending research. This pass uses only the workshop scenario and public sources; it cannot validate business impact, form-specific accuracy, or production thresholds without SME input and approved representative forms.
* Why this matters: Generic confidence scores do not establish whether a handwritten span belongs to the intended field or whether a correction was interpreted correctly.
* Research status: In progress.
* Confidence and uncertainty: Prior research already supports the broad OCR architecture. Current primary sources will be checked for evaluation and human-review practices; all case-specific thresholds remain unknown.

## What You May Not Know

The existing architecture research is not a substitute for labeled form samples or SME-validated business rules.

## Findings

### Validation approach remains under research

* Questions: Q6, Q7, Q8
* Evidence state: Unresolved possibility
* Evidence: C1-C3, W8-W10 pending
* Confidence and limits: No case-specific measurement can be inferred from public guidance.

## Recommendation and Alternatives

* Recommendation or decision state: No business or service decision is made in this analysis pass.
* Rationale: The caller authorized scenario-only public research, while SME facts, evidence location, and representative forms are unavailable.
* What could change this result: SME-confirmed field rules, approved representative data, and target workflow constraints.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|---|---|---|---|---|
| Public-source validation guidance | Defines a safe evaluation framework | Cannot validate this workflow's accuracy or business value | W8-W10 pending | Under research |
| Production accuracy assessment | Case-specific results | Requires approved labeled forms and SME criteria | C1 | Deferred |

## Scope and Questions

* Goal: Identify evidence-supported practices for evaluating handwritten whole-form extraction and routing uncertain results to review.
* Audience and use: SME and workshop participants deciding what evidence and criteria to gather before business requirements or production claims.
* In scope: General evaluation design, confidence limitations, representative labeled data, error analysis, and human-review considerations in public primary sources.
* Out of scope: Actual customer or applicant evidence, validated business impact, service selection, implementation, pricing, and production accuracy claims.
* Decision and evidence criteria: Primary and authoritative sources; specific relevance to OCR/document extraction; distinguish general guidance from case-specific unknowns.
* Requested output: Analysis of public evidence and the smallest next evidence needed from the SME.

| ID | Question | Source | Status |
|---|---|---|---|
| Q6 | What can confidence scores establish, and what do they leave unproven for this scenario? | Existing research and current official documentation | Open |
| Q7 | What evidence is needed to evaluate extraction quality for the target form workflow? | Existing research and current authoritative guidance | Open |
| Q8 | What must the SME define before acceptance or human-review thresholds can be set? | Workshop scenario and existing context pack | Open |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|---|---|---|---|---|---|---|
| D5 | Use scenario-only public sources for this pass | Confirmed | User | User selected scenario-only research | Conversation | Keeps results general; no production evidence is analyzed |
| D6 | Set business or production acceptance thresholds | Deferred | User/SME | No approved forms, business rules, or baseline are available | C1 | Required before planning measurable acceptance or production readiness |

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|---|---|---|---|---|---|
| H | Open question | Which fields and errors have material business consequences? | Cannot set risk-weighted review rules | SME identifies critical fields, error consequences, and decision owner | SME |
| H | Open question | How well does extraction perform on actual layouts and handwriting? | No accuracy or readiness claim can be supported | Approved representative, labeled form set and agreed evaluation criteria | User/data owner |
| M | Open question | Which uncertain cases require mandatory human review? | Review workflow and escalation criteria remain unspecified | SME confirms exception classes and reviewer authority | SME |

## Planning Readiness and Next Step

| Field | Record |
|---|---|
| Research disposition | Executed; scenario-only pass |
| Decision participation | User-owned; user selected scenario-only public research |
| Planning Readiness | Not ready for case-specific planning; SME rules and approved evaluation evidence are missing |
| Research depth and helpers | Cycle 1 in progress; no helpers used |
| Blockers | No SME answers, approved evidence location, or representative labeled forms |
| Output mode and planning support | Analysis; does not force a service or business recommendation |
| Continuation owner | User/manual RPI workflow |
| Required gates or confirmations | Confirm evidence boundary, form owner, critical fields, error consequences, and reviewer rules |
| Next action | Complete the public-source research, then ask the SME for the smallest evidence set listed above |
| Primary evidence file | .copilot-tracking/research/2026-11-30/handwritten-form-ocr-sme-validation-research.md; date from referenced session directory |

## Research Record

### Method and Boundaries

| Field | Record |
|---|---|
| Research posture and provenance | Focused; brief-based because this is a bounded follow-up to existing architecture research |
| Helper lane effort | None |
| Completion basis | Focus on validation and review practices that could change what the SME must provide; stop when primary sources converge or remaining questions require case evidence |
| Explicit limits or deadline | Scenario-only; public sources; no customer or applicant evidence |
| Codebase and external scope | HVE workshop context and tracking artifacts; official public guidance on OCR evaluation and human review |
| Initial candidate areas | Existing session context, SME context pack, prior research, official Azure and NIST material |
| Evidence root | /Users/rungtaweetamniramol/vscode/HVE/.copilot-tracking/research |
| Constraints and excluded sources | Read-only research except this artifact; no forms, personal data, source copying, implementation, or production claims |
| Prior knowledge | Continued IDs from whole-form-handwritten-application-extraction-research.md; its Q1-Q5, C1-C2, W1-W7, D1-D4, and Finding 1-6 remain canonical for prior architecture research |

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|---|---|---|---|
| instruction | .github/instructions/hve-core/copilot-tracking.instructions.md | Applies to research artifact path and conventions | Selected |
| instruction | .github/instructions/hve-core/copilot-tracking-location.instructions.md | Applies to tracking file discovery and location | Selected |
| instruction | .github/instructions/hve-core/markdown.instructions.md | Applies to Markdown quality | Selected |
| instruction | .github/instructions/hve-core/writing-style.instructions.md | Applies to concise writing style | Selected |
| skill | .github/skills/rpi/rpi-research/SKILL.md | User invoked `/rpi-research` | Selected |
| skill | .github/skills/rpi/rpi-research/references/research.md | Research cycle, evidence and participation protocol | Selected |
| skill | .github/skills/rpi/rpi-research/templates/research.md | Primary artifact structure | Selected |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|---|---|---|---|
| Intake | Use approved evidence or scenario-only public sources? | User selected scenario-only public research | Exclude case-specific claims; use analysis mode and preserve SME evidence gaps |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: Focused; user-selected scenario-only sources; no applicant evidence.

##### Wave 1: Wider

* Focus and questions: Identify official guidance on confidence, OCR quality measurement, validation samples, and human review.
* Evidence: Pending source review.
* Reflection: Pending.

##### Wave 2: Deeper

* Focus and questions: Inspect evaluation and confidence definitions, metrics, and sampling caveats in primary documentation.
* Evidence: Pending source review.
* Reflection: Pending.

##### Wave 3: Contrarian

* Focus and questions: Check counter-evidence against treating a generic confidence threshold or small synthetic sample as sufficient acceptance evidence.
* Evidence: Pending source review.
* Reflection: Pending.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Pending |

* Another complete three-wave cycle needed: Pending.
* Trigger or stop basis: Pending.
* Readiness or revalidation effect: Pending.

### Evidence Log

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|---|---|---|---|---|---|---|
| C1 | Scenario includes overflow, arrows, corrections, reading order, crossed-out text, and human review | docs/getting-started/partner-workshop-role-tracks.md `Subject Matter Expert track`; copilot-tracking/handwritten-form-ocr-session-context.md `Topic` | not applicable | read | High | Session and scenario boundary |
| C2 | Business facts and case evidence are not yet validated; questions and output roots are pending | .copilot-tracking/research/2026-11-30/handwritten-form-ocr-context.md `Facts, assumptions, and unknowns`; copilot-tracking/handwritten-form-ocr-session-context.md `Evidence Location` | not applicable | read | High | SME context pack is draft |
| C3 | Prior research reports scores do not establish correct field association and has unresolved sample and threshold needs | .copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md `Findings`; `Risks and Open Questions` | not applicable | read | High | Prior research lineage |

### Artifact Self-Check

* [ ] User-facing synthesis is complete.
* [ ] Every material finding has a stable evidence ID and one evidence state.
* [ ] Cycle has Wider, Deeper, and Contrarian waves with reflections and synthesis.
* [ ] Decisions, gaps, readiness, and next action are supported.
* Checked sections: Opening scope, direction, extensions, and prior knowledge.
* Missing or limited sections: External source review and synthesis.
