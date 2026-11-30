<!-- markdownlint-disable-file -->
# Task Research: Handwritten Form Extraction Validation

| Field              | Value |
|--------------------|-------|
| Date               | 2026-11-30 |
| Researcher / agent | rpi-research |
| Output mode        | analysis |

## Executive Summary

* Bottom line: Scenario validation should use representative, labeled forms and separate measures for OCR transcription, field association, correction interpretation, and human review. This pass cannot establish business impact, form-specific accuracy, or production thresholds without SME input and approved representative forms.
* Why this matters: Generic confidence scores do not establish whether a handwritten span belongs to the intended field or whether a correction was interpreted correctly.
* Research status: Complete for a general evaluation framework. It does not validate this form workflow.
* Confidence and uncertainty: High confidence that thresholds must be calibrated against representative scenario data; low confidence in any claim about actual form accuracy because no labeled forms or SME rules were supplied.

## What You May Not Know

The existing architecture research is not a substitute for labeled form samples or SME-validated business rules.

## Findings

### A confidence score is a routing signal, not proof that a value belongs to the right field

Document Intelligence reports word and field confidence estimates, but its documentation says not all fields return a confidence score and OCR text confidence is separate from key/value extraction confidence. Content Understanding can provide field confidence and grounding to a page location and span. For this scenario, confidence should be evaluated alongside field association, correction interpretation, and source grounding. A single generic threshold cannot be justified from the workshop brief.

* Questions: Q6
* Evidence state: Evidence-backed finding
* Evidence: C4, W8, W9
* Confidence and limits: High confidence for the distinction between scores and complete correctness based on product documentation. Verify score behavior and grounding for the eventual API and schema.

Supporting detail: Microsoft's Document Intelligence guidance advises examining both `readResults` and `pageResults`; read confidence does not affect key/value extraction confidence. Content Understanding describes grounding as page coordinates and spans to help a reviewer inspect the source. Neither establishes that an arrow or crossed-out entry was interpreted according to this business process.

### Evaluation needs representative, held-out examples and error analysis by failure type

NIST guidance calls for realistic test sets representative of expected conditions, documented metrics and methods, and disaggregated results where useful. Applied to this scenario, evaluation examples should cover form versions, languages, scan/photo quality, handwriting variation, overflow, arrows, crossed-out entries, and ambiguous corrections. This is a proposed coverage list derived from the scenario, not a claim that those variations are present in actual forms.

* Questions: Q7
* Evidence state: Evidence-backed finding
* Evidence: C3, C5, W10, W11
* Confidence and limits: High confidence in the need for representative testing and documented methods. Sample size and exact strata remain unknown until the SME defines the form population and risks.

Supporting detail: Report transcription errors separately from wrong-field association, wrong correction status, omitted values, and human-review outcomes. This separation follows the scenario's distinct failure modes; it is not a prescribed metric set from NIST.

### The SME must define intended use, consequences, and reviewer authority before thresholds can be set

NIST calls for documenting business context, expected impacts and costs, system limits, human oversight, and risk tolerance. Microsoft recommends scenario-specific pilots to estimate confidence ranges and extraction quality before choosing automation and human-review thresholds. The SME therefore needs to identify critical fields, consequences of each error type, who can resolve ambiguous cases, and the acceptable balance between missed errors and review burden.

* Questions: Q8
* Evidence state: Evidence-backed finding
* Evidence: C2, C3, W8, W10, W11
* Confidence and limits: High confidence that these inputs are prerequisites for defensible acceptance criteria. No numeric threshold, business metric, or cost can be inferred from public guidance.

## Recommendation and Alternatives

* Recommendation or decision state: Use a risk-based evaluation framework as research input: define error classes and critical fields with the SME; evaluate on approved, representative, held-out examples; examine extraction and OCR confidence separately; preserve source grounding; and route unresolved or high-impact cases to a qualified reviewer. This is general evaluation guidance, not a business or service decision.
* Rationale: NIST recommends representative realistic test sets, documented methods, and context-specific impact assessment. Microsoft advises piloting on the customer's scenario before calibrating thresholds and supports grounding for human verification. Evidence: W8-W11.
* What could change this result: SME-confirmed business rules, approved sample evidence, and current API-specific behavior. Do not deploy thresholds based only on public examples or training metrics.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|---|---|---|---|---|
| Risk-based evaluation on representative examples | Measures scenario performance and exposes error classes | Requires SME-defined conditions and approved labeled data | W8-W11 | General guidance supported |
| Use vendor confidence threshold alone | Simple routing policy | Can miss wrong associations or uncovered cases; no local calibration | W8-W11 | Not supported as sufficient |
| Production accuracy assessment | Case-specific results | Requires approved labeled forms and SME criteria | C2, C3 | Deferred |

## Scope and Questions

* Goal: Identify evidence-supported practices for evaluating handwritten whole-form extraction and routing uncertain results to review.
* Audience and use: SME and workshop participants deciding what evidence and criteria to gather before business requirements or production claims.
* In scope: General evaluation design, confidence limitations, representative labeled data, error analysis, and human-review considerations in public primary sources.
* Out of scope: Actual customer or applicant evidence, validated business impact, service selection, implementation, pricing, and production accuracy claims.
* Decision and evidence criteria: Primary and authoritative sources; specific relevance to OCR/document extraction; distinguish general guidance from case-specific unknowns.
* Requested output: Analysis of public evidence and the smallest next evidence needed from the SME.

| ID | Question | Source | Status |
|---|---|---|---|
| Q6 | What can confidence scores establish, and what do they leave unproven for this scenario? | Existing research and current official documentation | Answered generally; case behavior unvalidated |
| Q7 | What evidence is needed to evaluate extraction quality for the target form workflow? | Existing research and current authoritative guidance | Answered generally; sample population unknown |
| Q8 | What must the SME define before acceptance or human-review thresholds can be set? | Workshop scenario and existing context pack | Answered generally; SME input pending |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|---|---|---|---|---|---|---|
| D5 | Use scenario-only public sources for this pass | Confirmed | User | User selected scenario-only research | Conversation | Keeps results general; no production evidence is analyzed |
| D6 | Set business or production acceptance thresholds | Deferred; user will identify SME owner | User/SME | No approved forms, business rules, or baseline are available; user will identify the SME owner | C2, C3, W8, W10 | Required before planning measurable acceptance or production readiness |

### D6: Business and review criteria

Can you provide the SME's validated answers and the approved evidence location (path or controlled link), or identify who will supply them?

* A: Provide the SME answers and approved source location; research can validate scenario-specific rules without copying protected forms into the repository.
* B: Provide the SME contact or owner and keep case-specific research paused until evidence is available.

Context: Current evidence supports a general evaluation framework only. Numeric thresholds, impact, and production readiness cannot be set from vendor examples or public guidance.

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|---|---|---|---|---|---|
| H | Open question | Which fields and errors have material business consequences? | Cannot set risk-weighted review rules | SME identifies critical fields, error consequences, and decision owner | SME |
| H | Open question | How well does extraction perform on actual layouts and handwriting? | No accuracy or readiness claim can be supported | Approved representative, labeled form set and agreed evaluation criteria | User/data owner |
| M | Open question | Which uncertain cases require mandatory human review? | Review workflow and escalation criteria remain unspecified | SME confirms exception classes and reviewer authority | SME |
| M | Limitation | Generic confidence may not cover wrong-field association or correction semantics | A high score may still accompany an incorrect interpretation | Score field assignment and correction outcomes separately against labeled examples | Research/data owner |

## Planning Readiness and Next Step

| Field | Record |
|---|---|
| Research disposition | Executed; scenario-only pass |
| Decision participation | User-owned; user selected scenario-only public research |
| Planning Readiness | Not ready for case-specific planning; SME rules and approved evaluation evidence are missing |
| Research depth and helpers | One focused cycle completed (Wider, Deeper, Contrarian); no helpers used |
| Blockers | No SME answers, approved evidence location, or representative labeled forms |
| Output mode and planning support | Analysis; does not force a service or business recommendation |
| Continuation owner | User/manual RPI workflow |
| Required gates or confirmations | Confirm evidence boundary, form owner, critical fields, error consequences, and reviewer rules |
| Next action | Get SME answers, approved evidence location, and representative labeled examples before case-specific research or planning |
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
| Prior knowledge | Continued IDs from whole-form-handwritten-application-extraction-research.md; its Q1-Q5, C1-C2, W1-W7, D1-D4, and six findings remain canonical for prior architecture research |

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
| Convergence | Provide SME answers/source or identify the SME owner? | User will identify the SME owner | Case-specific research remains paused pending SME context and approved evidence location |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: Focused; user-selected scenario-only sources; no applicant evidence.

##### Wave 1: Wider

* Focus and questions: Identify official guidance on confidence, OCR quality measurement, validation samples, and human review.
* Evidence: W8 establishes that product confidence estimates do not cover all fields and that OCR/read confidence differs from field extraction confidence; W9 establishes confidence and grounding behaviors for Content Understanding; W10 and W11 describe context-specific TEVV and representative testing.
* Reflection: Confidence helps route review, but must be calibrated and interpreted with grounding and task-specific error measures.

##### Wave 2: Deeper

* Focus and questions: Inspect evaluation and confidence definitions, metrics, and sampling caveats in primary documentation.
* Evidence: W8 recommends a pilot to determine scenario-specific quality and confidence ranges; W9 explains grounding at page coordinates/spans and says labels cannot correct OCR recognition errors; W10 calls for representative realistic sets, documented methods, and relevant experts.
* Reflection: The test set must distinguish transcription, association, and correction errors. A general sample count or threshold is not supported for this case.

##### Wave 3: Contrarian

* Focus and questions: Check counter-evidence against treating a generic confidence threshold or small synthetic sample as sufficient acceptance evidence.
* Evidence: W8's example threshold is illustrative for a customer pilot, while W10-W11 require context-valid evaluation and account for harm and human oversight. W9's labeled examples improve extraction in representative formats but do not repair text-recognition errors.
* Reflection: A copied confidence cutoff, training score, or small convenience sample would overstate evidence. Public sources do not establish cost-effective review rates or accuracy for this scenario.

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|---|---|---|---|---|
| Confidence suffices for automatic acceptance | W8-W11 | Rejected as a sufficient basis | Scores and grounding help but do not prove field association or correction intent; thresholds need scenario evidence | Use confidence only within documented risk-based evaluation |
| Representative scenario testing is required | W8, W10, W11 | Accepted as general guidance | Vendor and NIST guidance converge on evaluation in intended context | SME must define sample coverage and critical errors |
| Numeric thresholds can be chosen from public examples | W8, W10-W11 | Rejected | Examples are illustrative; impact and risk tolerance are local | Case-specific thresholds remain blocked |

* Another complete three-wave cycle needed: No, for this focused public-source pass.
* Trigger or stop basis: Primary sources converged on scenario-specific pilots, representative test data, grounding, and documented methods; the remaining uncertainty depends on SME and approved case evidence rather than more general sources.
* Readiness or revalidation effect: General evaluation guidance is supported; business impact, numeric thresholds, and production readiness remain unresolved.

### Evidence Log

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|---|---|---|---|---|---|---|
| C3 | Scenario includes overflow, arrows, corrections, reading order, crossed-out text, and human review | docs/getting-started/partner-workshop-role-tracks.md `Subject Matter Expert track`; copilot-tracking/handwritten-form-ocr-session-context.md `Topic` | not applicable | read | High | Scenario boundary |
| C4 | Business facts and case evidence are not yet validated; questions and output roots are pending | .copilot-tracking/research/2026-11-30/handwritten-form-ocr-context.md `Facts, assumptions, and unknowns`; copilot-tracking/handwritten-form-ocr-session-context.md `Evidence Location` | not applicable | read | High | SME context pack is draft |
| C5 | Prior research reports score limits and unresolved representative sample and threshold needs | .copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md `Findings`; `Risks and Open Questions` | not applicable | read | High | Prior research lineage |
| W8 | Document Intelligence word/read and field/key-value confidence are separate, not all fields have scores, and customers should pilot their scenario to set thresholds | [Interpret and improve model accuracy and confidence scores](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence?view=doc-intel-4.0.0) | 2026-11-30; 2024-11-30 GA API described | web; official Microsoft Learn | High | Training accuracy varies by model type |
| W9 | Content Understanding confidence and grounding can route review and identify page coordinates/spans; labeled samples do not fix OCR text recognition errors | [Document analysis with confidence, grounding, and labeled samples](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/document/analyzer-improvement) | 2026-11-30; page updated 2026-08-10; 2025-11-01 GA and 2026-06-01 preview described | web; official Microsoft Learn | High | Preview features are not recommended for production |
| W10 | NIST calls for documented test sets, metrics, methods, representative deployment-like evaluation, human oversight, and ongoing monitoring | [AI RMF Core](https://airc.nist.gov/airmf-resources/airmf/5-sec-core/) | 2026-11-30; NIST AI RMF Core | web; official NIST | High | General risk guidance, not a form-specific metric contract |
| W11 | Accuracy should use realistic representative test sets, document methodology, consider disaggregation, and account for risk severity and human intervention | [AI Risks and Trustworthiness](https://airc.nist.gov/airmf-resources/airmf/3-sec-characteristics/) | 2026-11-30; NIST AI RMF characteristics | web; official NIST | High | General guidance; scope and sample size remain case-specific |

### Artifact Self-Check

* [x] User-facing sections explain result, scope, findings, alternatives, decisions, risks, readiness, and next action.
* [x] Every material finding has one evidence state and an evidence ID.
* [x] Findings explain evidence, confidence basis, limitations, and practical implications.
* [x] Every codebase finding has a `C#` path and stable heading; every external finding has a `W#`, direct source link, retrieval date, and version/context.
* [x] The executed cycle records Wider, Deeper, Contrarian, reflections, synthesis, dispositions, and re-entry decision.
* [x] Method, posture, evidence root, constraints, extension selection, participation, prior-knowledge lineage, and helper use are recorded.
* [x] Analysis mode preserves the decision state without forcing a service selection.
* [x] User-owned decision and unresolved input request are recorded.
* [x] Disposition, readiness, blockers, continuation owner, gates, and next action are recorded.
* [x] No secrets or applicant data were recorded; writes stayed within the research root.
* Checked sections: Full artifact and evidence log.
* Missing or limited sections: Case-specific evidence, SME-confirmed business facts, and production thresholds.
