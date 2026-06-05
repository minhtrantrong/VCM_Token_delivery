# Software Requirements Specification (SRS)

## Project: VCM Distributed VR Cinema Platform

| Field | Value |
| --- | --- |
| Document ID | VCM-SRS-1.0 |
| Version | 1.0 |
| Status | Draft for review |
| Date | 2026-05-15 |
| Language | English |
| Based on | VCM Absolute Final Production Package v3.0 |
| Primary audience | CTO, architects, backend engineers, Unity/XR engineers, desktop engineers, mobile engineers, QA, DevOps, security reviewers |

---

## 1. Introduction

### 1.1 Purpose
This SRS defines complete, testable software requirements for the VCM platform, a distributed VR cinema system operating across cloud services, site control nodes, Meta Quest 3 clients, and a business mobile app. The requirements are intended to guide architecture, implementation, testing, and release acceptance.

### 1.2 Scope
VCM enables franchise-based commercial VR screenings where prepaid licensed session tokens are consumed through controlled session lifecycle operations. The system supports both online and bounded offline operation, synchronized multi-headset playback, anti-fraud controls, payment integration, observability, and administrative policy enforcement.
VCM media delivery shall support segmented encrypted streaming with policy-controlled profile selection and bounded offline continuity through signed entitlement rules.

In-scope product domains:
- Cloud control plane
- Location control node (Windows desktop)
- Quest 3 playback client
- Mobile application for owners/operators/admin roles

Out-of-scope (release 1):
- Third-party content marketplace ingestion without internal review
- End-consumer ticket/seat sales flow
- On-headset direct purchases
- Arbitrary AV-over-IP integrations outside approved control-node path

### 1.3 Definitions and Acronyms
- API: Application Programming Interface
- DRM: Digital Rights Management
- FR: Functional Requirement
- NFR: Non-Functional Requirement
- SRS: Software Requirements Specification
- Token: Prepaid licensed viewing unit
- Reservation: Temporary token hold
- Commit: Irreversible token consumption point
- Offline entitlement pack: Signed bounded offline authorization bundle
- Kill switch: Action to block new playback and optionally terminate active sessions

### 1.4 Reference Documents
- VCM Absolute Final Production Package v3.0 (26 March 2026)

### 1.5 Document Conventions
- Mandatory requirements use the keyword "shall".
- Requirements are uniquely identified (for example: FR-SES-001, NFR-SEC-003).
- Requirements are intended to be verifiable by test, inspection, analysis, or demonstration.

---

## 2. Overall Description

### 2.1 Product Perspective
VCM is a distributed, security-sensitive commercial platform with four runtime domains:
- Cloud control plane (authoritative truth)
- Location control node (site orchestration and offline authority boundary)
- Quest 3 playback client (playback and telemetry)
- Mobile app (business monitoring and token purchase)

### 2.2 User Classes and Characteristics
- Platform administrator: global policy and emergency controls
- Franchise owner: location monitoring and purchases
- Location operator: session execution and room control
- Finance service user: reconciliation and financial exports
- Fraud reviewer: case analysis
- Support engineer: diagnostics and maintenance actions through controlled flows

### 2.3 Operating Environment
- Headset: Meta Quest 3 (policy-pinned OS cohort)
- Control node: Windows 11 Pro+, x64
- Local network: dedicated Wi-Fi 6/6E for headsets, control node on Ethernet
- Cloud: containerized services on Kubernetes or equivalent, managed PostgreSQL, optional Redis
- Mobile: iOS and Android (Flutter)

### 2.4 Design and Implementation Constraints
- No trust in local network identity (IP-based identity forbidden)
- Token accounting must use reservation plus commit model
- Offline operation must be bounded by signed entitlement packs
- No plaintext content assets or static long-lived client keys
- All privileged/admin actions must be auditable

### 2.5 Assumptions and Dependencies
- Stripe is used for payment capture and webhook delivery
- Stable internet is available most of the time, with temporary outage tolerance
- Managed secret store is available for cloud deployments
- Operational teams follow runbooks for incidents and recovery

---

## 3. System Features and Functional Requirements

## 3.1 Identity and Access
- FR-AUTH-001: The system shall authenticate all human users through cloud identity services.
- FR-AUTH-002: The system shall issue short-lived access tokens and rotatable refresh tokens.
- FR-AUTH-003: The system shall enforce role-based access control for all protected operations.
- FR-AUTH-004: The system shall require explicit re-authentication for high-risk administrative actions.
- FR-AUTH-005: The system shall deny operations when role claims do not authorize the action.

## 3.2 Franchise, Location, and Device Management
- FR-REG-001: The system shall support provisioning of networks (franchise groups) and cinema points.
- FR-REG-002: The system shall register Meta Quest 3 devices to a specific cinema point.
- FR-REG-003: The system shall bind each registered device to hardware claims.
- FR-REG-004: The system shall maintain a device registry including status, software version, and last heartbeat.
- FR-REG-005: The system shall prevent unregistered devices from joining sessions.
- FR-REG-006: The system shall prevent offline device enrollment unless explicitly pre-authorized by maintenance policy.

## 3.3 Session Lifecycle and State Machine
- FR-SES-001: The system shall implement an authoritative cloud session state machine.
- FR-SES-002: The system shall support the states INIT, RESERVED, AUTHORIZED, PREPARING, PLAYING, COMMITTED, COMPLETED, FAILED_PRESTART, FAILED_RUNTIME, INTERRUPTED, RECOVERING, EXPIRED, and TERMINATED_BY_ADMIN.
- FR-SES-003: The system shall reject illegal state transitions and log each rejection.
- FR-SES-004: The system shall require reservation before session authorization.
- FR-SES-005: The system shall require successful policy and claim checks before transition to PREPARING.
- FR-SES-006: The system shall emit lifecycle events for each state transition with trace identifiers.
- FR-SES-007: The system shall support interruption and recovery flows during PLAYING.
- FR-SES-008: The system shall allow admin termination from any active state.

## 3.4 Token Ledger and Entitlement
- FR-LED-001: The system shall reserve token capacity before start authorization.
- FR-LED-002: The system shall commit token consumption when commit threshold conditions are met.
- FR-LED-003: The system shall support configurable commit threshold policy (default earliest of +15s or 5 percent content duration).
- FR-LED-004: The system shall process commit requests idempotently using session ID plus idempotency key.
- FR-LED-005: The system shall maintain an append-only ledger journal for all token mutations.
- FR-LED-006: The system shall allow automatic rollback for pre-start failures.
- FR-LED-007: The system shall allow automatic rollback for qualified runtime failures before commit threshold when telemetry confirms no meaningful playback.
- FR-LED-008: The system shall mark consumed sessions as default for failures after commit threshold.
- FR-LED-009: The system shall support manual compensation workflows without silent history mutation.
- FR-LED-010: The system shall enforce deterministic token consumption priority when multiple token categories exist.

## 3.5 Offline Entitlement and Reconciliation
- FR-OFF-001: The system shall issue offline entitlement packs signed by server-held private key.
- FR-OFF-002: Offline entitlement packs shall include location ID, pack ID, allowed tokens, issuance time, expiry time, policy version, and signature.
- FR-OFF-003: The control node shall store offline packs in encrypted local storage.
- FR-OFF-004: The control node shall allow new sessions offline only while pack validity and signed inventory remain positive.
- FR-OFF-005: The control node shall deny new sessions after pack expiry.
- FR-OFF-006: The control node shall allow safe completion of active sessions when a pack expires mid-session.
- FR-OFF-007: The control node shall write immutable local offline journals for all offline sessions.
- FR-OFF-008: On reconnect, the control node shall upload unsynced journal entries in causal order.
- FR-OFF-009: The cloud shall validate signatures, monotonic counters, timestamps, and anti-replay markers during reconciliation.
- FR-OFF-010: The cloud shall flag sequence gaps/conflicts and open a fraud case automatically.
- FR-OFF-011: The control node shall update local balances from authoritative reconciliation responses.

## 3.6 Playback Control and Synchronization
- FR-PLY-001: The control node shall orchestrate synchronized multi-headset starts.
- FR-PLY-002: The system shall perform pre-playback clock offset estimation between control node and headsets.
- FR-PLY-003: The control node shall dispatch a start-at timestamp and session parameters to participating devices.
- FR-PLY-004: Each headset client shall track playback drift against the agreed timeline.
- FR-PLY-005: Drift handling shall follow policy thresholds: no correction at low drift, speed nudge at moderate drift, controlled seek at severe drift.
- FR-PLY-006: The system shall log all drift corrections and resynchronization events.
- FR-PLY-007: The system shall support operator commands for start, stop, recenter, and emergency pause.
- FR-PLY-008: The playback engine shall report decode health, dropped frames, thermal state, and buffer interruptions.
- FR-PLY-009: The playback pipeline shall support segmented manifest-based media delivery with encrypted segment access.
- FR-PLY-010: The playback client shall select a validated stream profile based on policy, device capability, thermal state, and measured network conditions.
- FR-PLY-011: The playback client shall support controlled in-session profile downgrade/upgrade within approved bounds without violating session accounting semantics.
- FR-PLY-012: The control node and client shall support bounded prefetch and local cache usage to tolerate transient network loss during active sessions.
- FR-PLY-013: The system shall record profile-switch and rebuffer events with timestamps and session/device identifiers.

## 3.7 DRM and Content Protection
- FR-DRM-001: Content shall be packaged in segmented encrypted form.
- FR-DRM-002: Segment encryption shall use AES-256 or stronger approved equivalent.
- FR-DRM-003: The system shall use per-title content keys and per-session wrapped/derived working keys.
- FR-DRM-004: Session decryption keys shall be short-lived and held only in volatile memory.
- FR-DRM-005: Key material shall be zeroized at session end or fatal error.
- FR-DRM-006: Client applications shall perform integrity checks at startup and periodically during playback.
- FR-DRM-007: The system shall detect and report known tamper signatures and unsupported debug hooks.
- FR-DRM-008: The client shall not expose plaintext media assets on persistent storage.
- FR-DRM-009: Long-lived master decryption keys shall not be shipped in client binaries.

## 3.8 Anti-Fraud and Policy Enforcement
- FR-FRD-001: The system shall enforce single active session per device.
- FR-FRD-002: The system shall enforce location suspension status before session authorization.
- FR-FRD-003: The fraud engine shall calculate a deterministic weighted fraud score from telemetry and session signals.
- FR-FRD-004: The fraud engine shall persist evidence records supporting each fraud score decision.
- FR-FRD-005: The system shall support configurable severity thresholds and actions.
- FR-FRD-006: High severity shall freeze offline pack issuance pending review.
- FR-FRD-007: Critical severity shall support automatic suspension or online-only enforcement according to policy.
- FR-FRD-008: The system shall generate owner/admin alerts for medium and higher severity events.

## 3.9 Payments and Finance
- FR-PAY-001: The platform shall create checkout sessions through Stripe integration.
- FR-PAY-002: The system shall verify Stripe webhook signatures.
- FR-PAY-003: A successful payment webhook shall create exactly one ledger purchase entry.
- FR-PAY-004: The system shall tag chargebacks and refund events for finance workflows.
- FR-PAY-005: The system shall provide finance-exportable purchase and consumption data.

## 3.10 Notifications and Alerts
- FR-NTF-001: The system shall send low-token alerts when threshold is crossed.
- FR-NTF-002: The system shall send offline entitlement expiry-near alerts.
- FR-NTF-003: The system shall send location suspension and kill-switch alerts.
- FR-NTF-004: The system shall send fleet fault alerts when multiple devices are unavailable.
- FR-NTF-005: The system shall deduplicate repeated alerts according to policy rules.

## 3.11 Desktop Control Application
- FR-DESK-001: The control application shall provide authenticated operator access.
- FR-DESK-002: The control application shall display per-device health (battery, thermal, heartbeat age, assigned content, ready/error status).
- FR-DESK-003: The control application shall display authoritative balance and local offline reserve state.
- FR-DESK-004: The control application shall provide session creation and device inclusion/exclusion controls.
- FR-DESK-005: The control application shall persist local events using durable storage with crash-safe replay.
- FR-DESK-006: The control application shall support diagnostics export bundles for support.

## 3.12 Mobile Application
- FR-MOB-001: The mobile app shall authenticate users and maintain secure session persistence.
- FR-MOB-002: The mobile app shall present owned networks and cinema points.
- FR-MOB-003: The mobile app shall show token balances, active sessions, and alert summaries.
- FR-MOB-004: The mobile app shall allow token purchase through Stripe-backed flow.
- FR-MOB-005: The mobile app shall display recent session/consumption history.
- FR-MOB-006: The mobile app shall support degraded read-only mode when notification transport is unavailable.

## 3.13 Admin and Kill Switch
- FR-ADM-001: The system shall support location-level suspension and resume actions.
- FR-ADM-002: The system shall support network-level emergency kill actions.
- FR-ADM-003: Suspended locations shall be blocked from starting new sessions regardless of local content presence.
- FR-ADM-004: All admin/policy actions shall be tamper-evidently audited with actor identity and timestamp.

---

## 4. External Interface Requirements

### 4.1 API Interfaces
- FR-API-001: All cloud APIs shall be exposed under versioned base path /v1.
- FR-API-002: APIs shall require HTTPS with TLS 1.2 minimum (TLS 1.3 preferred).
- FR-API-003: Mutating endpoints shall support idempotency keys.
- FR-API-004: Each request and response shall include correlation/trace identifiers.
- FR-API-005: List endpoints shall apply consistent pagination, filtering, and ordering semantics.
- FR-API-006: The platform shall expose mandatory endpoint categories for auth, registry, sessions, entitlements, payments, telemetry, admin controls, and reporting.

### 4.2 User Interfaces
- FR-UI-001: The desktop UI shall show device grid, session controls, token state, alert state, and diagnostics access.
- FR-UI-002: The mobile UI shall provide role-scoped feature visibility.
- FR-UI-003: High-risk actions in UI shall require explicit confirmation and role validation.

### 4.3 Hardware Interfaces
- FR-HW-001: The system shall support Meta Quest 3 as the initial approved headset class.
- FR-HW-002: The system shall support control-node audio output integration through supported USB audio interfaces.

### 4.4 Software Interfaces
- FR-SWI-001: The platform shall integrate with Stripe APIs for checkout and webhook events.
- FR-SWI-002: The platform shall integrate with centralized observability stack for logs, metrics, and alerts.
- FR-SWI-003: The platform shall integrate with managed secret storage for runtime credentials.

### 4.5 Communications Interfaces
- FR-COM-001: Control node to cloud communication shall use outbound TLS over internet.
- FR-COM-002: Local discovery fallback may use subnet-limited UDP but shall not be used as a trust mechanism.
- FR-COM-003: Device identity verification shall be cryptographic and independent of IP address.
- FR-COM-004: Media manifest and segment delivery shall use authenticated encrypted transport and shall support policy-approved origins (cloud delivery and/or trusted local cache path).

---

## 5. Data Requirements

### 5.1 Core Logical Entities
The platform shall persist and maintain semantics for:
- networks
- cinema_points
- devices
- users
- content_titles
- offline_packs
- sessions
- session_devices
- ledger_entries (append-only)
- fraud_cases
- audit_logs

### 5.2 Data Integrity and Consistency
- FR-DAT-001: Ledger entries shall be append-only and immutable after write.
- FR-DAT-002: Session transitions shall be persisted with monotonic ordering per session.
- FR-DAT-003: Offline journal entries shall include anti-replay and sequence metadata.
- FR-DAT-004: Reconciliation shall preserve original event history and append conflict outcomes.

### 5.3 Data Retention and Handling
- FR-DAT-005: Payment card raw data shall not be stored in VCM systems.
- FR-DAT-006: Operational telemetry and audit data shall follow retention policies defined by operations and compliance.
- FR-DAT-007: Support bundles shall be scrubbed for secrets before export.

---

## 6. Non-Functional Requirements

## 6.1 Security
- NFR-SEC-001: All external and inter-service cloud traffic shall be encrypted in transit.
- NFR-SEC-002: Secrets shall be managed outside source code in secure secret stores.
- NFR-SEC-003: Privileged actions shall be fully audited with actor, target, action, and timestamp.
- NFR-SEC-004: The platform shall provide tamper-evident audit records.
- NFR-SEC-005: Clients shall not retain long-lived decryption secrets in persistent storage.

## 6.2 Availability and Resilience
- NFR-AVL-001: Production cloud services shall be deployed with high availability configuration.
- NFR-AVL-002: Control node restart shall not corrupt local journals.
- NFR-AVL-003: Offline mode shall provide bounded continuity during internet loss according to active pack policy.
- NFR-AVL-004: System behavior under cloud outage shall fail safe for licensing and fail soft where operationally allowed.

## 6.3 Performance
- NFR-PERF-001: Session start workflow shall complete within policy-defined operational latency under nominal network conditions.
- NFR-PERF-002: Multi-headset synchronization shall remain within configured drift tolerance under validated network conditions.
- NFR-PERF-003: Telemetry ingest shall support backpressure and schema validation without uncontrolled data loss.
- NFR-PERF-004: Streaming playback shall maintain policy-defined startup buffer and maximum rebuffer ratio targets under validated venue network conditions.
- NFR-PERF-005: Stream profile adaptation decisions shall converge within policy-defined time bounds after sustained degradation is detected.

## 6.4 Scalability
- NFR-SCL-001: Architecture shall scale from pilot single-site deployment to multi-country multi-franchise operations without redesign.
- NFR-SCL-002: Reporting and analytics shall support pre-aggregated metrics for regional and global views.

## 6.5 Maintainability and Operability
- NFR-MNT-001: Services shall emit structured JSON logs with mandatory fields (timestamp, service, environment, correlation ID, severity, message, error code).
- NFR-MNT-002: The platform shall expose health and operational metrics for sessions, ledger flows, device fleet, and API quality.
- NFR-MNT-003: Alert routing shall support policy-based deduplication and severity handling.
- NFR-MNT-004: CI/CD shall include automated tests, artifact signing, migration gating, and staged rollout strategy.

## 6.6 Compliance and Auditability
- NFR-CMP-001: Financially relevant events (purchase, refund, chargeback, compensation) shall be attributable and exportable.
- NFR-CMP-002: Audit logs shall support dispute review and fraud investigations.
- NFR-CMP-003: Administrative overrides shall never bypass audit trail generation.

---

## 7. Business Rules

- BR-001: Minimum top-up package size is 500 tokens unless changed by central commercial policy.
- BR-002: Session must reserve token capacity before authorization.
- BR-003: Commit is irreversible except explicit compensation workflows.
- BR-004: Human-readable operator claims alone are insufficient for automatic token refunds.
- BR-005: Offline operations are bounded by signed pack validity and remaining allowance.
- BR-006: New device enrollment is blocked during offline mode unless explicitly pre-authorized.
- BR-007: Suspended location status overrides local readiness and blocks new session starts.

---

## 8. Verification and Acceptance Criteria

The following acceptance criteria are mandatory release gates:

- AC-001 (Ledger Idempotency): No duplicate token consumption occurs for retried start/commit requests using the same idempotency key.
- AC-002 (Offline Bounded Operation): A location can run authorized sessions during valid offline pack window and is blocked from new starts after expiry.
- AC-003 (Playback Sync): Multi-headset starts satisfy configured synchronization tolerance in validated network conditions.
- AC-004 (Control Node Recovery): Abrupt control node restart preserves recoverable local journal state without corruption.
- AC-005 (Payment Exactly Once): Each successful Stripe webhook produces exactly one ledger purchase entry.
- AC-006 (Suspension Enforcement): Suspended locations cannot start new sessions even if local media is installed.
- AC-007 (Observability Completeness): All session transitions are present in logs and metrics with consistent trace IDs.

---

## 9. Traceability Matrix (High-Level)

| Requirement Group | Source Package Area |
| --- | --- |
| FR-AUTH-* | Identity and Access Service, Security Model |
| FR-REG-* | Device Registry Service, Roles, Control Node |
| FR-SES-* | Session Lifecycle and State Machine |
| FR-LED-* | Token Accounting and Commercial Logic |
| FR-OFF-* | Offline-First Operation and Reconciliation |
| FR-PLY-* | Networking and Synchronization, Playback Engine |
| FR-DRM-* | DRM and Content Protection |
| FR-FRD-* | Anti-Fraud and Abuse Detection |
| FR-PAY-* | Payment Service, Stripe integration |
| FR-NTF-* | Notification Service, Push Requirements |
| FR-DESK-* | Desktop Control Application |
| FR-MOB-* | Mobile Application Specification |
| FR-ADM-* | Admin Control, Kill Switch |
| NFR-* | Security, Observability, DevOps, QA, Acceptance |

---

## 10. Open Decisions Requiring Freeze Before Build Completion

- OD-001: Final Quest playback stack (for example AVPro vs alternative) under sustained thermal test conditions.
- OD-002: Final location operator authentication mode (local credentials, SSO, federated).
- OD-003: Territory-specific tax/refund/payment policy matrix.
- OD-004: Control node deployment mode (full kiosk lockdown vs managed desktop profile).
- OD-005: Audio orchestration ownership split (VCM direct control vs venue middleware integration).

---

## 11. Appendix A: Required API Categories

The implementation shall provide OpenAPI 3.x contracts for these endpoint groups:
- Auth: login, refresh, logout
- Device registry: register, heartbeat, get device
- Sessions: start, commit, fail, finish
- Entitlements: balance, offline issue, reconcile
- Payments: checkout session, Stripe webhook
- Admin controls: suspend/resume
- Telemetry: device and control-node ingest
- Reporting: consumption and uptime exports

---

## 12. Appendix B: Required Test Layers

- Unit tests: ledger rules, state transitions, fraud scoring, policy checks
- Contract tests: API contracts and webhook contracts
- Integration tests: operator action through playback and accounting
- Soak tests: sustained device fleet operation
- Chaos/network tests: disconnect/reconnect and offline reconciliation
- Streaming resilience tests: profile switching, transient bandwidth drops, cache fallback behavior, and recovery to nominal profile
- Security tests: replay attacks, auth bypass attempts, tampered client behavior

---

## 13. Approval

This SRS becomes baseline for implementation once approved by:
- Product owner
- Technical lead / system architect
- Security reviewer
- QA lead
- DevOps lead
