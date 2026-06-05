|  |
| --- |
| **PROJECT PROPOSAL VCM Token Delivery and Protection Platform**  **ST UNITED**  **hoang@stunited.vn**  **0905610229** |

| **Field** | **Content** |
| --- | --- |
| Client | VCM |
| Prepared by | ST UNITED |
| Date | May 18, 2026 |
| Status | Proposal for Review |
| Commercial basis | 5 core project members x 3 months = 15 man-months; unit rate USD 2,400/man-month; development estimate USD 36,000. |

|  |
| --- |
| **Confidentiality Notice** This document is prepared for VCM review. The proposal consolidates the existing VCM technical concept into a delivery-oriented structure, adds project execution planning, and provides a preliminary commercial estimate based on assumptions confirmed by the client. |

**Table of Contents**

**VCM TOKEN DELIVERY & PROTECTION PROPOSAL**

|  |
| --- |
|  |

| **No.** | **Section** | **Coverage** |
| --- | --- | --- |
| 01 | Executive Summary | Business objective, solution positioning, and delivery approach. |
| 02 | Scope and Requirement Mapping | How VCM requirements are translated into technical and operational controls. |
| 03 | Solution Architecture | Cloud control plane, local control node, mobile/operator app, headset playback, and streaming flow. |
| 04 | Protection Mechanisms | Authorization, reservation/commitment, offline boundedness, DRM, anti-fraud, audit and reconciliation. |
| 05 | Technology Stack | Recommended technologies for application, services, data, payments, security, cryptography, and DevOps. |
| 06 | Project Communication | VCM and ST UNITED roles, delivery governance, and working cadence. |
| 07 | Timeline | Three-month implementation plan and key deliverables. |
| 08 | Team and Cost Estimate | 5-person team, 15 man-months, and preliminary development estimate. |
| 09 | Assumptions, Risks, and Handover | Prerequisites, risk controls, deliverables, training, support, and next steps. |

**1. Executive Summary**

**VCM TOKEN DELIVERY AND PROTECTION PLATFORM**

|  |
| --- |
|  |

VCM requires a commercially reliable and security-oriented token delivery system that can control token purchase, entitlement, reservation, session authorization, content decryption, offline usage, anti-fraud detection, and financial reconciliation in one coherent operating model. **ST UNITED proposes a multi-layered solution that protects both commercial tokens and licensed content while still supporting controlled offline operations at physical locations.**

|  |
| --- |
| **Proposal Positioning** The proposed platform combines online authoritative token control, bounded offline entitlement packs, session-scoped DRM grants, append-only token ledgers, anti-fraud signals, and operational reconciliation. The implementation is planned as a focused three-month delivery with five core project members. |

| **Solution Pillar** | **Description** | **Business Value** |
| --- | --- | --- |
| Token Entitlement Control | Centralized token purchase, balance, reservation, commitment, refund/compensation, and immutable ledger records. | Prevents overselling, avoids duplicate consumption, and creates a trusted financial source of truth. |
| Dual-Mode Operation | Online authoritative operation with signed, expiring offline entitlement packs for bounded offline usage. | Allows locations to keep operating during temporary connectivity issues without allowing unlimited abuse. |
| Content Protection | Segmented encrypted content, session grants, working keys, hardware/device binding, and in-memory-only decryption. | Protects high-value licensed content at the playback layer and reduces leakage risk. |
| Fraud and Integrity Controls | Hard authorization gates, device registry, suspension, offline expiry, telemetry signals, fraud scoring, and reconciliation. | Detects abnormal behavior and supports enforcement, investigation, and operational escalation. |
| Audit-First Accounting | Append-only ledger, idempotent commands, reconciliation jobs, dispute evidence, and exportable financial records. | Improves accountability for token consumption, refunds, chargebacks, and operator actions. |

| **Confirmed Commercial Baseline** | **Value** |
| --- | --- |
| Delivery duration | 3 months |
| Core team size | 5 project members |
| Total effort | 15 man-months |
| Unit rate | USD 2,400 per man-month |
| Development estimate | USD 36,000 |
| Third-party / infrastructure / license cost | To be quoted based on actual implementation usage and client approval. |

**2. Scope and Requirement Mapping**

**REQUIREMENT TO SOLUTION RESPONSE**

|  |
| --- |
|  |

The source VCM proposal already defines the core technical direction. The rewritten proposal organizes those requirements into delivery scope, architecture, implementation phases, controls, and commercial assumptions so that VCM can evaluate both feasibility and project execution.

| **VCM Requirement Area** | **ST UNITED Proposed Response** | **Primary Deliverables** |
| --- | --- | --- |
| Token purchase and entitlement accounting | Implement entitlement service, token ledger service, reservation/commit model, idempotent command handlers, and append-only ledger records. | Token APIs, ledger schema, balance calculation, purchase/consumption/refund records, idempotency behavior. |
| Secure session authorization | Apply RBAC, session coordinator, short-lived session grants, signed authorization payloads, and device/location validation before playback starts. | Session lifecycle APIs, grant issuance, JWT/OIDC integration, role policy, access audit logs. |
| Offline operation | Issue signed, time-bounded offline entitlement packs with local counters and reconciliation after reconnect. | Offline pack format, control node validation, local journal, upload/reconciliation process, conflict handling. |
| DRM and content protection | Use segmented AES-256-GCM encryption, per-title master key, per-session working key, in-memory decryption, and integrity checks. | Content manifest format, key hierarchy, DRM plugin interface, decryption flow, device/client protection rules. |
| Anti-fraud monitoring | Combine hard gates such as single-device sessions and location suspension with soft telemetry-driven fraud scoring. | Fraud rules, telemetry schema, score calculation, alerting, fraud case initiation. |
| Audit and reconciliation | Use append-only events, daily reconciliation, exportable financial records, and dispute evidence linked to session history. | Audit trail, reconciliation jobs, finance export format, dispute review dataset. |

|  |
| --- |
| **Scope Boundary** The baseline estimate covers the implementation of the token delivery and protection platform components described in this proposal. Any third-party payment fees, KMS/HSM charges, hosting/cloud resources, CDN/object storage, commercial DRM/native security tools, penetration testing by external vendors, or other licenses will be quoted based on actual usage and approval during implementation. |

**3. Token Delivery Workflow Overview**

**END-TO-END COMMERCIAL CONTROL FLOW**

|  |
| --- |
|  |

The token lifecycle begins with purchase and entitlement creation, then moves through reservation, session authorization, playback, commit threshold verification, immutable token consumption, and reconciliation. The key principle is simple: **no valid reservation means no session start, and no committed ledger entry means no completed commercial consumption.**

![](data:image/png;base64...)

*Figure 1. High-level token delivery workflow from purchase through playback and ledger commitment.*

| **Step** | **Workflow Stage** | **Control Objective** |
| --- | --- | --- |
| 1 | Token purchase / allocation | Create verifiable commercial entitlement for the franchise or location scope. |
| 2 | Balance validation | Confirm sufficient available balance before reservation or offline pack allocation. |
| 3 | Reservation | Hold tokens temporarily with a short TTL so a session can start without over-consuming. |
| 4 | Session grant | Issue a short-lived signed package authorizing session-bound decryption. |
| 5 | Playback and threshold monitoring | Track meaningful playback progress before token commitment is triggered. |
| 6 | Commit and ledger entry | Convert reserved tokens into consumed tokens through idempotent append-only accounting. |
| 7 | Reconciliation | Validate offline journals, resolve discrepancies, open fraud cases, and support finance reporting. |

**4. Solution Architecture**

**CLOUD CONTROL PLANE + LOCATION CONTROL NODE + HEADSET CLIENT**

|  |
| --- |
|  |

The VCM architecture separates authoritative cloud functions from local location operations. The cloud control plane owns identity, entitlement, session orchestration, policy, ledger, reconciliation, fraud, and key services. The local control node enables location-level session orchestration and bounded offline operation. The headset playback client validates grants and performs protected playback.

![](data:image/png;base64...)

*Figure 2. Overall VCM architecture with cloud control plane, local control node, mobile/operator app, and headset playback client.*

| **Layer** | **Main Components** | **Responsibilities** |
| --- | --- | --- |
| Cloud Control Plane | Auth/RBAC, token ledger, entitlement, session service, fraud service, reconciliation, admin controls, payment integration. | Holds authoritative state, signs entitlements/grants, records immutable financial events, and enforces central policies. |
| Location Control Node | Desktop orchestration node, offline pack validator, local session journal, headset coordination, sync/reconciliation agent. | Controls local sessions, supports offline boundedness, and uploads trustworthy journals after reconnect. |
| Mobile / Operator App | Franchise owner app, operator workflows, purchase/usage view, location operation controls. | Provides controlled access for franchise and location operators based on role and scope. |
| Headset Playback Client | Unity/OpenXR client, native DRM plugin, telemetry, integrity checks, streaming/decryption buffer. | Enforces session-bound playback authorization and protects decrypted content from persistent exposure. |

**5. Detailed Architecture and Streaming Flow**

**DATA FLOW, KEY FLOW, AND CONTENT DELIVERY**

|  |
| --- |
|  |

![](data:image/png;base64...)

*Figure 3. Detailed architecture flow across mobile application, cloud control plane, and location control node.*

![](data:image/png;base64...)

*Figure 4. Streaming/content protection flow from content preparation to encrypted distribution and headset playback.*

|  |
| --- |
| **Design Principle** Commercial state is centralized and auditable, while playback authorization is time-bound and session-bound. Local operation is allowed only inside signed constraints, and reconciliation is treated as a first-class control rather than an afterthought. |

**6. Protection Mechanisms**

**MULTI-LAYERED SECURITY AND COMMERCIAL INTEGRITY**

|  |
| --- |
|  |

The proposed platform uses overlapping controls. Each layer reduces a different class of risk, and together they protect the commercial token balance, licensed content, device integrity, offline operation, and financial reporting.

| **Layer** | **Mechanism** | **Key Rules / Controls** | **Expected Benefit** |
| --- | --- | --- | --- |
| 1. Authorization and Access Control | RBAC with explicit authentication and scoped claims. | Franchise owners purchase only for owned networks; location operators cannot mint/refund tokens; platform admins require audit for privileged actions. | Prevents unauthorized token manipulation and creates traceable administrative accountability. |
| 2. Reservation and Commitment | Two-phase token accounting model. | Available → Reserved → Committed → Consumed; reservation TTL; commit is idempotent by session ID and commit key. | Prevents overselling, supports safe retries, and avoids double consumption. |
| 3. Offline Boundedness | Signed, expiring offline entitlement packs with local counters. | Validate signature, expiry, location scope, remaining token count, monotonic counter, and upload journal after reconnect. | Allows controlled offline operation while limiting abuse windows and detecting replay/tampering. |
| 4. DRM and Content Protection | Segmented encryption with session-scoped working keys. | Encrypted segments, signed grants, in-memory key usage, integrity checks, and no plaintext disk cache. | Protects licensed content at playback time and limits exposure of decryption material. |
| 5. Anti-Fraud Signals | Hard controls plus weighted behavioral scoring. | Single active session per device, location suspension, device whitelist, proximity/head-motion telemetry, disconnect and journal-gap monitoring. | Blocks obvious abuse and flags suspicious operational patterns for investigation. |
| 6. Audit and Reconciliation | Append-only ledger and daily reconciliation. | Immutable entries, finance export, refund/chargeback support, manual credit approval, dispute evidence. | Creates a trustworthy source of truth for commercial reporting and investigation. |

**7. Key Management and DRM Model**

**SESSION-SCOPED DECRYPTION AND THREAT BOUNDARIES**

|  |
| --- |
|  |

![](data:image/png;base64...)

*Figure 5. Key hierarchy from server private key to per-title master key, per-session working key, and segment decryption.*

![](data:image/png;base64...)

*Figure 6. Threat boundary and client trust boundary for grant issuance, DRM module, and encrypted segment access.*

| **Control Area** | **Implementation Direction** |
| --- | --- |
| Cryptography | Use signed grants/packs, AES-256-GCM for segment encryption, HKDF-SHA256 for key derivation, TLS 1.3 for traffic, and KMS/HSM-backed key custody where required. |
| Client Secret Handling | No long-lived decryption secrets are stored persistently on clients. Working keys exist only within the DRM/crypto subsystem memory and are removed on session end or fatal error. |
| Device and App Integrity | The headset app validates integrity, detects unsupported debug hooks or tamper signatures, and aborts playback if client trust checks fail. |
| Operational Audit | Privileged actions such as kill switch, suspension, compensation, policy changes, or manual overrides must be attributable to actor, target, timestamp, and reason. |

**8. Recommended Technology Stack**

**IMPLEMENTATION BASELINE**

|  |
| --- |
|  |

The stack below follows the source VCM technical direction and is intended as a delivery baseline. Final selections may be adjusted during detailed design based on VCM infrastructure, security policy, procurement constraints, and operational preferences.

| **Domain** | **Recommended Stack** | **Notes** |
| --- | --- | --- |
| Mobile owner/operator app | Flutter (Dart), Stripe mobile SDK | Used for franchise owner/operator workflows and payment initiation where applicable. |
| Control node desktop | .NET 8 (C#), ASP.NET Core background services, gRPC client | Runs local orchestration, offline pack validation, session journal, and sync agent. |
| Headset playback client | Unity 2022 LTS (C#), OpenXR, native DRM plugin (C++17) | Supports VR playback, device telemetry, integrity checks, and secure decryption interface. |
| API edge | ASP.NET Core Web API, REST, JWT/OIDC, rate limiting | Exposes controlled APIs and enforces authentication, authorization, and traffic protection. |
| Internal service communication | gRPC + Protobuf, idempotent command handlers | Efficient service-to-service commands and event-driven workflows. |
| Core services | Entitlement, session, ledger, fraud, reconciliation, encryption services on ASP.NET Core | Organized around domain boundaries for token and protection operations. |
| Data stores | PostgreSQL 16, Redis, object storage for manifests/segments | PostgreSQL as system of record, Redis for reservations/cache, object storage for encrypted content assets. |
| Payments | Stripe Checkout and signed webhooks | Payment provider fees and commercial configuration are treated as third-party cost. |
| Identity and access | OIDC provider such as Microsoft Entra ID B2C or equivalent, RBAC claims | Final identity provider depends on VCM account strategy and security policy. |
| Cryptography | Ed25519 signatures, AES-256-GCM, HKDF-SHA256, TLS 1.3 | Specific library and key management approach to be confirmed during detailed design. |
| Secrets and keys | Cloud HSM/KMS-backed key management, managed identities | KMS/HSM cost is quoted based on actual implementation usage. |
| DevSecOps | CI/CD, automated tests, SAST, container registry, monitoring/logging | Exact tooling depends on VCM hosting/runtime environment. |

**9. Project Communication Flow**

**DELIVERY GOVERNANCE**

|  |
| --- |
|  |

| **Stakeholder Group** | **Responsibilities** |
| --- | --- |
| VCM Business / Product Owner | Confirm business rules, token policies, offline limits, refund/compensation rules, UAT acceptance criteria, priority order, and release decisions. |
| ST UNITED Project Team | Analyze, design, develop, test, integrate, document, support UAT, prepare deployment, provide handover, and coordinate risk/change management. |
| Steering / Weekly Review | Resolve blockers, review scope and progress, decide changes, manage risks, and confirm milestone acceptance. |

| **Cadence** | **Purpose** | **Output** |
| --- | --- | --- |
| Daily / Working Sync | Track current work, blockers, defects, and dependencies. | Action list, issue owner, short-term priorities. |
| Weekly Report | Report progress, risks, changes, decisions needed, and plan for the next week. | Weekly status report and risk register update. |
| Milestone Review | Demonstrate working scope and confirm deliverables at the end of each phase. | Sign-off, defect list, backlog adjustment, go/no-go decision. |

**10. Tentative 3-Month Implementation Plan**

**MILESTONE PLAN**

|  |
| --- |
|  |
| **Delivery Objective** The proposal assumes a three-month delivery window with five core project members. The plan prioritizes core token accounting, session protection, offline boundedness, DRM/key flow, reconciliation, and UAT readiness. |

| **Month** | **Focus** | **Key Activities** | **Expected Deliverables** |
| --- | --- | --- | --- |
| Month 1 | Discovery, architecture, token/accounting foundation | Kickoff, detailed requirement validation, architecture finalization, backlog planning, data model, API contracts, payment/token flow design, reservation/commit model, CI/CD baseline. | BRD/SRS refinement, solution design, backlog, technical architecture, data model, API design, sprint plan, initial token ledger/reservation build. |
| Month 2 | Core implementation, DRM/offline, integration | Build entitlement/session/ledger services, Stripe webhook flow, offline entitlement pack, control node orchestration, session grant/key flow, encrypted content/manifest handling, device registry, initial anti-fraud signals. | Integrated backend services, control node baseline, headset DRM integration interface, offline journal/reconciliation draft, SIT test cases, security baseline. |
| Month 3 | Hardening, UAT, reconciliation, handover | Complete fraud scoring, reconciliation, audit export, admin controls, monitoring/logging, regression, UAT support, defect fixing, deployment readiness, documentation and training. | UAT build, test report, defect closure, deployment guide, operation guide, training materials, handover package, production readiness checklist. |

|  |
| --- |
| **Critical Path** To maintain the three-month schedule, VCM needs to provide timely access to environments, devices/headsets, payment test accounts, identity provider details, hosting/cloud decisions, sample content, security standards, and UAT decision makers during Month 1. |

**11. Team and Effort Estimate**

**5 CORE MEMBERS × 3 MONTHS = 15 MAN-MONTHS**

|  |
| --- |
|  |

| **Role** | **Qty** | **Primary Responsibilities** |
| --- | --- | --- |
| Solution Architect / Technical Lead | 1 | Own architecture, service boundaries, security design, cryptography/key flow, integration standards, code review, and technical decisions. |
| Developer | 3 | Develop entitlement, session, ledger, reservation/commit, payment webhook, reconciliation, admin controls, and API services. |
| QA / DevOps Engineer | 1 | Prepare test strategy, SIT/UAT test cases, regression, CI/CD, deployment support, monitoring/logging baseline, release checklist, and defect tracking. |

**12. Commercial Estimate**

**PRELIMINARY DEVELOPMENT COST**

| **Cost Item** | **Basis** | **Estimated Amount** | **Notes** |
| --- | --- | --- | --- |
| Development implementation services | 5 core members × 3 months = 15 man-months | USD 36,000 | Includes requirement refinement, solution design, development, integration, testing, UAT support, deployment preparation, documentation, and handover for the baseline scope. |
| Third-party licenses and usage fees | Actual usage / vendor quote | To be quoted separately | May include Stripe/payment fees, KMS/HSM, cloud hosting, object storage/CDN, monitoring/security tooling, commercial DRM/native protection components, or external penetration testing. |
| Infrastructure and runtime cost | Actual environment and hosting design | To be quoted separately | Compute, storage, database, network, backup, logging, CDN, and related resources depend on the final deployment model. |
| Hardware / headset / test devices | Actual procurement or client-provided devices | To be confirmed | Assumes VCM provides required devices/headsets and test accounts unless otherwise agreed. |
| Post go-live support beyond included handover | SLA and support duration to be agreed | To be quoted separately | Production support can be structured as monthly retainer, SLA package, or time-and-materials. |

| **Commercial Assumption** | **Description** |
| --- | --- |
| Currency | All amounts are in USD unless otherwise stated. |
| Tax/VAT | Taxes, VAT, withholding tax, bank transfer fees, or local statutory charges are excluded unless explicitly included in a formal quotation. |
| Quote validity | The estimate is preliminary and subject to final confirmation of scope, assumptions, and contract terms. |
| Change request | Material changes to scope, integrations, security requirements, platform constraints, or delivery timeline will be assessed through a change request. |
| Payment schedule | Payment milestones should be finalized in the commercial contract. A typical structure may align with kickoff, UAT readiness, and final handover. |

**13. Assumptions and Prerequisites**

**CONDITIONS TO MAINTAIN THE 3-MONTH DELIVERY PLAN**

|  |
| --- |
|  |

| **Area** | **Assumption / Prerequisite** | **Impact if Not Ready** |
| --- | --- | --- |
| Scope and decision making | VCM confirms priority scope, acceptance criteria, token policies, offline limits, fraud rules, and UAT approvers during the first project month. | Late requirement changes may affect cost, timeline, or reduce hardening/UAT time. |
| Environment and infrastructure | VCM provides or approves target hosting, database, object storage, identity provider, CI/CD access, and deployment environments. | Delay in environment readiness can block integration, deployment testing, and security validation. |
| Devices and content assets | VCM provides test headsets/devices, sample content, content metadata, profiles, and expected commit-threshold policies. | Playback, DRM integration, and threshold verification may rely on mocks or be delayed. |
| Payment integration | VCM provides Stripe or equivalent test/prod setup, webhook configuration, business rules for refunds/chargebacks, and finance export requirements. | Purchase, refund, compensation, and financial reconciliation may remain incomplete. |
| Security and compliance | VCM confirms key custody direction, KMS/HSM preference, audit retention policy, incident process, and security review requirements. | Security hardening and approval may require additional remediation time or third-party costs. |
| Offline operation policy | VCM confirms maximum offline duration, pack size, location risk policy, reconciliation rules, and enforcement actions. | Offline implementation may need rework if the policy changes after development. |

**14. Handover and Operation Support**

**POST-IMPLEMENTATION READINESS**

|  |
| --- |
|  |

| **Handover Group** | **Main Content** | **Objective** |
| --- | --- | --- |
| Business and functional documents | Requirement clarification log, acceptance criteria, workflow rules, token policy, refund/compensation rules, and UAT sign-off. | Ensure VCM understands what was built and how business rules are applied. |
| Technical documents | Solution architecture, API specifications, data model, ledger design, integration guide, key flow, deployment guide, and operation manual. | Enable VCM technical teams to operate, maintain, and extend the platform. |
| Security and audit documents | RBAC model, key handling approach, audit log design, reconciliation approach, fraud signal/rule description, and security checklist. | Support security review, incident handling, and auditability. |
| Testing and release package | Test cases, SIT/UAT report, defect list, release note, go-live checklist, rollback procedure, and monitoring checklist. | Reduce production deployment risk and improve operational confidence. |
| Training and support | Admin/operator training, technical handover session, issue management process, and post-go-live support plan if contracted. | Reduce dependency on implementation team and prepare VCM for production operation. |

|  |
| --- |
| **Proposed Next Steps** ST UNITED recommends confirming baseline scope, delivery start date, environment readiness, third-party dependencies, and contract terms. Once these are confirmed, ST UNITED can finalize the project kickoff plan, sprint backlog, and formal quotation package. |

**Appendix. Terminology**

**TOKEN DELIVERY AND PROTECTION TERMS**

|  |
| --- |
|  |

| **Term** | **Definition** |
| --- | --- |
| Token | A unit of commercial entitlement consumed to run content playback sessions. |
| Entitlement Balance | The authoritative count of available tokens for a franchise/location scope. |
| Reservation | A temporary hold on tokens before playback starts; it expires if the session does not proceed. |
| Commit Threshold | The minimum meaningful playback point that triggers token consumption. |
| Commit | An irreversible ledger action converting reserved tokens into consumed tokens. |
| Offline Entitlement Pack | A signed, time-bounded token allocation that enables limited offline operation. |
| Control Node | A desktop orchestration endpoint at a location that manages sessions and connected headsets. |
| Session Grant | A short-lived signed authorization package used to allow session-bound decryption. |
| DRM Module | A trusted client subsystem that validates grants and performs in-memory decryption only. |
| Working Key | Ephemeral per-session key material used to decrypt encrypted content segments. |
| Reconciliation | Cloud-side validation and settlement of offline journaled sessions after reconnect. |
| Idempotency Key | A unique key that ensures safe retries without duplicate financial or consumption events. |
| Append-Only Ledger | An immutable accounting record where entries are added but never silently modified or deleted. |
| Fraud Score | A weighted risk score derived from behavioral and integrity signals for enforcement decisions. |

**Closing**

**THANK YOU**

|  |
| --- |
|  |

**Thank you VCM for reviewing this proposal.**

ST UNITED is ready to work with VCM to finalize the scope, confirm delivery assumptions, and proceed with the formal quotation and project kickoff.