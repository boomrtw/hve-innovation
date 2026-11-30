<!-- markdownlint-disable-file -->
# Task Research: Whole-form handwritten application extraction

| Field | Value |
|---|---|
| Date | 2026-11-30 |
| Researcher / agent | rpi-research |
| Output mode | analysis |
| Review status | Draft for human review |

## Executive Summary

The requirement is whole-form interpretation, not OCR of predefined boxes alone. Analyze every relevant page, including margins, then separately determine what was written, which field it belongs to, and which corrected value is intended. Public documentation establishes useful OCR, geometry, field extraction, and annotation capabilities; it does not establish reliable handling of this application's arbitrary arrows and corrections.

Public capability research has completed three cycles. Confirmed requirements are mixed Thai-English handwriting, local/on-premises processing, and human review of every extracted field. Billing-only connectivity may be considered subject to approval. No vendor is selected and no customer documents were processed. Actual feasibility and accuracy remain unverified; approved evaluation evidence and measurable quality/workload targets remain unresolved.

The user subsequently confirmed Thai and English, including mixed text. Targeted revalidation found explicit handwriting support in Azure Read v4.0 and Content Understanding, but the custom neural handwriting table does not list Thai. Do not assume support transfers between these services/models. Mixed-language recognition is documented, but mixed Thai-English correction/field accuracy still requires approved evaluation (F6).

Under the subsequent local-only constraint, hosted Content Understanding is no longer an eligible proposed path. Document Intelligence v4.0 Read containers are a conditional local candidate, not a proven solution: connected operation requires Azure billing traffic. Fully disconnected entitlement and exact-image language behavior need confirmation. PaddleOCR has a local Thai model, but reviewed documentation does not establish Thai handwriting/arrow accuracy (F7).

## What You May Not Know

* A word can be transcribed correctly yet assigned to the wrong field (F1, F5).
* Azure's overlapping-field support means shared labeled words, not automatic understanding of overflow arrows (F2).
* Handwriting language support differs by provider and version. Current Azure v4.0 documentation includes Thai; Google's Enterprise OCR table marks Thai handwriting unsupported; Textract documents English-only handwriting (F3).
* Annotation-aware extraction exists: Content Understanding documents strikethrough associations. That is not proof of correctly choosing the replacement value (F4).
* Whole-page submission can still omit data because of page limits, poor scans, or recognition failures (F1).
* Running a model on premises does not necessarily mean it can operate without internet connectivity (F7).

## Findings

### F1: Whole-page coverage and text recognition are necessary, not sufficient

**Answer and implication:** Q1 is supported by the user's requirement: fixed field crops alone can exclude margin notes. Whole-page recognition should retain page identifiers, word regions, text spans, and the original image in an approved evidence system so later interpretation can use spatial relationships. Account for all pages and preserve unmatched text rather than silently dropping it. This is a research-derived capability criterion, not a selected implementation.

**Evidence and confidence:** Supported by user direction and C1; W3 and W7 document text/layout extraction, page selection, and input constraints. High confidence in the documented capabilities; no measured recall. Azure Read handwriting-style confidence concerns style classification, not field correctness. Its Office-text path does not read embedded images, and the free tier processes only two PDF/TIFF pages. Supplying a form therefore does not prove every mark was found.

### F2: Structured extraction helps, but overlap is not continuation reasoning

**Answer and implication:** Q2 is answered at capability level: Azure custom neural extraction combines layout and language for labeled fields across varied layouts. It is a candidate, not evidence of arbitrary annotation handling. A margin note near two fields needs more than nearest-box assignment; arrows, label context, and ambiguity must be evaluated.

**Evidence and confidence:** W4, v4.0/API 2024-11-30, explicitly defines overlapping fields as shared tokens. Region labeling and an example of the expected overlap are required; each token can belong to at most two fields, and table overlap cannot span rows. The same source constrains value labeling to consecutive reading order or a region without other fields, and says values split across pages are unsupported. High confidence in these limits; unknown suitability for the user's actual layouts. Cross-page table support does not override the split-value limitation.

### F3: Confirm handwriting languages before narrowing tools

**Answer and implication:** Q2 is conditional on language. W5's v4.0 Read handwritten-text table lists English, Chinese Simplified, French, German, Italian, Japanese, Korean, Portuguese, Spanish, Russian, Thai, and Arabic; its v3.1 table is narrower. W1's Enterprise OCR table marks Thai handwriting No. W6 documents Textract handwriting as English-only. Printed-language lists and automatic language detection cannot substitute for handwriting support.

**Evidence and confidence:** High confidence in these retrieved, version-specific published statements (W1, W5, W6); no comparative accuracy measured. The user confirmed Thai and English, including mixed text (D2). Azure Read support alone does not establish every downstream model's language support or product suitability.

### F4: Visual annotation support is promising but does not settle intent

**Answer and implication:** Q3 remains partly unresolved. W10 documents Content Understanding annotation associations including strikethrough, underline, and highlight, plus structured field extraction and optional grounding/confidence. This makes it a concrete alternative worth evaluating, rather than assuming no service recognizes annotations. However, associating a strikeout with text does not establish which replacement belongs to which field, and the reviewed sources do not demonstrate the user's arbitrary arrow cases.

**Evidence and confidence:** W9-W10 support documented capabilities and limitations, not customer performance. W9 warns extraction depends on field naming/descriptions, may omit values it cannot ground, and can return document content even when that content is incorrect. The overview's broad multilingual wording is not treated as a precise handwriting support matrix. High confidence in documented claims; intended correction accuracy unknown. Preserve alternatives and unresolved states; do not convert ambiguous notes into invented values.

### F5: Evaluate final field values, not just OCR text or confidence

**Answer and implication:** Q4 has a proposed evidence framework, not agreed targets. W8 separates transcription confidence from field-level confidence; W9 distinguishes word errors from entity errors. Neither a high word score nor a low word error rate establishes correct field assignment or intended final values. Thresholds require representative labeled evaluation; no default score or accuracy promise is justified.

**Proposed measures (research synthesis):**

| Dimension | What to measure against approved ground truth |
|---|---|
| Coverage | All required pages processed; recall of annotated handwriting regions, including margins; separately count completely missed regions |
| Transcription | Character/word error rates by handwriting language and scan condition |
| Association | Correct field assignment for labeled note/value associations, including overflow and arrows |
| Final value | Exact match of intended field values under agreed normalization; separately report strikeout/replacement cases |
| Safe automation | Incorrect accepted fields divided by automatically accepted fields; review rate and ambiguous-case routing recall |
| Traceability | Whether each accepted value links to its supporting page and region; unsupported outputs counted separately |

Use distinct training and held-out evaluation material, varied writers, form versions, languages, poor scans, margin notes, arrow crossings, blanks, and multiple corrections. Keep genuinely ambiguous cases labeled for review rather than forcing ground truth. Synthetic examples can exercise behavior but cannot prove production accuracy. These are proposed criteria with moderate confidence in relevance; sample size, targets, and review policy remain user decisions. No evaluation dataset was created.

### F6: Thai-English narrows the viable documented paths

**Answer and implication:** User-confirmed D2 makes Thai handwriting mandatory. W5 lists Thai and English for Read v4.0, and W12 lists both for Content Understanding OCR handwriting. W5 also documents mixed-language text lines with automatic language handling; forcing a single language may produce incomplete output. These are supported candidates for investigation, not selected products or performance guarantees.

**Counter-evidence and confidence:** W11's custom neural handwritten-text table, scoped to v3.1/v4.0, omits Thai even though its printed table includes Thai. This differs from Read's list; it may reflect a model-specific limit or documentation lag, which this research cannot resolve. Treat custom neural Thai handwriting as not established by the reviewed contract until the provider confirms support for the intended API/model. W12 supports simultaneous multilingual processing but does not provide a benchmark for mixed Thai-English handwriting, arrows, or replacements. High confidence in published lists and guidance; end-to-end suitability unverified. W1/W6 make Google Enterprise OCR and Textract poor documented matches for this confirmed requirement, without ruling out other products or future versions.

### F7: Local OCR is available, but local does not imply disconnected or proven Thai handwriting

**Answer and implication:** D3 excludes hosted processing. W13 explicitly offers Document Intelligence v4.0 Read/Layout containers; together with W5, this makes Read v4.0 a conditional local Thai-English recognition candidate. This is an inference across version-scoped documentation, not verified behavior of a pinned image. Its text output still does not resolve arrows, corrections, or final field intent (F1-F5).

**Network constraint:** Connected containers require an Azure resource and billing connectivity; W13 states they do not send analyzed images/text to Microsoft. This is not a guarantee about application logging or adjacent integrations. D6 allows consideration of billing-only traffic, not deployment approval. W17-W18 document disconnected operation with approval, commitment pricing, provisioning, and an expiring license. Mixed version scopes and a generic Read row do not establish approval for the exact Read v4.0 image; obtain explicit confirmation before treating that path as eligible. Do not substitute older Azure Vision Read 3.2 language support for Document Intelligence v4.0.

**Alternatives and confidence:** PaddleOCR provides a Thai-specific PP-OCRv5 model and local inference (W14-W15), but its default-model handwriting claim does not establish Thai-model handwriting performance, mixed-script recognition, or field association. It remains an exploratory baseline, not a validated solution. Tesseract's official FAQ warns it is designed for print and performs poorly on handwriting (W16); do not select it as the handwriting solution based on Thai print support. High confidence in published deployment statements, moderate confidence in conditional candidate fit, no measured accuracy. Hardware, packaging/model licenses, model provisioning, approved local evidence, and review targets remain unassessed. No dependency/model installation authorized or performed.

## Recommendation and Alternatives

The latest D3 local-only constraint supersedes earlier cloud-candidate eligibility. Hosted products below remain comparison evidence only; F7 assesses the local candidates.

No vendor or implementation is selected in this analysis. The supported direction is to assess whole-page recognition and field-intent interpretation as separate capabilities, preserving provenance and human review for ambiguity.

| Candidate direction | Why retain it | Main unresolved trade-off |
|---|---|---|
| Whole-page OCR plus spatial/label association | Strong visibility into text, page geometry, and unmatched notes (W3, W7) | Proximity/reading order alone may misassign arrows or corrections |
| Custom structured extraction | Labeled fields across form variations (W4) | Representative labels required; continuity and overlap constraints matter |
| Annotation-aware, LLM-powered document extraction | Strikethrough associations, field schemas, grounding (W9-W10) | Semantic correctness, supported language/version, and missing/incorrect values need evaluation |
| Human-assisted extraction | Explicit path for ambiguous or low-quality forms | Review workload and acceptable automation error not agreed |

Reject fixed-box-only OCR as the sole coverage strategy because it contradicts D1. Reject guaranteed automatic correction handling and vendor ranking because evidence is insufficient, not because the candidate services are proven incapable.

After D2-D3 confirmation: retain Document Intelligence v4.0 Read containers conditionally if billing connectivity is permitted; local PaddleOCR Thai recognition is exploratory only. Do not select hosted Content Understanding under local-only processing. Do not assume custom neural supports Thai handwriting (W11). Google Enterprise OCR and Textract do not meet the documented Thai handwriting requirement in the reviewed sources. This is capability filtering, not a vendor selection.

## Scope and Questions

* Goal: Establish what is needed to find handwriting anywhere on application forms and extract the intended data into the correct fields.
* Audience and use: Workshop participants and technical decision makers evaluating feasibility; no production approval implied.
* In scope: Entire pages and margins, handwriting, overflow, continuation arrows, strikeouts, field association, source traceability, and ambiguity handling. Public product documentation and the tagged workshop scenario are allowed evidence.
* Out of scope: Source changes, implementation, requirements authoring, training, service calls with documents, deployment, procurement, and copying customer forms or personal information into the repository.
* Decision and evidence criteria: Distinguish documented recognition support from demonstrated semantic accuracy; identify language and layout limits, provenance, and smallest missing evidence.
* Requested output: Evidence-backed analysis and alternatives. Analysis prepares planning only if material constraints are known; no vendor selection requested.

| ID | Question | Source | Status |
|---|---|---|---|
| Q1 | Does the use case require whole-page detection rather than fixed field crops? | User clarification | Answered: F1 |
| Q2 | Which documented capabilities support handwriting, geometry, and field extraction? | Inferred feasibility question | Answered conditionally: F1-F4, F6-F7; language and local deployment constraints recorded |
| Q3 | What remains uncertain for arrows, overflow, strikeouts, and intended reading order? | Tagged scenario | Evidence gap characterized: F2, F4; actual accuracy unknown |
| Q4 | What evidence and acceptance measures would establish correct extraction? | Inferred readiness question | Proposed framework: F5; targets and evidence access unresolved |

## Decisions and Feedback

| Group | Decision or feedback item | Status | Owner | Rationale or input needed | Evidence | Impact of answer |
|---|---|---|---|---|---|---|
| D1 | Detect handwriting anywhere on the entire application, not only in field boxes | Confirmed | User | Explicit clarification in this conversation | User statement, 2026-11-30 | Governs candidate evaluation |
| D2 | Thai and English handwriting, including mixed text | Confirmed | User | Explicit answer after capability synthesis | User answer, 2026-11-30; F3 | Revalidate downstream Thai support and mixed-text evidence; no accuracy implied |
| D3 | Local/on-premises processing only; approved evaluation evidence still unspecified | Processing boundary confirmed; evidence authorization unresolved | User | Explicit answer: Local/on-premises processing only; no installation or document processing authorized | User answer, 2026-11-30; F5 | Cloud-only paths excluded; revalidate local candidates before planning |
| D4 | Every extracted field is reviewed by a person; measurable quality/workload targets still needed | Review policy confirmed; targets unresolved | User | Explicit answer; no universal confidence threshold establishes final-value correctness | User answer, 2026-11-30; F5 | No automatic acceptance; evaluate reviewer-visible omissions, corrections, and workload before suitability claims |
| D5 | Vendor selection | Not requested; deferred | User | Analysis retains alternatives rather than selecting a winner | F1-F5 | No procurement or deployment decision made |
| D6 | Billing-only connectivity may be considered, subject to approval | Confirmed conditional direction; not approval | User | Explicit answer; form images/text remain local under D3 | User answer, 2026-11-30; F7 | Retains connected v4.0 Read container as a conditional candidate; no network/service execution authorized |

### D6: Local runtime connectivity

Resolved direction: Billing-only connectivity may be considered, subject to approval. This does not authorize creating resources, installing containers, or sending network traffic from a deployed service.

### D4: Acceptance policy

Confirmed: Every extracted field is reviewed by a person. No automatic acceptance is requested. Review must also expose unmatched handwriting and source regions so entirely missed notes are not hidden by a field-only display.

Deferred question: Which measurable extraction-quality and review-workload targets should a later evaluation use?

* Define targets with domain owners when approved evidence is available.
* Retain a qualitative capability study only; no production suitability conclusion.

### D3: Approved evaluation evidence

Deferred question: What evidence may a later local evaluation process?

* Synthetic forms only, explicitly approved for local evaluation; limited production validity.
* Authorized representative forms retained in an approved local environment; stronger validity, governance required.
* No evaluation yet; retain the current public-documentation analysis.

No evidence processing is authorized by these options or this research. This remains a separate future authorization checkpoint, not a request to upload customer forms.

## Risks and Open Questions

| Priority | Type | Risk, question, or research item | Impact | Smallest action or evidence needed | Owner |
|---|---|---|---|---|---|
| High | Evidence gap | No approved representative forms or labels supplied | Cannot validate actual accuracy | Approved synthetic or appropriately controlled representative evidence | User |
| High | Approval gate | Billing-only egress considered but not yet approved; quality/workload targets unknown | Candidate remains conditional | Organizational approval and D4 targets before evaluation/deployment | User |
| High | Evidence gap | Custom neural handwriting table omits required Thai | Cannot infer support from Read | Provider confirmation for exact API/model or avoid this candidate | User/provider |

## Planning Readiness and Next Step

| Field | Record |
|---|---|
| Research disposition | executed; public capability analysis complete for current cycle; local application suitability unresolved |
| Decision participation | user-owned; standalone invocation |
| Planning Readiness | Not ready for a tool-specific or deployment plan; billing approval, evidence authorization, and evaluation targets unresolved; all-field human review confirmed |
| Research depth and helpers | Three complete Wider, Deeper, Contrarian cycles; no helpers |
| Blockers | Billing-only egress still requires approval; approved local evidence and quality/workload targets unknown; exact local Thai handwriting suitability unverified |
| Output mode and planning support | analysis; prepares planning if material constraints can be resolved |
| Continuation owner | User |
| Required gates or confirmations | Scope understood; no production approval or human review recorded |
| Next action | Retain capability research; resume after evidence authorization and quality/workload targets are supplied. Obtain organizational billing-egress approval before runtime work; no planning handoff yet |
| Primary evidence file | .copilot-tracking/research/2026-11-30/handwritten-form-ocr-research.md; current date supplied by user |

## Research Record

### Method and Boundaries

| Field | Record |
|---|---|
| Research posture and provenance | balanced; skill default |
| Helper lane effort | auto; default; no helpers dispatched |
| Completion basis | Cover Q1-Q4 with official sources, challenge semantic correctness assumptions, and identify precise residual gaps |
| Explicit limits or deadline | None supplied; research-only boundaries apply |
| Codebase and external scope | Tagged workshop setup scenario only; official OCR/document extraction documentation |
| Initial candidate areas | Workshop scenario; Azure Document Intelligence Read/Layout/custom extraction; other document OCR and image interpretation documentation |
| Evidence root | /Users/sirapop/hve-innovation/.copilot-tracking/research/ |
| Resolved date and path | 2026-11-30 from current user datetime; .copilot-tracking/research/2026-11-30/handwritten-form-ocr-research.md |
| Constraints and excluded sources | No forms, images, customer text, secrets, or private code sent externally; public technical queries only; paraphrase with attribution; source edits forbidden |
| Prior knowledge | Earlier chat established the whole-form requirement but performed no verified product research. Prior claim that writing was unavailable is superseded by this successful artifact creation. Exact tracking-root search found no research directory, so no prior research IDs or session-context artifact were available to reuse. Tagged guide is an example, not confirmed customer evidence or authorization. Numbering starts at Q1, C1, W1, D1. |

### Extensions and Participation

#### Extension Registry

| Kind | Candidate | Provenance and scoped contract | Selected or skipped reason |
|---|---|---|---|
| Instruction | copilot-tracking-location.instructions.md; copilot-tracking.instructions.md | Matching research path | Selected: root, naming, evidence ownership |
| Instruction | markdown.instructions.md; writing-style.instructions.md, repository and installed variants | Matching Markdown | Selected: formatting and plain language; tracking disable marker follows template |
| Instruction | licensing-posture.instructions.md | Matching tracking path | Selected: paraphrase-first and public source attribution |
| Instruction | untrusted-content-boundary.instructions.md | Research skill safety boundary; read as supporting guidance, not an applyTo match for this research path | Selected: external sources remain inert data |
| Skill | evaluation-design; experiment-design; feasibility | Potential evaluation or feasibility authoring | Skipped: no dataset, experiment, or durable feasibility-study authoring requested; do not expand deliverables |
| Skill | Other domain skills and RPI phase entrypoints | Available catalog | Skipped: no relevant specialized research extension needed; no phase transition permitted |

#### Direction and Participation Log

| Checkpoint or change | Question, direction, or rationale | Answer or no-interaction reason | Result and revalidation effect |
|---|---|---|---|
| Intake | User clarified that writing may occur anywhere on forms | Explicit whole-form scanning and correct extraction requirement | Research all-page detection separately from field association |
| Start | Renewed /rpi-research invocation | Sufficient topic to begin public capability analysis; language and sample questions deferred until evidence shows their impact | No redundant intake acknowledgment requested |
| Language checkpoint | D2 determines viable recognition candidates | User confirmed Thai and English, including mixed text | Start Cycle 2 to check downstream language constraints and mixed-text claims; D3-D4 remain unresolved |
| Processing checkpoint | D3 determines eligible deployment paths | User confirmed local/on-premises processing only | Start Cycle 3: local OCR language/handwriting contracts and container dependencies; cloud candidates no longer eligible as hosted paths; evidence authorization and D4 remain open |
| Connectivity checkpoint | D6 distinguishes connected local processing from disconnected runtime | Billing-only connectivity may be considered, subject to approval | Retain connected Read v4.0 as conditional; no service execution authorized; disconnected investigation deferred unless policy changes |
| Review checkpoint | D4 determines whether automatic acceptance is in scope | Every extracted field is reviewed by a person | No automatic acceptance; quality, omissions, source traceability, and reviewer workload still require approved evaluation |

### Research Cycle Log

#### Cycle 3 opening state

* Active posture: balanced. New binding direction: local/on-premises processing only; retain mixed Thai-English handwriting and whole-form coverage requirements.
* Prior-knowledge gate: Cycles 1-2 establish cloud capabilities, not an eligible local solution. Do not infer offline support from container availability or printed Thai support.
* Wider: inspect official local OCR and container alternatives. Deeper: verify exact Thai handwriting/model and network-dependency contracts. Contrarian: test whether local deployment proves handwriting/field-intent accuracy or fully disconnected operation.
* No software installation, model download, service startup, document processing, or customer-data access authorized. Public documentation only.

##### Wave 1: Wider

* Official-source scan found Azure on-premises containers, PaddleOCR PP-OCRv5 multilingual local inference documentation, and Tesseract documentation as alternatives to hosted processing. PaddleOCR lists a Thai-specific model, but this alone does not establish Thai handwriting support.
* Reflection: Local processing and completely disconnected operation are different constraints. Check the exact container generation and model before transferring cloud support; local general OCR remains only a candidate pending handwriting evidence.

##### Wave 2: Deeper

* Document Intelligence installation documentation explicitly lists v4.0/API 2024-11-30 Read and Layout containers. This is a stronger local candidate than assuming Azure Vision Read 3.2 shares v4.0's Thai contract. Connected containers require Azure billing connectivity and stop serving queries when billing connectivity remains unavailable.
* PaddleOCR's multilingual documentation lists th_PP-OCRv5_mobile_rec and local CPU/GPU inference. Its default PP-OCRv5 handwriting statement concerns a different language/model scope, not demonstrated Thai handwriting. Tesseract's own FAQ warns it is designed for printed text and performs poorly on handwriting.
* Reflection: Retain Document Intelligence v4.0 Read as a conditional local candidate, with exact-image Thai validation and connectivity policy unresolved. Retain PaddleOCR only as an exploratory local baseline; do not use unrelated handwriting claims or generic accuracy tables as Thai-form evidence.

##### Wave 3: Contrarian

* Challenge: A local container is automatically offline, or a Thai OCR model plus a generic handwriting statement establishes this use case.
* W13 requires billing connectivity for connected containers. W17 requires approval/commitment for disconnected use. W18's generic Read commitment row and version-specific introductory content do not unambiguously establish disconnected Read v4.0 entitlement. Do not promise an air-gapped Read v4.0 solution from these inconsistent scopes. W14-W15 do not establish mixed Thai handwriting accuracy; W16 explicitly cautions against handwriting suitability.
* Reflection: Keep local recognition eligibility conditional and separate from field-intent performance. No blanket claim that local Thai handwriting is impossible is justified. An exact-image/entitlement confirmation and user network policy are more decision-relevant than repeated general OCR searches.

##### Synthesis and Re-entry

* Accepted F7; D3 local-only is binding. Earlier hosted candidates are comparison evidence, not current recommendations. Added D6 because billing-only connectivity and disconnected operation materially differ.
* Rejected: assuming cloud/container feature parity, equating printed Thai with handwritten Thai, or applying generic model benchmarks to this form task.
* Deferred: exact local model choice, disconnected entitlement, approved evidence, and acceptance targets. No software or models downloaded, no services executed.
* Stop/re-entry: Complete cycle. Re-enter after D6 if a specific eligible version/entitlement remains answerable, or after approved local evidence and targets enable a bounded evaluation question. Documentation cannot establish customer accuracy.

#### Cycle 1

* Active posture, controls, and limits: balanced; no vendor mandate; no sensitive evidence; no implementation.

##### Wave 1: Wider

* Focus and questions: Q1-Q2; distinguish page OCR from structured extraction across Azure, Google Cloud, and AWS.
* Evidence: Microsoft documentation search describes Read word polygons, confidence, and handwritten-style spans, with separate Layout and custom extraction capabilities. W1 lists Google's page OCR and a separate Custom Extractor; W2 distinguishes AWS text detection from relationship analysis. Google's language table explicitly marks Thai handwriting unsupported in Enterprise Document OCR despite printed Thai support.
* Reflection: Recognizing words and associating them with fields are separate capabilities across providers. Do not equate a bounding polygon or handwriting-style score with correct field intent. Prioritize full Azure Read/custom-neural contracts, language support, and the meaning of overlapping fields. Language support is a potentially decisive intake question, not an assumed Thai-language requirement.

##### Wave 2: Deeper

* Focus and questions: Q2-Q3; verify output contracts, language versions, and custom model limitations.
* Evidence: W3 Read documentation returns recognized words, polygons, confidence, and handwritten-style spans. W4 custom neural documentation defines overlapping fields as shared labeled tokens, not arrow-linked continuation, and constrains contiguous value labeling and cross-page values. W5 v4 handwritten-language table includes Thai and Arabic, unlike its v3.1 table. W6 Textract set quotas explicitly limits handwritten recognition to English. W7 documents Google OCR layout and configurable page selection.
* Reflection: Full-page input is necessary but does not prove full recall or correct association. Preserve images as well as recognized text in an approved evidence system because arrows and strikeouts are visual signals. Do not claim Azure lacks Thai handwriting using older version knowledge. Challenge the assumption that overlap support solves arbitrary overflow; examine confidence and image-aware extraction limits before synthesizing.

##### Wave 3: Contrarian

* Challenge: Whole-page OCR is sufficient; overlap support handles arrows; confidence proves correctness; visual interpretation is either universally unsupported or automatically reliable.
* Counter-evidence: W8 separates OCR and field confidence and requires representative variation; W4 constrains overlap/continuity. W9 describes grounded-extraction omissions and incorrect-source risks, and separates word errors from entity errors. W10 positively documents strikethrough annotations, refuting a blanket absence-of-support claim without proving final-value intent.
* Reflection: Retain annotation-aware extraction as a credible alternative, not a proven winner. Avoid blanket statements about vision-model confidence: some document services explicitly provide field grounding/confidence. Still require held-out final-value/association evaluation and an ambiguous state. Do not treat high scores, broad multilingual marketing, or training minimums as benchmarks. No helpers used.

##### Synthesis and Re-entry

* Accepted: F1 whole-page coverage requirement; F2 structured extraction with constraints; F3 version-specific handwriting support; F4 annotation-aware alternative; F5 layered evaluation and review criteria.
* Rejected: Fixed-box-only coverage; equating overlapping fields with arrow interpretation; inferring production accuracy from documentation or scores.
* Deferred: Vendor choice, actual accuracy, sample quantity/targets, permitted processing, and language-specific downstream suitability pending D2-D4.
* Stop/re-entry rationale: Public documentation sufficiently establishes the capability distinction and limitations for this analysis. Further generic OCR searches are unlikely to settle customer-specific intent. No second cycle is warranted under the unchanged brief. Re-enter with a complete cycle when confirmed languages, approved representative evidence, or a named candidate/version creates an answerable suitability question. Do not access sensitive evidence without permission.

#### Cycle 2

* Active direction: Thai and English handwriting, including mixed text, confirmed by user. Revalidate candidate language fit without uploading forms or selecting a vendor.

##### Wave 1: Wider

* Revisit W1, W5, W6 against confirmed D2: Azure Read v4.0 lists both languages; Google Enterprise OCR and Textract do not document the required Thai handwriting support.
* Reflection: Narrow the documented recognition baseline to Azure Read v4.0 among these compared OCR engines, without asserting that alternative models outside this research are incapable. Downstream extraction language support needs separate verification.

##### Wave 2: Deeper

* Evidence: W11 custom neural handwriting list omits Thai while its printed list includes Thai. W12 Content Understanding handwriting list includes Thai and English and describes multilingual processing. W5 documents mixed-language lines and warns against forcing a language unnecessarily.
* Reflection: Read support cannot establish custom neural support. Preserve this model-specific gap rather than reconciling by assumption. Content Understanding remains a concrete language-supported candidate, but the published list is not an end-to-end benchmark.

##### Wave 3: Contrarian

* Challenge: Listing Thai and English independently proves mixed handwriting and correction accuracy; a shared underlying OCR engine implies identical downstream support.
* Evidence review: W5 supports mixed-language lines at a general recognition level, while W11 has a narrower custom handwriting table. W12 provides no mixed Thai-English annotation benchmark. W8-W9 require evaluating transcription and field/entity correctness separately.
* Reflection: Retain the positive mixed-language capability claim with explicit scope. Reject guaranteed mixed-field intent and inferred downstream support; authorized representative evidence remains the smallest useful next evidence, not additional generic language-list searches.

##### Synthesis and Re-entry

* Accepted F6 and confirmed D2. Capability-filter Google Enterprise OCR and Textract for lack of documented required Thai handwriting support; preserve Azure Read v4.0 and Content Understanding as candidates.
* Defer custom neural suitability until exact-model Thai support is confirmed; defer end-to-end correctness until evaluation.
* Stop/re-entry: D3-D4 require user direction, not public web evidence. Further cycles should follow an authorized evidence boundary, a named model clarification, or measurable evaluation questions. No implementation/vendor decision made.

### Evidence Log

* Helpers: None. All source gathering and verification occur in this context.

| ID | Claim or finding | Source or location | Retrieved and version | Tool | Confidence | Notes |
|---|---|---|---|---|---|---|
| C1 | Workshop example includes overflow, arrows, strikeouts, and human review; protects customer evidence | docs/getting-started/partner-workshop-setup.md `Prepare The Workshop Workspace` | Not applicable | view | High for example contents | Not a production requirement or customer evidence source; read in prior turn |
| W1 | Enterprise OCR and Custom Extractor are distinct; language table distinguishes print and handwriting | [Google Document AI processor list](https://docs.cloud.google.com/document-ai/docs/processors-list) | 2026-11-30; retrieved processor catalog, OCR v2.1 listed | web_fetch | High for documented support | Thai handwriting marked No for Enterprise OCR; no accuracy benchmark inferred |
| W2 | Text detection and document relationship analysis are distinct operations | [Identifying your Amazon Textract Core use case](https://docs.aws.amazon.com/textract/latest/dg/how-it-works.html) | 2026-11-30; current guide | web_fetch | High for operation categories | Does not establish arrow or correction interpretation |
| W3 | Read returns words, lines, polygons, confidence, handwriting-style spans; page selection and input limits apply | [Document Intelligence read model](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/read?view=doc-intel-4.0.0) | 2026-11-30; v4.0 | microsoft_docs_fetch; bounded source read | High for documented contract | Image/PDF case; Office embedded images unsupported; F0 processes first two pages |
| W4 | Neural models extract fields across layouts but overlap and continuity have specific constraints | [Document Intelligence custom neural model](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/train/custom-neural?view=doc-intel-4.0.0) | 2026-11-30; v4.0, API 2024-11-30 | microsoft_docs_fetch | High for stated constraints | Overlap labels share tokens; at most two fields per token; cross-page values unsupported; cross-page tables distinct |
| W5 | v4.0 Read handwriting table includes Thai and Arabic; older v3.1 table differs | [Language support: document analysis](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/language-support/ocr?view=doc-intel-4.0.0) | 2026-11-30; Read handwritten text, v4.0 moniker | microsoft_docs_fetch; bounded table read | High for published table | Language detection is not recognition support; no actual accuracy measured |
| W6 | AWS documents handwritten recognition as English-only | [Set quotas in Amazon Textract Core](https://docs.aws.amazon.com/textract/latest/dg/limits-document.html) | 2026-11-30; current guide | web_fetch | High for published restriction | Printed language breadth is not handwriting breadth |
| W7 | Enterprise OCR detects layout and handwriting; page range and quality options exist | [Enterprise Document OCR](https://docs.cloud.google.com/document-ai/docs/enterprise-document-ocr) | 2026-11-30; v2.0/v2.1 capabilities listed | web_fetch | High for documented features | General capability only, not arrow or correction accuracy |
| W8 | Word/field confidence are distinct; representative variations and human review matter | [Interpret and improve accuracy and confidence scores](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept/accuracy-confidence?view=doc-intel-4.0.0) | 2026-11-30; v4.0/API 2024-11-30 notes | microsoft_docs_search; microsoft_docs_fetch | High for documented guidance | Custom neural/generative models do not provide training accuracy scores; no example threshold adopted |
| W9 | Grounding does not establish source truth; missing fields and differing word/entity errors matter | [Content Understanding transparency note](https://learn.microsoft.com/en-us/azure/foundry/responsible-ai/content-understanding/transparency-note) | 2026-11-30; current note, Document limitations/evaluation | microsoft_docs_search; microsoft_docs_fetch; bounded source search | High for documented caveats | Notes can lag overview; use model/version-specific verification rather than resolving by assumption |
| W10 | Document analysis includes strikethrough annotation associations and optional field grounding/confidence | [Content Understanding document solutions](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/document/overview) | 2026-11-30; current overview | microsoft_docs_fetch | High for published capabilities | No arbitrary arrow benchmark; agentic mode separately marked 2026-06-01-preview and not required/selected |
| W11 | Custom neural v3.1/v4.0 handwritten-text table omits Thai, although printed-text table includes it | [Language support: custom models](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/language-support/custom?view=doc-intel-4.0.0) | 2026-11-30; custom neural v3.1/v4.0 moniker | microsoft_docs_fetch | High for table contents | Do not infer support from Read; model-specific limit versus documentation lag unresolved |
| W12 | Content Understanding handwritten OCR lists Thai/English and supports multilingual processing | [Content Understanding language and region support](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/language-region-support) | 2026-11-30; current handwritten OCR table | microsoft_docs_fetch | High for published support | Not a mixed-text or annotation accuracy benchmark; processing location differs from data-at-rest region |
| W13 | v4.0 Read/Layout run locally; connected containers require billing connectivity and do not send analyzed images/text to Microsoft | [Install and run containers](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/containers/install-run?view=doc-intel-4.0.0) | 2026-11-30; v4.0/API 2024-11-30 plus older monikers | microsoft_docs_fetch; bounded search | High for published deployment contract | Exact-image Thai validation not performed; application integrations still require separate assessment |
| W14 | Thai-specific PP-OCRv5 recognition model and general OCR pipeline documented | [PP-OCRv5 multilingual recognition](https://www.paddleocr.ai/main/en/version3.x/algorithm/PP-OCRv5/PP-OCRv5_multi_languages.html) | 2026-11-30; PP-OCRv5 multilingual | web_fetch | High for model listing | Generic dataset accuracy is not Thai handwriting or final-field accuracy |
| W15 | Text recognition supports local inference; default PP-OCRv5 model has handwriting claim with different language scope | [Text recognition module](https://www.paddleocr.ai/main/en/version3.x/module_usage/text_recognition.html) | 2026-11-30; PP-OCRv5 rows, page also lists newer models | web_fetch | High for model-specific statements | No transfer of default model claims to Thai-specific model; no hardware benchmark reproduced |
| W16 | Tesseract is designed for print and is not a strong handwriting fit | [Tesseract FAQ: handwriting](https://tesseract-ocr.github.io/tessdoc/FAQ.html#can-i-use-tesseract-for-handwriting-recognition) | 2026-11-30; FAQ for Tesseract 4+ | web_fetch; targeted continuation | High for maintainer caution | Does not prove all custom training impossible |
| W17 | Disconnected containers require approval, commitment plan, and license provisioning | [Disconnected environments](https://learn.microsoft.com/en-us/azure/ai-services/containers/disconnected-containers) | 2026-11-30; general container guide | microsoft_docs_fetch | High for access process | No exact-image entitlement assumed |
| W18 | Document Intelligence disconnected workflow includes Read commitment row, version-scoped content, and expiring license | [Document Intelligence disconnected containers](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/containers/disconnected?view=doc-intel-4.0.0) | 2026-11-30; mixed v3/v4 moniker content | microsoft_docs_fetch | High for process; exact Read v4.0 eligibility unresolved | Introductory version text mentions v4 Layout; generic rows do not settle Read v4 entitlement |

#### Contradictions and Conflicts

* Apparent language conflict: Broad multilingual descriptions do not override exact handwriting tables. Azure Read's v4.0 and v3.1 lists differ (W5); retain version scope. Google Enterprise OCR print support for Thai is not handwriting support (W1).
* Annotation support versus correct intent: W10 supports detecting annotation associations; it does not contradict the unverified status of correct replacement/field assignment (F4).
* Grounding statements: W9 describes grounding as intrinsic, while W10 makes field source/confidence output opt-in. Treat grounding behavior and returned provenance as distinct; require explicit version/configuration verification. Do not assume every returned field includes provenance.
* Downstream language mismatch: W5 Read handwriting includes Thai; W11 custom neural handwriting omits it. This remains a scope-specific documentation mismatch, not permission to assume Thai support in custom neural.
* Disconnected scope: W13 confirms connected v4.0 Read availability. W18 mixes version-specific introductory content with generic Read licensing rows. Preserve the uncertainty and obtain exact-image entitlement confirmation rather than treating every version as offline-supported.

### Artifact Self-Check

* Reader-first sections complete; F1-F7 explain evidence, practical implications, confidence, and unresolved limits together.
* Q1-Q4 map to findings; C1 and W1-W18 have stable provenance, retrieval dates, and version caveats.
* Three cycles completed in required order with separate reflections and explicit re-entry criteria; no helper execution implied.
* Analysis mode preserves alternatives; D2, local-processing D3, conditional billing-connectivity D6, and all-field human-review D4 are recorded. Billing approval, evidence authorization, and quality/workload targets prevent a planning handoff. Remaining authorization/target decisions are explicitly deferred, not inferred.
* Only this research artifact changed; no customer data uploaded, source edits, service executions, dependency changes, or tests. Documentation-only evidence requires no code tests.
* Human review of this research has not occurred. Final bounded persistence read confirms the recorded findings and decision state; no code tests apply to this evidence-only update.
