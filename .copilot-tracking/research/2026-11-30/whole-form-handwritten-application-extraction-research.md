<!-- markdownlint-disable-file -->
# Task Research: Whole-Form Handwritten Application Extraction

| Field              | Value |
|--------------------|-------|
| Date               | 2026-11-30 |
| Researcher / agent | rpi-research |
| Output mode        | convergence |

## Executive Summary

* Bottom line: Use a hybrid document-processing pipeline. Azure Document Intelligence provides deterministic OCR, layout, field grounding, and custom field extraction. Azure Content Understanding adds layout-aware, multimodal field extraction and explicit annotation handling for strikethroughs, underlines, highlights, and associated annotations. For this workshop scenario, the first implementation should remain document-based and deterministic, with a semantic interpretation layer only where spatial relationships and handwriting require reasoning.
* Why this matters: The target is not only text recognition. It also requires associating overflow with a field, preserving reading order, identifying final versus crossed-out text, and returning ambiguous associations for human review.
* Research status: Complete for an initial architecture recommendation. The exact accuracy, layout variation, and human-review thresholds remain blocked until approved representative evidence is available.
* Confidence and uncertainty: High confidence in the Azure service roles and hybrid architecture. Medium confidence in field-level accuracy and cost without real page samples, languages, scan quality, and target forms.

## What You May Not Know

OCR confidence does not prove that text belongs to the correct field. Field association is a separate layout and semantics problem. Likewise, a crossed-out word may be visible to OCR but is not automatically an intended final value. The solution needs evidence from page geometry, annotations, field regions, and confidence scores, plus an explicit human-review path.

## Findings

### A whole-form pipeline should separate OCR, layout, field extraction, and interpretation

The process should produce independent evidence stages: normalized page images, OCR words with locations and confidence, layout regions and reading order, candidate field values, and a final interpretation record that preserves why text was assigned or rejected.

* Questions: Q1, Q2, Q3
* Evidence state: ✅ Evidence-backed finding
* Evidence: C1, W1, W2, W3
* Confidence and limits: High confidence for the separation; no codebase implementation currently exists. The repository contains only the workshop scenario and tracking guidance.

Supporting detail: Azure Document Intelligence Read extracts printed and handwritten text and detects paragraphs, lines, words, locations, and languages. Layout extends this into text, tables, selection marks, and document structure. The Layout model supports clear photos and high-quality scans and returns bounding information that downstream logic can ground and audit.

### Document Intelligence custom neural models are the strongest baseline for stable application templates

For a known application form with repeatable fields and labeled examples, a custom neural model should be the primary field extractor. It combines layout and language features and supports key-value pairs, selection marks, tables, signatures, region labeling, and overlapping fields. It trains with a minimum of five labeled completed forms to begin, and a larger and more varied training set improves accuracy.

* Questions: Q1, Q4
* Evidence state: ✅ Evidence-backed finding
* Evidence: C1, C2, W1, W4, W5
* Confidence and limits: High confidence for the service fit. Medium confidence for handwriting and overflow accuracy until actual forms are tested.

Supporting detail: Use a custom field schema that separates a field's visible base value, overflow continuation, correction status, and review state. Region-label spans are useful when the initial label and overflow text overlap. Label enough samples to cover cross-outs, arrows, multiple continuation locations, and common page variations.

### Azure Content Understanding is the stronger option for semantic annotations and varying layouts

Content Understanding is a useful second-stage or alternative extraction tool when layouts vary and the solution must recognize relationships, infer fields, and analyze annotation elements. It offers layout-aware extraction, printed and handwritten text, strikethrough and underline association, confidence and grounding, and strongly typed custom schemas.

* Questions: Q1, Q2, Q3
* Evidence state: ✅ Evidence-backed finding
* Evidence: W6, W7
* Confidence and limits: High confidence in capability fit based on official documentation. Medium confidence in production readiness and exact per-region annotation semantics without representative testing.

Supporting detail: Microsoft recommends Document Intelligence custom models for labeled, highly structured applications and Content Understanding custom analyzers for zero-shot or variable-layout extraction. A hybrid design can use Document Intelligence for OCR and stable field extraction, then Content Understanding or a governed LLM for ambiguous overflow and correction interpretation.

### Reading order and field assignment require page-specific geometry rules

Do not rely on flat OCR text order for this scenario. Combine line and word polygons with field regions, labels, arrows, continuation boxes, and page columns. Preserve original spans and coordinates, and generate candidate assignments with a score and explicit reason. A candidate should be accepted automatically only above a scenario-specific threshold and when no competing field is materially closer.

* Questions: Q2, Q3
* Evidence state: 🔎 Partially supported claim
* Evidence: W2, W3
* Confidence and limits: Medium confidence. Official sources establish layout regions and text locations, but not the workshop's exact arrow, crossing-out, and field-association rules.

### Crossed-out text must be represented as an annotation, not silently removed

The extracted result needs a `status` for every text span, such as `intended`, `crossed-out`, `ambiguous`, or `continuation`. Preserve OCR text and polygon coordinates before deciding whether it affects the final field value. Crossed-out text should not be merged into a value merely because it is visible.

* Questions: Q3
* Evidence state: 🔎 Partially supported claim
* Evidence: W2, W7
* Confidence and limits: Medium confidence. Layout and annotation capabilities support this model, but strikethrough recognition and intended-value resolution need calibrated testing.

### Confidence and review thresholds should combine OCR confidence, field confidence, and ambiguity

Document Intelligence exposes confidence for words and extracted fields, while critical workflows benefit from human review. The system should not treat a model's confidence score as the same as a correct association. Define composite evidence for transcription confidence, field-region confidence, candidate uniqueness, reading-order consistency, and known business validation.

* Questions: Q5
* Evidence state: ✅ Evidence-backed finding
* Evidence: W5
* Confidence and limits: High confidence in the need for composite review rules. Threshold values require labeled test sets.

## Recommendation and Alternatives

* Recommendation or decision state: Converge on a two-track baseline: Azure Document Intelligence Layout/Read plus a custom neural field model for repeated form templates, with Azure Content Understanding used as an optional semantic pass for variable layouts and annotation-heavy cases.
* Rationale: This approach uses specialized OCR and field extraction for high-accuracy, grounded structured extraction, while reserving generative or semantic interpretation for the relationships and ambiguities that OCR alone cannot resolve. It aligns with Microsoft's guidance that Document Intelligence is strongest for labeled, highly structured applications and Content Understanding is strongest for zero-shot or complex, unstructured, or multimodal extraction. Evidence: W1, W4, W6, W7.
* What could change this result: A high-quality corpus showing consistent form layouts could simplify the design to a custom neural model plus geometry rules. Highly variable layouts or no useful labeling budget could justify a Content Understanding-led design. Unsupported regional deployment or data residency constraints could change the service choice.

| Option | Benefits | Costs and risks | Evidence | Disposition |
|--------|----------|-----------------|----------|-------------|
| Document Intelligence Layout/Read plus custom neural model | Deterministic grounding, field and table confidence, custom field labels, lower dependence on prompts | Labeling effort, template variation, arrow and cross-out semantics require custom rules | W1, W2, W3, W4, W5 | Recommended baseline |
| Content Understanding layout-aware custom analyzer | Variable layouts, handwritten text, annotation associations, grounding and confidence | Preview or version constraints, cost, schema and model behavior require evaluation | W6, W7 | Recommended for semantic fallback or separate test lane |
| Azure-hosted generative model only | Flexible interpretation and summarization | OCR preprocessing and grounding remain custom, less deterministic, prompt and model governance burden | W6 | Rejected for the primary extraction path |
| Pure geometry rules with one OCR engine | Simple, explainable, low inference cost | Brittle to handwriting, rotation, scan quality, arrows, and layout variation | W2, W3 | Rejected as the only implementation |

## Scope and Questions

* Goal: Select an evidence-backed extraction architecture for handwritten application forms that may contain overflow text, arrows, crossed-out text, and ambiguous associations.
* Audience and use: Workshop participants and downstream implementation planners defining a solution architecture and validation approach.
* In scope: OCR, layout, field extraction, reading order, handwritten text, corrections, human-review signals, Azure service alternatives, and planning readiness.
* Out of scope: Copying or processing any applicant forms or personal data, production deployment, model selection by real accuracy, regional pricing, implementation sequencing, and a specific vendor commitment.
* Decision and evidence criteria: Grounded text and field locations, support for handwriting, support for repeated or variable layouts, explicit annotation treatment, confidence or review mechanisms, and a practical label-training path.
* Requested output: Converged recommendation with alternatives and planning gaps.

| ID | Question | Source | Status |
|----|----------|--------|--------|
| Q1 | Which Azure extraction approach best fits a mostly stable application form with handwritten entries? | Workshop brief and official Azure documentation | Answered |
| Q2 | How should overflow and continuation text be associated with the correct field? | Workshop brief and layout/grounding capabilities | Answered at architecture level; implementation thresholds open |
| Q3 | How should crossed-out text and ambiguous corrections be distinguished from final values? | Workshop brief and annotation/layout capabilities | Answered at architecture level; evidence testing required |
| Q4 | What training and labeling strategy is appropriate for known form templates? | Azure custom model documentation | Answered |
| Q5 | How should the workflow decide to accept or review an extracted value? | Azure confidence guidance and workshop acceptance need | Answered at architecture level; thresholds open |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|-------|---------------------------|--------|-------|----------------------------|----------|------------------|
| D1 | Use Document Intelligence as the baseline extraction service | Confirmed for research convergence | Agent from evidence | It provides OCR, layout, field grounding, custom extraction, and confidence | W1, W2, W3, W4, W5 | Establishes the primary implementation lane |
| D2 | Use Content Understanding as the semantic fallback rather than the first primary service | Confirmed for research convergence | Agent from evidence | Best for variable layouts and annotations; stable-form accuracy and labeling favor Document Intelligence | W6, W7 | Limits cost and complexity unless testing justifies expansion |
| D3 | Require representative, approved sample forms before approving accuracy thresholds | Unresolved | User/evidence | No approved application samples or scan-quality metrics exist | C1 | Blocks production readiness and measurable acceptance criteria |
| D4 | Confirm production regions, data handling, retention, and review process | Unresolved | User/security/privacy owner | The workshop has no production data boundary or output root | C1 | Blocks implementation and deployment decisions |

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|----------|------|---------------------------------|--------|------------------------------------|-------|
| H | Open question | Representative forms are unavailable in the repository | Cannot calibrate layout, handwriting, and correction accuracy | Approved synthetic or controlled sample corpus with a field and span label set | User |
| H | Risk | Crossed-out text or correction arrows are misclassified | Incorrect applicant values could reach downstream decisions | Human-labeled spans for intended, crossed-out, overflow, and ambiguous text | Research/downstream |
| H | Risk | PII and applicant data enter prompts or repository artifacts | Privacy and compliance breach | Enforce approved evidence roots, controlled links, and no-copy evidence boundary | User/security |
| M | Open question | The field schema and intended reading order are not defined | A model and UI cannot preserve authoritative semantics | Produce an application field catalog and page/region map | User |
| M | Risk | Low-confidence values are automatically accepted | Automation amplifies OCR errors | Define composite confidence thresholds and mandatory review classes | Downstream |
| M | Further research | Service version and regional availability differ across deployments | Architecture or pricing assumptions may be invalid | Confirm target Azure region and approved API versions | User/platform |

## Planning Readiness and Next Step

| Field | Record |
|-------|--------|
| Research disposition | executed |
| Decision participation | agent-owned for architecture; user-owned for sample evidence and production constraints |
| Planning Readiness | Not ready |
| Research depth and helpers | Balanced, one complete Wider/Deeper/Contrarian cycle; no helper used |
| Blockers | Approved representative evidence, field schema, region/data constraints, and acceptance thresholds |
| Output mode and planning support | Convergence supports planning only after the blockers are resolved |
| Continuation owner | User/manual RPI workflow |
| Required gates or confirmations | Human approval for data boundary and production output roots; service-region confirmation; representative labeled test set |
| Next action | Run `/rpi-plan` only after the evidence and constraints listed above are supplied, or continue targeted research on the approved sample corpus |
| Primary evidence file | .copilot-tracking/research/2026-11-30/whole-form-handwritten-application-extraction-research.md |

## Research Record

### Method and Boundaries

| Field | Record |
|-------|--------|
| Research posture and provenance | Balanced; default posture selected because the architecture is broad but bounded by the supplied workshop scenario |
| Helper lane effort | No helpers used |
| Completion basis | Official Azure documentation adequately establishes OCR, layout, custom field extraction, annotation, confidence, and alternative roles. No form evidence is available to validate field accuracy |
| Explicit limits or deadline | No applicant data, personal data, images, or extracted customer text may enter repository artifacts |
| Codebase and external scope | HVE Core workshop documentation and official Microsoft Learn sources; no external source beyond Microsoft Learn was required |
| Initial candidate areas | Azure Document Intelligence Read, Layout, custom neural models, confidence guidance, and Azure Content Understanding |
| Evidence root | /Users/sirapop/Documents/HVE-Workshop/hve-innovation/.copilot-tracking |
| Constraints and excluded sources | Read-only repository research; no implementation or planning; no external screenshots or customer evidence |
| Prior knowledge | The repository has one handwritten-form-ocr workshop brief and no extraction implementation or source corpus |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|------|-----------|--------------------------------|----------------------------|
| skill | rpi-research | User invoked /rpi-research | Selected for evidence synthesis |
| skill | task-research | Prompt alias for task research | Selected as the invoking workflow context |
| instruction | copilot-tracking.instructions.md | Required under .copilot-tracking/research | Selected for artifact location and research boundaries |
| instruction | copilot-tracking-location.instructions.md | Required for locating tracking files | Selected to establish the codebase evidence root |
| instruction | markdown.instructions.md | Required for Markdown creation | Selected for repository Markdown conventions |
| instruction | writing-style.instructions.md | Required for Markdown prose | Selected for concise technical writing |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|----------------------|-----------------------------------|---------------------------------|--------------------------------|
| Intake | The caller supplied "Whole-form handwritten application extraction" | Enough context for a broad architecture research topic | Scoped to extraction architecture, not implementation |
| Evidence boundary | Repository scenario prohibits copying forms, images, personal information, or extracted customer text | No approved source evidence was present | External official sources used; no sensitive evidence copied |
| Convergence | Choose one primary architecture and alternatives | Evidence supports Document Intelligence plus an optional semantic fallback | Recommendation recorded |

### Research Cycle Log

#### Cycle 1

* Active posture, controls, and limits: Balanced; no helper; evidence boundary excluded all applicant data and customer text

##### Wave 1: Wider

* Focus and questions: Identify OCR, layout, custom field extraction, annotation, confidence, and alternatives in Azure
* Evidence: W1 establishes Read and Layout roles; W2 establishes layout and structured extraction; W3 establishes handwritten OCR and location extraction; W6 establishes when to choose Document Intelligence or Content Understanding
* Reflection: A single OCR engine is insufficient; field association, correction semantics, and model grounding are independent concerns

##### Wave 2: Deeper

* Focus and questions: Determine custom-model capabilities, confidence behavior, and Content Understanding annotation handling
* Evidence: W4 establishes custom neural field types and labeled-model behavior; W5 establishes field confidence and human-review guidance; W7 establishes layout-aware extraction and annotation associations
* Reflection: Custom neural is the better primary lane for known templates, while Content Understanding is better for variable layouts and semantic annotation handling

##### Wave 3: Contrarian

* Focus and questions: Challenge whether a generative or custom-model-only design is adequate
* Evidence: Microsoft guidance recommends specialized Document Intelligence for standardized documents and warns that generative approaches require preprocessing and custom governance; accuracy varies with visual structure and training data
* Reflection: Geometry-only and LLM-only approaches are weaker primary choices. A hybrid remains the most supportable design

##### Synthesis and Re-entry

| Material or claim | Evidence | Disposition | Rationale | User-facing effect |
|-------------------|----------|-------------|-----------|---------------------|
| Document Intelligence is the baseline | W1, W2, W3 | Accepted | It covers OCR, layout, field grounding, and custom field extraction | Primary architecture |
| Custom neural model fits stable applications | W4, W5 | Accepted | Labeled key-value extraction is designed for structured fields | Baseline field extraction |
| Content Understanding handles annotations and variation | W6, W7 | Accepted | It supports layout-aware, multimodal, and annotation-associated extraction | Semantic fallback lane |
| Generative model alone is sufficient | W6 | Rejected | It requires custom OCR preprocessing, grounding, and governance | Not the primary lane |
| One confidence score defines correctness | W5 | Rejected | It is a transcription or field probability, not association correctness | Composite review signals required |

* Another complete three-wave cycle needed: No
* Trigger or stop basis: Scope is covered and remaining gaps depend on unavailable representative evidence and deployment decisions rather than additional public-source research
* Readiness or revalidation effect: Not ready for planning until approved samples, field schema, data boundary, region, and acceptance thresholds are available

### Evidence Log

* Helpers: None

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|----|------------------|--------------------|-----------------------|------|------------|-------|
| C1 | The workshop defines handwritten overflow, arrows, corrections, reading order, crossed-out text, and human review as the core use case | docs/getting-started/partner-workshop-setup.md | not applicable | read | High | Evidence boundary requires synthetic or approved evidence and forbids copying applicant data |
| C2 | Tracking files must remain under .copilot-tracking/research and generated research uses the primary-artifact skeleton | .github/instructions/hve-core/copilot-tracking.instructions.md; .github/skills/rpi/rpi-research/templates/research.md | not applicable | read | High | Applied to artifact location and structure |
| W1 | Azure Document Intelligence provides Read and Layout OCR models and custom neural, template, and composed models | [What Is Azure Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview?view=doc-intel-4.0.0) | 2026-11-30; v4.0 GA 2024-11-30 | external research | High | Official overview |
| W2 | Layout extracts text, tables, selection marks, document structure, paragraphs, lines, words, and locations | [Document layout analysis](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout?view=doc-intel-4.0.0) | 2026-11-30; v4.0 GA 2024-11-30 | external research | High | Official layout documentation |
| W3 | Read OCR extracts printed and handwritten text and reports paragraphs, lines, words, locations, and languages | [Read model OCR data extraction](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/read?view=doc-intel-4.0.0) | 2026-11-30; v4.0 GA 2024-11-30 | external research | High | Official Read model documentation |
| W4 | Custom neural models combine layout and language features for labeled fields and support key-value pairs, selection marks, tables, signatures, regions, and overlaps | [Custom neural document model](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-neural?view=doc-intel-4.0.0) | 2026-11-30; v4.0 GA 2024-11-30 | external research | High | Official custom model documentation |
| W5 | Confidence scores indicate field and word certainty, and critical workflows should incorporate human review | [Interpret and improve model accuracy and confidence scores](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence?view=doc-intel-4.0.0) | 2026-11-30 | external research | High | Composite acceptance thresholds remain unresolved |
| W6 | Document Intelligence is recommended for labeled highly structured applications; Content Understanding is recommended for variable layouts or unstructured documents | [Choose the right Azure AI tool for document processing](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/choosing-right-ai-tool) | 2026-11-30 | external research | High | Page states that preview API details vary and managed services fit this use case |
| W7 | Content Understanding supports layout-aware extraction of handwritten and printed text and associates annotations such as strikethrough, underline, and highlight | [Azure Content Understanding document overview](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/document/overview) | 2026-11-30 | external research | High | Strong semantic fallback option |

#### Contradictions and Conflicts

* None among official sources. The sources agree on the broad split: deterministic Document Intelligence custom extraction suits stable forms, while Content Understanding suits variable or complex document semantics.

### Artifact Self-Check

* [ ] The user-facing sections explain the result, scope, findings, alternatives, decisions, risks, readiness, and next action without requiring the Research Record
* [ ] Every question is answered or names the smallest missing evidence
* [ ] Findings keep their explanation, supporting detail, evidence state, confidence basis, and counter-evidence together
* [ ] Every codebase finding has a C# ID and workspace-relative path; every external finding has a W# ID, source title, URL, retrieval date, and version
* [ ] Every executed cycle records Wider, Deeper, and Contrarian waves in order and an evidence-based re-entry decision
* [ ] Method, posture, evidence root, constraints, extensions, participation, caller direction, helpers, and prior knowledge are complete
* [ ] Convergence selects and justifies one recommendation
* [ ] Decision groups, participation mode, provenance, blockers, and readiness are complete
* [ ] Research disposition, Planning Readiness, blockers, continuation owner, gates, next action, further research, and residual uncertainty are complete
* [ ] No speculative service claim is presented as implementation fact, no secrets were recorded, and the evidence boundary was preserved
* Checked sections: Executive Summary, What You May Not Know, Findings, Recommendation and Alternatives, Scope and Questions, Decisions and Feedback, Risks and Open Questions, Planning Readiness and Next Step, Research Record, Evidence Log
* Missing or limited sections: Real-document accuracy, field-level schema, production region and data controls, and confidence thresholds
