<!-- markdownlint-disable-file -->
# AutoOps OCR Architecture Notes: Publication Assumptions

## Review status and authority

* Date: 2026-11-30
* Session: handwritten-form-ocr
* Status: Draft for human solution review; not approved for implementation or publication
* Scope: Publication assumptions and integration boundaries only; no publication-readiness assessment

The use case is whole-form handwritten application extraction, including overflow,
continuation arrows, reading order, strikeouts, and intended corrections. AutoOps
provides the application and OCR Processing Service. These notes extend, rather
than replace, the existing logical architecture; its diagrams remain unchanged.

Confirmed source artifacts:

* Session: copilot-tracking/handwritten-form-ocr-session-context.md
* Provisional requirements: copilot-tracking/handwritten-form-ocr-research.md, decisions D1-D6
* Implementation plan: .copilot-tracking/plans/2026-11-30/whole-form-handwritten-application-extraction-plan.md
* Experience draft: .copilot-tracking/dt/handwritten-form-ocr/journey-notes.md, J1-J6
* Architecture baseline: .copilot-tracking/architecture/to-be-architecture.md

The user confirmed these artifacts and authorized this output path during intake.
The session file itself still says output roots are pending; this authorization
applies only to .copilot-tracking/details/handwritten-form-ocr-architecture-notes.md.
The user confirmed D1-D6 as provisional requirements because no separate approved
requirements artifact was identified. Plan FR/NFR identifiers are traceability
references, not evidence of requirement approval.

The session's evidence location remains unspecified. Reference only approved
evidence at its governed location; do not copy forms, images, personal information,
or extracted customer text into this repository. No document processing, account
configuration, infrastructure change, or external publication is authorized.

## Requirements boundary for solution review

* D1: Cover entire pages and margins, not fixed boxes alone.
* D2: Support Thai and English handwriting, including mixed text; suitability is unmeasured.
* D3: Keep processing local/on premises; evaluation evidence is not yet approved.
* D4: A person reviews every extracted field. Confidence must not authorize automatic acceptance. Expose unmatched text and full pages to reveal OCR omissions.
* D5: No vendor has been selected.
* D6: Billing-only connectivity may be considered, subject to approval. This is not network approval or permission to send document data externally.

D1-D6 are reported user decisions in the confirmed research, not newly observed
research or approval of the contracts proposed below. The experience draft is
assumed future behavior, not a validated user workflow.

## Provisional Marketplace model

For discussion only, retain Azure Application with a Managed Application plan as
the preferred Marketplace candidate over publisher-hosted SaaS. Its rationale is
customer-controlled deployment, not a claim that on-premises processing qualifies.
Microsoft's offer guide describes Azure Application plans as deploying Azure
resources [M1]. A Managed Application is therefore not an on-premises deployment
mechanism and is incompatible with the current local-only processing boundary if
used to host OCR in Azure.

The candidate is blocked, not selected or validated. Under unchanged D3, retain
the local AutoOps architecture and leave its Marketplace route unresolved. Do not
move processing to Azure to fit the offer. Publisher-hosted SaaS is not the
working model because a hosted extraction service would conflict with D3.
Reconsider either route only after explicit business and data-boundary decisions.
No separate cloud control plane or billing integration is assumed.

If an Azure processing boundary were later authorized, the candidate Managed
Application would provision the customer-side AutoOps application/API, OCR runtime,
and approved storage, identity, and networking dependencies in customer Azure
infrastructure. These are proposed responsibilities, not a deployment design or
confirmed component selection. Neither public discovery nor the offer hosts the
Microsoft 365 companion or grants it access to customer data [M1-M2].

## Product boundaries

* AutoOps core: The AutoOps team owns the application and OCR Processing Service. Intake, extraction evidence, field association, ambiguity flags, all-field review, and retrieval of reviewed outcomes remain core responsibilities. Models, persistence, protocols, and hosting details are unresolved.
* Business actors and data: The baseline identifies DropPoint as uploader and owner of original forms and TSA review outcomes, TSA as reviewer, and Operation as retriever of reviewed outcomes. These roles are not verified identity groups. Ownership of extracted OCR results and any handoff outside AutoOps remain undecided.
* Potential Microsoft 365 agent: An optional companion could present approved generic guidance and a link to the local AutoOps review workspace. It would not perform OCR, ingest forms, expose field values, resolve ambiguity, or confirm reviews in chat. The core workflow must work without it.
* Future agent integration: A read-only status lookup may be considered only after a specific metadata classification, connectivity path, and cloud-sharing approval. Even status, document identifiers, links, and prompts may reveal sensitive information. No customer-data API access is currently approved.

A declarative agent with a narrow API action is a potential experience, not a
selected agent type. Microsoft distinguishes the application/runtime from the
separately distributed agent/plugin and its API integration [M2-M3]. No private
network reachability, public endpoint, proxy, connector, or tenant capability is
assumed. If the cloud companion cannot respect D3, omit the integration; do not
weaken the local boundary.

## Proposed API, identity, permission, and data contracts

All contracts below are solution-review assumptions, not implemented APIs or
approved permissions. API names, schema versions, scopes, and identity providers
remain to be agreed. No credentials or representative payloads are recorded here.

### Core API and data

* Intake accepts an authorized local document reference and returns a correlation/job reference with explicit processing state. It must distinguish incomplete or failed processing from complete extraction and expose missing/unreadable pages (J1-J2; P01-T02, P02-T01).
* Extraction responses retain page inventory, source span identifiers, original text, page/region provenance when available, OCR confidence, candidate field associations, competing candidates, reading order, and strikeout/continuation/ambiguity status. Missing geometry or confidence is explicit, never fabricated (J3-J5; FR-002, FR-003, FR-006, FR-007).
* Review remains a separate authenticated human operation. Retain extracted versus reviewed values, actor, time, reason, and review state. Confirmed, corrected, blank, and unresolved are proposed states; final meanings and completion criteria need domain approval. Failed, incomplete, or unresolved work cannot appear fully reviewed (J3-J6; P04).
* Proposed mutation contract includes expected revision and request identity to detect stale reviews and duplicate submissions. Exact concurrency and retry rules require API-owner agreement. No export or downstream submission contract is approved.
* Document content, review values, and provenance remain within approved local infrastructure. Storage owner, classification, retention, deletion, backup, and audit access are unresolved; these notes do not select a database or a retention period.

### Caller identity and permissions

* Authenticate core callers and authorize each document/action server-side. Map the authenticated customer/tenant and user to local business permissions; do not trust a client-supplied tenant or document ID as authorization.
* Proposed least-privilege separation: DropPoint intake, TSA assigned-document review, Operation retrieval of reviewed outcomes, and distinct administration. Domain and security owners must confirm these rights; baseline actor labels alone grant nothing.
* Separate background OCR service identity from interactive review identity. Processing rights must not grant human sign-off or unrestricted cross-customer access. Deployment isolation and document-level authorization both require evidence.
* If an agent API action is later approved, prefer user-delegated access limited to the approved read-only contract. Microsoft documents Entra SSO and OAuth authorization-code options for declarative-agent API actions [M3]; exact flow, registrations, scopes, consent, issuer/audience checks, token lifetime, and tenant/user mapping are not selected. Do not infer OBO or application-permission support from another surface.
* A future backend must validate tokens and customer/document authorization independently of agent instructions or installation. Unauthenticated, unauthorized, unavailable, or unverifiable requests return explicit safe errors, not data or success-shaped empty results. No anonymous data API or application-wide access is proposed.
* Microsoft Graph permissions are not requested. Agent availability, customer application rights, software entitlement, and Microsoft licensing are distinct. No purchase-to-access or license-assignment model is approved.

### Companion API and data boundary

The present companion assumption has no customer-data API: generic guidance and
an authorized local-workspace entry point only. A link must not contain document
content, access tokens, or signed download URLs. Opening it requires core sign-in
and authorization; no local document is copied into Microsoft 365.

If a status API is approved later, engineering must define a versioned OpenAPI
contract and customer endpoint discovery/configuration, restrict responses to an
explicitly approved metadata allowlist, and exclude images, extracted text,
reviewed values, and source regions. The customer/tenant mapping must be validated
server-side. Do not expose raw OCR endpoints or enable review writes through the
agent. Connectivity, response/log residency, and prompt disclosure remain blockers
even for metadata. This proposed API is not a commitment to build a public endpoint.

## Alignment with the implementation plan

* P01 (FR-001-FR-003; NFR-002-NFR-003): Establish approved evidence and versioned field/provenance contracts. Add the local-only, mixed-language, all-field-review constraints to the next human-owned plan revision. Evidence authorization and field catalog remain blockers.
* P02 (FR-004-FR-005): Preserve local processing. The plan proposes Azure service paths and custom neural extraction; D3 and the research's unverified Thai custom-model support prevent treating those as approved. No engine is selected by these notes.
* P03 (FR-002, FR-006-FR-007): Keep field association and correction interpretation separate from transcription. Preserve alternatives and route unresolved intent to TSA. The plan's hosted Content Understanding fallback conflicts with D3; do not implement it without a revised decision.
* P04 (FR-008-FR-009; NFR-001-NFR-004): Require every field to be reviewed and include page/margin completeness and unmatched-text inspection. The plan's P04-T01 automatic acceptance and P04-T02 straight-through metrics conflict with D4. Record the conflict for revision, not a silent relaxation of D4.

These notes link to the confirmed plan by its source path above. The plan and
baseline architecture were not edited; approval and reconciliation remain with
their owners. The optional agent introduces no new implementation phase or
dependency on publication for local OCR delivery.

## Constraints, unresolved decisions, and owners

Owner roles below are proposed accountable roles; named individuals and acceptance
of ownership have not been confirmed.

* A1, open: Local-only processing versus a candidate Azure Managed Application. Business owner and solution architect must either retain local-only and revisit the publication route or explicitly approve a changed boundary. Current constraint prevails; no cloud deployment is authorized.
* A2, unresolved conflict: Plan P02/P03 hosted paths, model suitability, and P04 automatic acceptance versus D2-D4. Plan owner, OCR lead, and domain SME must reconcile requirements and plan before implementation. Existing plan readiness is Partial, not approval.
* A3, open: Approved evidence system, form catalog, processing classification, residency, retention/deletion, and extracted-result ownership. DropPoint/data owner and privacy/security owners must identify governed locations and responsibilities. No evidence access is authorized here.
* A4, conditional: Billing-only egress and local model provisioning. Customer network/platform owner must define approved destinations and allowed telemetry; D6 is not approval. No document or field content may be added to billing traffic.
* A5, proposed: Optional generic-guidance companion, with no customer-data API. Product owner, UX lead, and Microsoft 365 tenant/security owners must confirm useful scope, metadata restrictions, and whether any cloud interaction is acceptable. Disable data integration until approved.
* A6, open: Core identity provider, role mapping, tenant isolation, endpoint discovery, reachability, and exact delegated API authentication. AutoOps API lead and customer identity/network owners must agree contracts. No remote connectivity or cross-tenant access is assumed.
* A7, open: Final-value authority, review permissions, ambiguous-case escalation, completion rules, and measurable quality/workload targets. Domain SME, TSA process owner, and UX lead must validate J1-J6. Confidence alone never substitutes for all-field review.
* A8, deferred: Exact Marketplace and companion distribution eligibility, supported target experience, licenses, and operating responsibilities. Publishing lead and Microsoft 365 administrator own verification in the Partner Workshop Publishing Follow-Up. Current account-specific facts are unknown.

## Deferred publishing handoff

Continue in the Partner Workshop Publishing Follow-Up:
docs/getting-started/partner-workshop-publishing.md.

The publishing lead receives these boundaries, A1-A8, and the linked plan as
inputs, not a publication approval. Detailed publication planning, offer
validation, pricing, monetization, Partner Center configuration, package
preparation, certification, and rollout are deferred in full. No shared
monetization plan, rate card, package, submission checklist, or rollout plan is
created in this exercise. Resolve architecture conflicts before claiming a
compatible publication route; account-specific verification belongs to authorized
administrators during follow-up.

## Public reference evidence

Retrieved 2026-11-30. These references support only the limited distinctions
above, not offer eligibility, account readiness, local OCR feasibility, or
permission to publish. Public guidance was reviewed without sharing customer
data or repository contents externally.

* M1: Microsoft Learn, [Publishing guide by offer type](https://learn.microsoft.com/en-us/partner-center/marketplace-offers/publisher-guide-by-offer-type). Azure Application plans deploy Azure resources; SaaS is cloud-based subscription software. A local runtime alone does not establish either offer's eligibility.
* M2: Microsoft Learn, [Ways to extend Microsoft 365 Copilot](https://learn.microsoft.com/microsoft-365/copilot/extensibility/overview). Application hosting and separately distributed agent/plugin capabilities retain distinct responsibilities; supported experiences vary.
* M3: Microsoft Learn, [Configure authentication for MCP and API plugins in agents](https://learn.microsoft.com/microsoft-365/copilot/extensibility/plugin-authentication). Declarative-agent API actions use an OpenAPI-described API; their authentication configuration is surface-specific.

## Human review

> [!CAUTION]
> AI-assisted architecture assumptions require qualified human review. These
> notes do not establish security, privacy, legal, Marketplace eligibility, or
> implementation approval.

- [ ] Reviewed and validated by a qualified human reviewer
- [ ] Business/domain owner has reconciled provisional requirements with the implementation plan
- [ ] Architecture and security owners have approved product and data boundaries

## Next steps

Human solution reviewers should review A1-A7 and the plan conflicts first. The
publishing lead should carry A8 and all detailed publication work to the Partner
Workshop Publishing Follow-Up. No implementation or publishing action follows
automatically from saving these notes.
