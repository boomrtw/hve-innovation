# SME Context Pack: Handwritten Application Form Extraction

**Session:** `handwritten-form-ocr`  
**Status:** Draft for SME review  
**Prepared:** 2026-11-30  
**Source context:** [`handwritten-form-ocr-session-context.md`](../../../copilot-tracking/handwritten-form-ocr-session-context.md)  
**Research:** [`whole-form-handwritten-application-extraction-research.md`](./whole-form-handwritten-application-extraction-research.md)

## Purpose

Give the SME a shared starting point to validate the business context before
Product Management, Design, or Technical roles develop requirements or a
solution. This is a workshop context pack, not an approved business
specification or production decision.

## Use case

Interpret handwritten application forms when an applicant writes beyond a
field's available space, adds continuation text nearby with arrows, or crosses
out an entry and writes a correction. The workflow must associate text with the
right field, preserve reading order, distinguish a correction from the final
intended value, and send ambiguous cases for human review.

## Business context

| Topic | Current understanding | Evidence status |
|---|---|---|
| Problem | Handwritten overflow, arrows, and corrections can make field values and reading order ambiguous. | Scenario statement; validate with the business owner |
| Affected users | Applicants completing forms and staff reviewing or processing them are plausible affected groups. | To confirm; roles and impact are not documented |
| Business impact | Incorrect field association or correction interpretation could cause downstream errors and additional review. | Risk identified in research; actual impact and baseline are unknown |
| Desired outcome | Extract intended field values with traceable evidence and route uncertain cases to a person. | Workshop scenario; acceptance criteria need SME confirmation |
| Scope | Whole-form interpretation, including handwriting, overflow, arrows, crossed-out text, and ambiguity. | Scenario and research scope |

## Known rules and constraints

1. Preserve the original recognized text and its page location before deciding
   whether it is an intended value, continuation, crossed-out text, or
   ambiguous.
2. Do not silently merge crossed-out text into a final value.
3. Treat field association and OCR transcription as separate decisions.
4. Route ambiguous or low-confidence associations to human review; thresholds
   are not yet defined.
5. Do not place application forms, images, personal information, or extracted
   customer text in this repository. Use only approved evidence locations.
6. Do not treat the research architecture recommendation as a confirmed
   business, service, or deployment decision.

## Facts, assumptions, and unknowns

### Supported by the available scenario and research

- The target form entries may overflow their fields and use arrows to indicate
  continuation.
- Applicants may cross out text and write corrections.
- The desired interpretation must preserve reading order, field association,
  and ambiguity for human review.
- No approved representative application forms or labeled sample corpus are
  currently recorded in the session context.

### Assumptions to validate

- Staff currently inspect at least some forms manually.
- A wrong extracted value could affect a downstream application decision or
  workflow.
- Human review is available for uncertain cases.

### SME questions

1. Which application process and form types are in scope? Are templates stable
   or do they vary by version, region, or language?
2. Who completes the forms, who reviews them, and who owns the final decision?
3. What happens today when handwriting overflows a field, uses an arrow, or
   corrects an earlier entry?
4. What are the consequences and costs of a misread, a wrong field assignment,
   or a delayed review? What baseline evidence exists?
5. Which fields are critical, and what rules determine the authoritative final
   value when entries conflict?
6. Which cases must always be reviewed by a person? Who can resolve them, and
   what turnaround time is acceptable?
7. What languages, handwriting styles, scan/photo conditions, and accessibility
   needs must be supported?
8. Can the team provide synthetic or public sample forms for the workshop? For
   production, where is approved evidence held, and what classification,
   retention, and access rules apply?
9. What measurable outcomes would demonstrate value (for example, reduced
   review time, fewer corrections, or improved completeness), and what are the
   baseline and target values?

## Decisions needed before downstream planning

- Confirm the business owner, target users, in-scope form family, and critical
  fields.
- Confirm the approved evidence location and evidence boundary. Production
  evidence must remain in its governed source system; do not copy it here.
- Agree on error impact, mandatory human-review cases, and measurable success
  criteria.
- Confirm the approved output roots in the session context before generating
  additional production artifacts.

## SME handoff

Ask the SME to answer the questions above, identify supporting evidence by
source name and approved location, and mark each response as observed,
reported, assumed, or undecided. Update this pack only with validated context;
keep unsupported items explicitly unknown. Once reviewed, pass the validated
context and approved evidence location to `/rpi-research` for evidence-grounded
research and then to Project Management for requirements drafting.
