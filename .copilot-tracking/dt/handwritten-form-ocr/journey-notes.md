<!-- markdownlint-disable-file -->
# Journey Notes: Whole-form Review

## Artifact Context

* Project: handwritten-form-ocr
* Subject: Reviewing data across the whole form
* Evidence type: proposed future-state journey and decision rationale
* Date: 2026-11-30
* Status: assumed; source requirements are reported; pending decisions are open question
* Source S1: [handwritten-form-ocr-research.md](../../../copilot-tracking%20/handwritten-form-ocr-research.md), dated 2026-11-30, F1-F7 and D1-D6
* Source S2: [User research synthesis](user-research.md), dated 2026-11-30, R1-R5, A1-A3 and Q1-Q5
* Review status: draft; not an observed current-state journey or implementation approval

All steps, pain points, and decisions below are dated 2026-11-30. This is the design date, not a user-observation date.

## Observed

There is no evidence of an actual workflow walkthrough or usability testing. Users' thoughts, emotions, task durations, and workarounds remain unknown.

## Reported

* Cover every page and margin, support Thai-English text, and process locally/on premises (S1 D1-D3).
* A person reviews every field and must see unmatched text. Confidence does not trigger automatic acceptance (S1 D4, F5).
* Approved evaluation evidence, quality/workload targets, and vendor selection are still absent (S1 D3-D5).

## Assumed

* Showing a full-page image beside the field list and holding ambiguous work are proposed interactions, not validated user behavior (S2 A1-A3).
* Checking page and margin completeness before closing work may reduce omissions. Effectiveness and workload still need measurement (S1 F1, F5).

## Unresolved

* Step ownership and escalation routes remain unconfirmed (S2 Q1).
* Approved document sources and reviewer permissions have not been defined (S2 Q2).
* Completion criteria, export, history retention, and workload targets require agreement with the process owner (S2 Q3).
* Billing-egress scope and model performance in the actual environment remain unvalidated (S1 D6, F7).

## Experience Flow

Every row is a proposed flow (assumed), based on reported requirements identified in the Source column. It does not describe an existing system.

| Step | Proposed user action | Proposed system response | Exit condition | Recovery | Source |
|---|---|---|---|---|---|
| J1 Open work | Select a document through an authorized reference | Check permissions and show the page count in the local environment | Document source and access are approved | Stop and explain denied access; do not request an upload into the repository | S1 D3; S2 Q2 |
| J2 Check completeness | Compare expected pages with full-page images and margins | Show unreadable/missing pages and failed processing states | Required pages are complete and readable | Request another approved copy or hold the work; do not present partial results as complete | S1 F1, F5 |
| J3 Review each field | Select a field and compare it with the source image | Show extracted values with page/region references when available; distinguish fields with no extraction result | A person confirms, corrects, marks blank, or holds an unclear value | Explicitly show an unavailable source region and open the full page; do not invent coordinates | S1 D4, F1-F5 |
| J4 Interpret intent | Examine arrows, strikeouts, and replacement text | Preserve alternatives and distinguish extracted values from human-reviewed values | A person can explain the conclusion or records that it remains unresolved | Hold and escalate to an authorized role through a route still to be defined | S1 F2, F4; S2 A3 |
| J5 Check omissions | Inspect every page and margin, including text not associated with fields | Show full pages alongside unmatched text; allow adding text missed by OCR | A person checks completeness and addresses outstanding items | Return to J3/J4; an empty unmatched list does not establish complete OCR coverage | S1 D1, D4, F1, F5 |
| J6 Summarize review | Revisit all fields and outstanding items | Distinguish fully reviewed work from held work; do not close automatically | No fields/pages/regions remain pending under criteria still to be confirmed | Return to pending items; export destination and final approval criteria remain open question | S1 D4; S2 Q1, Q3 |

## Pain Points And Opportunities

No pain points have been observed with actual users. These are risks inferred from limitations in S1 (evidence type: design risk; status: assumed).

| ID | Pain point to test | Potential consequence | Proposed response | Source |
|---|---|---|---|---|
| PP1 | Cropped views hide margin text | An entire region is missed without detection | Provide full-page review and a page inventory | S1 F1; J2, J5 |
| PP2 | Words are transcribed correctly but arrows/replacements are misinterpreted | Data is confirmed against the wrong field | Show context and preserve unresolved states | S1 F2, F4; J3-J4 |
| PP3 | High confidence replaces source checking | Incorrect values are accepted | Require human review of every field; no automatic acceptance | S1 D4, F5; J3 |
| PP4 | Repeated switching between images and values | Workload may increase rather than decrease | Test side-by-side images and measure baselines before setting targets | S2 A1, Q3; J3 |

## Decisions And Rationale

| ID | Decision or proposal | Evidence type | Status | Source | Confirmation/next validation |
|---|---|---|---|---|---|
| UX1 | Cover entire pages; do not use fixed crops as the only view | recorded scope constraint | reported | S1 D1 | User, as recorded in S1 |
| UX2 | A person reviews every field; no automatic acceptance | recorded review policy | reported | S1 D4 | User, as recorded in S1 |
| UX3 | No hosted processing; billing-only connectivity awaits approval | recorded processing boundary | reported | S1 D3, D6 | Network approver remains unconfirmed |
| UX4 | Use side-by-side images and distinguish extracted values from reviewed values | interaction proposal | assumed | S2 A1; J3-J4 | Test with reviewers |
| UX5 | Distinguish unreviewed, confirmed, corrected, blank, and unresolved | state proposal | assumed | S2 A2-A3 | Agree on meanings with the process owner |
| UX6 | Inspect images even without unmatched items to discover content OCR missed | interaction proposal | assumed | S1 F1, F5; J5 | Evaluate omissions and workload |
| UX7 | Completion criteria and escalation routes for ambiguous cases | pending decision | open question | S2 Q1, Q3 | Process owner |

## Handoff Boundaries

* See the [annotated wireframe](wireframes/review-workspace.md) for the J2-J6 concept. No functional screen exists yet.
* Do not treat UX4-UX6 as validated requirements before stakeholder review.
* This artifact selects no vendor, sets no accuracy threshold, authorizes no deployment, and processes no documents.
* This document adds no production behavior or telemetry emitter. No measurement results or user-data collection are claimed.
* Keyboard, zoom, and state-communication constraints need assessment when a prototype exists. No accessibility conformance conclusion has been reached.

## Human Review

> [!CAUTION]
> **Disclaimer:** This agent is an assistive coaching tool only. It does not conduct user research, observe stakeholders, or speak for the people whose problems you are designing for, and it does not replace primary research, direct stakeholder contact, design review, or product and strategy decision authority. Personas, problem statements, journey maps, empathy maps, concept tests, and other Design Thinking artifacts produced with this tool are scaffolding for your own research and synthesis — not substitutes for real stakeholder voice or observed behavior. Validate all AI-generated assumptions, personas, themes, and insights against actual stakeholders before treating any Design Thinking artifact as a basis for product, design, or strategy commitments. Outputs from this tool do not constitute validated research findings or design approval.

- [ ] Reviewed and validated by a qualified human reviewer
