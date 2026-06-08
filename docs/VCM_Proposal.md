|  |
| --- |
| **PROJECT PROPOSAL VCM Token Delivery and Protection Platform**  **ST UNITED**  **hoang@stunited.vn**  **0905610229** |

| **Field** | **Content** |
| --- | --- |
| Client | VCM |
| Prepared by | ST UNITED |
| Date | June 5, 2026 |
| Status | Proposal for Review |
| Commercial basis | 5 core project members x 3 months = 15 man-months; unit rate USD 2,400/man-month; development estimate USD 36,000. |

|  |
| --- |
| **Confidentiality Notice** This document is prepared for VCM review. The proposal consolidates the VCM technical concept into a solution-oriented structure and provides a preliminary commercial estimate based on assumptions confirmed by the client. |

**Table of Contents**

**VCM TOKEN DELIVERY & PROTECTION PROPOSAL**

| **No.** | **Section** | **Coverage** |
| --- | --- | --- |
| 01 | Executive Summary | Business objective, solution positioning, and expected outcomes. |
| 02 | Scope and Requirement Mapping | How VCM requirements are mapped into solution controls and deliverables. |
| 03 | Token Delivery Workflow Overview | End-to-end purchase-to-consumption control flow. |
| 04 | Solution Architecture | Cloud control plane, location control node, mobile/operator app, and headset playback. |
| 05 | Detailed Architecture and Delivery Flow | Data flow, grant flow, and VR stream/download delivery model. |
| 06 | Protection Mechanisms | Authorization, reservation/commitment, offline boundedness, DRM, anti-fraud, audit/reconciliation. |
| 07 | Key Management and DRM Model | Session-scoped authorization and trust boundaries. |
| 08 | Recommended Technology Stack | Baseline technology choices for implementation. |
| 09 | Project Communication Flow | VCM and ST UNITED governance and communication model. |
| 10 | Phased Delivery Plan to Complete Requirements | Phase 1 foundation, Phase 2 completion of remaining mandatory requirements, and Phase 3 production hardening and scale. |
| 11 | Team and Effort Estimate | 5-person team and 15 man-month estimate. |
| 12 | Commercial Estimate | Preliminary development and non-development cost model. |
| 13 | Assumptions and Prerequisites | Conditions required for efficient delivery and risk control. |
| 14 | Handover and Operation Support | Documents, training, and support readiness. |

**1. Executive Summary**

**VCM TOKEN DELIVERY AND PROTECTION PLATFORM**

VCM requires a commercially reliable and security-oriented token delivery platform that controls token purchase, entitlement, reservation, session authorization, playback execution, anti-fraud detection, and financial reconciliation in one coherent operating model.

**ST UNITED proposes a multi-layered solution that protects both token economics and licensed VR content while supporting controlled online and offline operations.**

| **Solution Pillar** | **Description** | **Business Value** |
| --- | --- | --- |
| User and Role Access Control | OIDC identities with RBAC claims and scope-bound permissions for owner, operator, finance, and admin roles. | Prevents unauthorized actions and improves accountability. |
| Token Entitlement Control | Centralized purchase, balance, reservation, commitment, compensation, and immutable ledger records. | Prevents overselling and duplicate consumption. |
| 1 Token = 1 View Commercial Rule | Every committed view event consumes exactly one token and is traceable to actor/session/device. | Simplifies billing logic and prevents ambiguity in commercial reporting. |
| VR Delivery Modes | Authorized streaming and secure download delivery to Quest devices with session-bound playback controls. | Supports varied connectivity conditions while preserving commercial controls. |
| Audit and Reconciliation | Append-only events, idempotent commits, offline journal reconciliation, and finance exportability. | Creates a trusted source of truth for disputes and reporting. |

**2. Scope and Requirement Mapping**

**REQUIREMENT TO SOLUTION RESPONSE**

| **VCM Requirement Area** | **ST UNITED Proposed Response** | **Primary Deliverables** |
| --- | --- | --- |
| Users and role-based access control | Implement identity and authorization service with role-scoped policies and auditable privileged actions. | RBAC policy matrix, auth APIs, role claims model, access audit logs. |
| Token payment model | Stripe-based token purchase and entitlement updates with idempotent webhook processing. | Payment API integration, webhook handler, purchase ledger entries. |
| 1 token = 1 view | Enforce consumption only at commit threshold and bind one committed view event to one token. | Commit rule engine, session/view event schema, consumption controls. |
| View tracking and counting | Event-sourced counters by title, location, device, operator, and time window. | View event table, derived counters, reporting endpoints and exports. |
| VR download and streaming | Support both streaming manifests and secure downloadable packages under grant policy. | Delivery mode selection, package metadata, entitlement checks, cache policy. |
| Offline bounded operation | Signed, expiring offline packs with monotonic counters and reconnect reconciliation. | Offline pack schema, local journal format, reconcile/settlement workflow. |

|  |
| --- |
| **Scope Boundary** The estimate covers the implementation of platform components described in this proposal. Third-party costs (payment provider fees, KMS/HSM, cloud hosting, CDN/object storage, external security testing, and commercial licenses) are quoted separately based on actual usage and client approval. |

**3. Token Delivery Workflow Overview**

**END-TO-END COMMERCIAL CONTROL FLOW**

The token lifecycle begins with purchase and entitlement creation, then moves through reservation, session authorization, playback, commit-threshold verification, immutable token consumption, and reconciliation.

**Control principle:** no valid reservation means no session start, and no committed ledger entry means no completed commercial consumption.

![Figure 1 - Token Delivery Workflow](images/VCM_Token_Flow.png)

| **Step** | **Workflow Stage** | **Control Objective** |
| --- | --- | --- |
| 1 | Token purchase and entitlement allocation | Create verifiable token capacity for franchise/location scope. |
| 2 | Balance and role validation | Confirm user authorization and sufficient balance before reservation. |
| 3 | Reservation | Temporarily hold tokens with TTL to protect against over-consumption. |
| 4 | Edge node download and stream setup | Location control node (edge node) downloads authorized video package/segments and prepares local streaming to VR devices. |
| 5 | Session grant issuance | Create signed short-lived grant for session-bound playback authorization. |
| 6 | Playback monitoring | Verify meaningful playback and device integrity signals from each VR device. |
| 7 | Commit and view event write | Whenever a VR device starts valid playback, update ledger view count by writing immutable view event and token commit (1 token = 1 view). |
| 8 | Reconciliation and reporting | Settle offline journals, detect conflicts, and produce financial/reporting outputs. |

**4. Solution Architecture**

**CLOUD CONTROL PLANE + LOCATION CONTROL NODE + HEADSET CLIENT**

The architecture separates authoritative cloud services from local location orchestration. Cloud services own identity, entitlement, session policy, ledger, fraud, and reconciliation. The location control node orchestrates on-site playback and bounded offline operations. Quest clients execute protected playback and telemetry reporting.

![Figure 2 - Solution Architecture](images/VCM_Architecture.png)

![Figure 3 - Level 1 In-Scope Domains](images/VCM_Level1_InScope.png)

| **Layer** | **Main Components** | **Responsibilities** |
| --- | --- | --- |
| Cloud Control Plane | Auth/RBAC, entitlement, session, ledger, fraud, reconciliation, payment integration. | Holds authoritative state, enforces policies, and records immutable events. |
| Location Control Node | Session orchestration, offline validator, local journal, sync agent, edge video cache/relay. | Downloads authorized video to edge cache and streams to VR devices; uploads evidence after reconnect. |
| Mobile / Operator App | Owner/operator/admin user experiences and finance visibility. | Enables role-scoped actions and reporting access. |
| Headset Playback Client | Unity/OpenXR playback engine, DRM module, telemetry, integrity checks. | Executes session-bound playback in stream/download modes. |

**5. Detailed Architecture and Delivery Flow**

**DATA FLOW, GRANT FLOW, AND CONTENT DELIVERY**

![Figure 4 - Data Flow Diagram](images/VCM_Data_Flow_Diagram.png)

![Figure 5 - Edge Download and VR Streaming Solution](images/VCM_Streaming_Solution.png)

| **Flow Area** | **Design Direction** |
| --- | --- |
| Control and authorization flow | OIDC identity + RBAC claims are validated before session create/start. |
| Payment and entitlement flow | Stripe events update token balance through idempotent append-only records. |
| Stream delivery flow | Edge node streams authorized video to connected VR devices after session grant validation. |
| Download delivery flow | Edge node downloads authorized video package/segments from cloud and stores in protected local cache for relay/streaming. |
| Commit and counters flow | Whenever a VR device plays a valid stream, the platform writes immutable ledger view event + commit; counters are derived from these events. |

**Design principle:** commercial state is centralized and auditable, while playback authorization is short-lived and session-bound. Offline operation is bounded and continuously reconcilable.

**6. Protection and View Counting Mechanisms**

**MULTI-LAYERED SECURITY AND COMMERCIAL INTEGRITY**

![Figure 6 - Token License and Ledger Management](images/VCM_Token_License_Management.png)

| **Layer** | **Mechanism** | **Key Rules / Controls** | **Expected Benefit** |
| --- | --- | --- | --- |
| 1. Authorization and Access Control | RBAC with explicit authentication and scoped claims. | Owner/operator/admin actions are strictly role-bound and audited. | Prevents unauthorized token and policy operations. |
| 2. Reservation and Commitment | Two-step token accounting. | Available -> Reserved -> Committed -> Consumed; idempotent commit behavior. | Safe retries and no duplicate consumption. |
| 3. Offline Boundedness | Signed, expiring entitlement packs. | Signature, expiry, location, and monotonic counter checks are mandatory. | Controlled offline continuity with tamper detection. |
| 4. DRM and Delivery Protection | Session-scoped grant validation for streaming/download playback. | Grant validity, integrity checks, protected runtime handling, no unrestricted playback. | Reduces unauthorized usage and content leakage risk. |
| 5. Audit and Reconciliation | Append-only records and settlement jobs. | Immutable entries, dispute evidence, finance-ready exports. | Strong traceability and operational trust. |

**7. Recommended Technology Stack**

**IMPLEMENTATION BASELINE**

| **Domain** | **Recommended Stack** | **Notes** |
| --- | --- | --- |
| Mobile owner/operator app | Flutter (Dart), Stripe mobile SDK | Token purchase, operational monitoring, role-scoped actions. |
| Control node desktop | .NET 8 (C#), ASP.NET Core background services, gRPC client | Local orchestration, offline journal, reconciliation agent. |
| Headset playback client | Unity 2022 LTS (C#), OpenXR, native DRM plugin (C++17) | VR playback, integrity checks, telemetry pipeline. |
| API edge | ASP.NET Core Web API, REST, JWT/OIDC, rate limiting | Secure external API exposure and policy enforcement. |
| Core services | Entitlement, session, ledger, fraud, reconciliation services | Domain-aligned microservices with idempotent handlers. |
| Data stores | PostgreSQL 16, Redis, object storage | SoR ledger, reservation/cache support, media metadata/assets. |
| Eventing | Kafka-compatible event bus | Async workflows for commit, fraud, and reconciliation. |
| Observability | OpenTelemetry, Prometheus, Grafana, SIEM export | Operational visibility and audit evidence support. |

**8. Project Communication Flow**

**DELIVERY GOVERNANCE**

| **Stakeholder Group** | **Responsibilities** |
| --- | --- |
| VCM Business / Product Owner | Confirm business rules, acceptance criteria, and operational policies. |
| ST UNITED Project Team | Design, build, test, document, support UAT, and prepare handover. |
| Steering / Weekly Review | Resolve blockers, evaluate risks, and confirm acceptance decisions. |

| **Cadence** | **Purpose** | **Output** |
| --- | --- | --- |
| Daily Working Sync | Track current work, blockers, and dependencies. | Action list and owner assignments. |
| Weekly Review | Review progress, risk, and decisions required. | Status report and risk updates. |
| Milestone Review | Validate delivered capability packages. | Sign-off decisions and backlog adjustments. |

**9. Phased Delivery Plan to Complete Requirements**

**THREE-PHASE EXECUTION MODEL ALIGNED TO VCM FINAL REQUIREMENTS**

The delivery plan below is aligned to the requirements baseline.

| **Phase** | **Objective** | **Requirement Coverage** | **Main Deliverables** |
| --- | --- | --- | --- |
| Phase 1 - Foundation and Core Commercial Control | Establish the secure operating baseline and core monetization workflow. | Identity/RBAC, token purchase, reservation/commit, 1 token = 1 view, session lifecycle baseline, stream/download enablement, base audit. | Core APIs, ledger foundation, session controls, initial mobile/operator flows, baseline observability. |
| Phase 2 - Full Mandatory Requirement Completion | Complete all remaining mandatory release requirements from the requirements document, including DRM encryption and key management completion. | Offline entitlement pack lifecycle, bounded offline operations, full reconciliation after reconnect, device registry hardening, anti-fraud rule engine and enforcement workflow, push alerts, admin suspend/resume controls, reporting endpoints, payment webhook hardening, runbook-ready monitoring/alerts, encrypted media workflow, and production key management for DRM protection. | Offline pack issuer/validator, reconciliation pipeline, fraud scoring service, notification policies, full reporting API set, DRM encryption/key lifecycle implementation, and UAT package for mandatory scope. |
| Phase 3 - Production Hardening and Scale Readiness | Finalize enterprise-grade operation, resilience, and rollout readiness across franchise scale. | Performance and resilience hardening, security hardening and verification artifacts, disaster recovery readiness, release/rollback governance, regional deployment readiness, advanced analytics and optional ML fraud enhancement. | Non-functional test evidence (load/soak/chaos), security review package, DR drill outputs, release governance checklist, scale deployment blueprint, optional advanced intelligence module. |

|  |
| --- |
| **Phase Completion Rule** Phase 2 + Phase 3 complete the full requirement baseline, including mandatory capabilities, operational controls, acceptance criteria evidence, and production readiness artifacts. |

**10. Team and Effort Estimate**

**PHASED DELIVERY RESOURCING BASELINE**

| **Role** | **Qty** | **Primary Responsibilities** |
| --- | --- | --- |
| Solution Architect / Technical Lead | 1 | Architecture, security model, integration standards, technical governance. |
| Developer | 3 | Service implementation, APIs, workflow logic, reconciliation, reporting endpoints. |
| QA / DevOps Engineer | 1 | Test strategy, CI/CD, release quality gates, observability baseline. |

| **Phase** | **Indicative Effort Model** | **Commercial Note** |
| --- | --- | --- |
| Phase 1 | 5 core members x 2 months = 10 man-months | Covered by current preliminary estimate. |
| Phase 2 | To be finalized after Phase 1 sign-off and gap confirmation. 5 core members x 1 months =  5 man-months | Quoted as add-on implementation scope to complete remaining mandatory requirements. |
| Phase 3 | To be finalized based on selected hardening and scale targets. 5 core members x 1 months =  5 man-months | Quoted as production hardening and expansion scope. |

**11. Commercial Estimate**

**PRELIMINARY DEVELOPMENT COST**

| **Cost Item** | **Basis** | **Estimated Amount** | **Notes** |
| --- | --- | --- | --- |
| Development implementation services (Phase 1) | 15 man-months | USD 36,000 | Includes design, development, integration, testing, UAT support, and handover for baseline scope. |
| Development implementation services (Phase 2) | Additional phase scope | To be quoted separately | Finalized from approved gap list to complete all remaining mandatory requirements. |
| Development implementation services (Phase 3) | Additional phase scope | To be quoted separately | Finalized from agreed production hardening and scale-readiness targets. |
| Third-party licenses and usage fees | Actual usage / vendor quote | To be quoted separately | Payment provider, KMS/HSM, cloud/CDN/object storage, external security tooling/testing. |
| Infrastructure and runtime cost | Environment-dependent | To be quoted separately | Compute, storage, network, backup, logging, monitoring resources. |
| Hardware / devices | Procurement-dependent | To be confirmed | Assumes required headset/device availability. |
| Post go-live support | SLA-dependent | To be quoted separately | Optional support package after handover. |

**12. Assumptions and Prerequisites**

**KEY CONDITIONS FOR EFFICIENT DELIVERY**

| **Area** | **Assumption / Prerequisite** | **Impact if Not Ready** |
| --- | --- | --- |
| Scope governance | VCM confirms business rules and acceptance criteria in a timely manner. | Rework risk and reduced stabilization time. |
| Environment readiness | Hosting, identity provider, and test environments are available when needed. | Integration and validation delays. |
| Device and content readiness | Test headsets and representative content assets are provided. | Playback and telemetry validation delays. |
| Payment readiness | Payment test/prod configuration and webhook setup are available. | Purchase-to-entitlement flow not fully testable. |
| Security governance | Key custody, retention, and audit requirements are confirmed. | Security sign-off delays and possible redesign. |

**13. Handover and Operation Support**

**POST-IMPLEMENTATION READINESS**

| **Handover Group** | **Main Content** | **Objective** |
| --- | --- | --- |
| Business and functional docs | Rules, acceptance criteria, workflow behavior, UAT outputs. | Ensure operational clarity for business teams. |
| Technical docs | Architecture, APIs, data model, integration and operation guides. | Enable maintainability and extensibility. |
| Security and audit docs | RBAC model, grant/key governance, audit and reconciliation design. | Support compliance and incident handling. |
| Test and release package | SIT/UAT evidence, release notes, rollback and monitoring checklists. | Reduce go-live risk. |
| Training and support | Admin/operator training and support process documentation. | Improve operational independence after handover. |

|  |
| --- |
| **Review Focus Areas** Confirm baseline scope, operating constraints, third-party dependencies, and commercial terms. Once confirmed, ST UNITED can finalize kickoff artifacts and formal quotation package. |

**Appendix. Terminology**

| **Term** | **Definition** |
| --- | --- |
| Token | A unit of commercial entitlement; 1 token is consumed for 1 committed view event. |
| View Event | Immutable event recording a completed/committed playback view. |
| Entitlement Balance | Authoritative count of available tokens at franchise/location scope. |
| Reservation | Temporary hold on tokens before playback starts. |
| Commit Threshold | Minimum meaningful playback condition required before consumption commit. |
| Commit | Irreversible action converting reserved token capacity to consumed state. |
| Offline Entitlement Pack | Signed, time-bounded token allocation for controlled offline operation. |
| Session Grant | Short-lived signed authorization package for session-bound playback. |
| Reconciliation | Cloud-side settlement and validation of offline journals after reconnect. |
| Append-Only Ledger | Immutable accounting store where entries are added and not silently changed. |

**Closing**

**THANK YOU**

Thank you VCM for reviewing this proposal.

ST UNITED is ready to finalize scope, confirm assumptions, and proceed with formal quotation and kickoff preparation.
