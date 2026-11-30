<!-- markdownlint-disable-file -->

# UX Artifact: Handwritten Application OCR Review

## Artifact Context

* Project: trade-finance-application
* Subject: Handwritten Application OCR Review
* Mode: sketch-structure
* Status: partial
* Sources: `.copilot-tracking/outcomes/capability.yaml`; user-provided application form and UI screenshot summarized in conversation context

## Observed

* The capability definition requires associating Trade Finance Application values with fields even when values are above or below labels or connected by arrows, excluding crossed-out text, and flagging ambiguous associations or uncertain cross-out status for human review. Source: `.copilot-tracking/outcomes/capability.yaml`.
* The user asked for an OCR results UI based on the supplied application form and a screenshot. The screenshot is described in the supplied conversation context as using a purple navigation/header, grouped documents, and a cross-document verification table.
* The supplied application is a scanned one-page documentary-credit form. The conversation context identifies visible handwritten and printed fields, but an approved field inventory has not been established.

## Reported

* The requested post-review route is from TSA to an Operation user. Source: user request in conversation context; the capability definition does not define this downstream workflow.

## Assumed

* A single review surface should place the selected application and its OCR field results in the same context so a reviewer can compare each value with its source mark. This is plausible for checking non-adjacent, arrow-linked, or crossed-out text; validate with TSA and Operation users.
* Ambiguous values should be visually distinct from values ready for confirmation. The capability requires human review for ambiguity, but does not define presentation, thresholds, or review actions; validate with the workflow owner.
* The screenshot's purple header and grouped-document treatment can guide the visual hierarchy, while its cross-document comparison pattern may not apply to a single-form OCR review.

## Unresolved

* Which role uses this surface: TSA, Operation, or both, and what are their respective review and confirmation permissions?
* Does this screen include TSA's post-review submission to Operation, or is that route handled elsewhere? The submission action, recipient, and resulting state are not defined.
* Should the screenshot's previous/current/confirmed comparison columns appear for a single application, and what do those values mean in this use case?
* Which fields, source-location details, confidence/ambiguity criteria, correction actions, and review outcomes are approved?
* How should reviewers inspect ambiguous field associations and uncertain crossed-out text, and what action records their resolution?

## Surface Scope

| Surface                 | Intended user outcome                                             | Entry context                         | Source boundary                                                                 |
|-------------------------|-------------------------------------------------------------------|---------------------------------------|---------------------------------------------------------------------------------|
| OCR application review | Inspect extracted field values and identify cases needing review | A Trade Finance Application is ready  | Covers OCR result review structure; excludes downstream approval and processing |

## Surface Composition

| Surface                 | Region              | Order                            | Content purpose                                    | Control or content element                                 | Visible label or affordance                  | Applies in state        | Basis and source                                                                 |
|-------------------------|---------------------|----------------------------------|----------------------------------------------------|------------------------------------------------------------|-----------------------------------------------|-------------------------|---------------------------------------------------------------------------------|
| OCR application review | Banner and navigation | First, before review content     | Preserve the reference product's workflow context | Purple header and navigation                              | Existing product labels; exact labels unknown | All                     | Observed: user-provided screenshot summary in conversation context               |
| OCR application review | Main                | After banner; before field review | Identify the active application                   | Selected application and grouped-document context          | Application name or document group; TBD        | Application loaded      | Observed: screenshot summary; assumed applicability to this OCR review           |
| OCR application review | Main                | Before or alongside field results | Let reviewer compare marks with the source document | Application page preview, including field labels, arrows, and cross-outs | Document preview; exact controls TBD            | Application loaded      | Assumed: needed to inspect associations required by capability.yaml              |
| OCR application review | Main                | After or alongside document preview | Present each field with its associated OCR value   | Field/value rows with a distinct ambiguous-review indicator | Field and extracted value; indicator TBD        | Results available       | Observed: extraction and ambiguity requirements in capability.yaml               |
| OCR application review | Main                | With the relevant field/value     | Avoid treating crossed-out text as the extracted value | Selected non-crossed-out value; uncertain cross-out flagged for review | Exact status labels TBD                        | Results available       | Observed: cross-out exclusion and uncertain-status requirements in capability.yaml |
| OCR application review | Main                | After field review, if applicable | Preserve visual continuity with the reference      | Previous/current/confirmed comparison, only if applicable   | Column labels from reference; use TBD            | Unresolved              | Observed: screenshot summary; applicability to this single-form flow unresolved  |

## Interaction States

| Surface                 | State                    | Entry condition                                      | Available controls                         | Information conveyed                               | Exit condition                         | Basis and source                                                                 |
|-------------------------|--------------------------|------------------------------------------------------|--------------------------------------------|----------------------------------------------------|----------------------------------------|---------------------------------------------------------------------------------|
| OCR application review | Results available       | OCR has produced field/value associations           | Review affordances are not yet specified   | Values are associated with fields                 | Reviewer begins or leaves review       | Observed: capability.yaml requires field/value association; controls unresolved |
| OCR application review | Ambiguous item flagged  | Association is ambiguous or cross-out status unclear | Human-review action is not yet specified   | This value must not be treated as settled          | Reviewer resolves or routes the item   | Observed: human-review requirement in capability.yaml                           |
| OCR application review | Crossed-out text excluded | Text is identified as crossed out                   | No extraction action is specified          | Crossed-out text is not the selected field value   | Reviewer continues                    | Observed: exclusion requirement in capability.yaml                              |
| OCR application review | Review complete          | All required review decisions are resolved          | Confirmation/submission action is TBD       | Completion and recipient are not defined           | Workflow transition is defined         | Reported: TSA-to-Operation route; transition details unresolved                 |

## State Transitions

| Surface                 | From state             | User action or event                    | To state                 | Surface change or feedback                             | Unresolved behavior                                      | Basis and source                                                    |
|-------------------------|------------------------|-----------------------------------------|--------------------------|--------------------------------------------------------|----------------------------------------------------------|--------------------------------------------------------------------|
| OCR application review | Results available      | Reviewer selects an ambiguous field     | Ambiguous item flagged   | The selected field is identified for human review     | Selection behavior and evidence shown are TBD           | Assumed: capability requires review; interaction is unspecified    |
| OCR application review | Ambiguous item flagged | Reviewer resolves or escalates the item | Review outcome recorded  | Resolved value or escalation status is shown           | Resolution options, audit record, and owner are TBD      | Assumed: needed to complete human review; validate with workflow owner |
| OCR application review | Review complete        | TSA submits post-review application     | Operation review         | Recipient and submission status are shown, if in scope | Permission, payload, status, and return path are TBD     | Reported: user requested TSA-to-Operation routing                   |

## Existing Design Intent References

| Surface                 | Existing record or intent identifier | Relationship to this structure                                      |
|-------------------------|--------------------------------------|---------------------------------------------------------------------|
| OCR application review | None supplied                        | Screenshot provides visual reference only; no Design Intent Record was supplied |

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
