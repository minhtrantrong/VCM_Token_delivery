**VCM SYSTEM  
Enterprise Production Package  
**Final engineering specification for distributed VR cinema operations, licensing, playback control, DRM, anti-fraud, observability, and deployment.

| **Field** | **Value** |
| --- | --- |
| Document status | Final delivery package |
| Primary language | English |
| Intended audience | CTO, technical lead, backend engineers, Unity / XR engineers, desktop client engineers, QA, DevOps, security reviewers |
| System target | Franchise-based VR cinema network using Meta Quest 3 |
| Version | 3.0 |
| Date | 26 March 2026 |

| **Delivery note** |
| --- |
| This package is written as an execution-ready specification. It defines mandatory behavior, component boundaries, failure handling, and acceptance criteria so the implementation team does not need to invent architecture during development. |

# 1\. Executive Summary

VCM is a distributed software platform for commercial VR cinema operations. Each franchise location purchases licensed viewing capacity in the form of prepaid session tokens. Playback is allowed only when a valid server-issued or offline-signed license is present, the local control node is authorized, the headset is registered, and the session state machine is in a valid state.

The platform has four primary runtime domains: (1) cloud control plane, (2) local desktop orchestration node at each cinema point, (3) headset playback client running on Meta Quest 3, and (4) mobile application for owners, franchise operators, and internal administrators. The system must remain commercially usable during internet loss, must prevent unlicensed screenings as far as technically practical, and must generate auditable data suitable for finance, operations, and fraud analysis.

This document defines the architecture, runtime contracts, security model, device lifecycle, token accounting, DRM approach, local networking assumptions, operational procedures, API shape, observability requirements, deployment topology, and acceptance criteria for production delivery.

# 2\. Goals, Non-Goals, and Design Principles

## 2.1 Goals

- Enable reliable multi-headset synchronized film playback in commercial VR cinemas.
- Enforce prepaid token-based licensing with central authority and bounded offline operation.
- Support remote monitoring, token purchase, location suspension, and fleet analytics.
- Provide auditable session history and anti-fraud evidence suitable for dispute handling.
- Scale from a single pilot location to a multi-country franchise estate without redesign.

## 2.2 Non-goals

- The system is not a general public app store for user-sideloaded content.
- The system is not intended to support arbitrary consumer home playback.
- The system does not guarantee forensic-grade DRM against state-level adversaries; instead it aims for commercially strong deterrence and operational control.
- The first release does not require a browser-based operator console; the desktop control node is the authoritative local orchestration interface.

## 2.3 Design principles

- Offline-first, but not offline-forever: locations continue operating for a bounded grace window using signed local license inventory.
- Server authority over entitlement and audit; local node authority over room execution and short-lived coordination.
- Zero-trust bias: clients, operators, and local networks are treated as potentially compromised.
- Session-based accounting rather than post-hoc reporting.
- Fail safe on licensing; fail soft on connectivity where commercially possible.
- Strong observability: every operationally relevant action must produce logs, metrics, and traceable identifiers.

# 3\. Stakeholders and User Roles

| **Role** | **Primary capability** | **Critical restrictions** |
| --- | --- | --- |
| Platform administrator | Global network oversight, pricing, kill switch, policy control, fraud review | Cannot directly manipulate token ledger without auditable admin action |
| Franchise owner | Purchase tokens, monitor owned locations, receive alerts, review reports | No access to other franchises or internal security tooling |
| Location operator | Prepare room, assign headsets, start and stop sessions, view local status | Cannot mint tokens, disable DRM, or override location suspension |
| Finance service | Reconcile purchases, refunds, chargebacks, tax-relevant exports | No playback control rights |
| Fraud reviewer | Inspect suspicious sessions and device behavior | Read-only to business state except explicit case actions |
| Support engineer | Diagnostics, maintenance, firmware / software rollout visibility | Production write access only via controlled maintenance flows |

# 4\. High-Level System Architecture

Runtime components are separated into control plane services, local site services, edge clients, and business-facing mobile surfaces.

| **Layer** | **Components** | **Responsibility** |
| --- | --- | --- |
| Cloud control plane | API gateway, identity service, entitlement service, token ledger, payment service, telemetry ingest, fraud engine, notification service, admin APIs | Global truth, policy, accounting, analytics, remote control |
| Location edge | Desktop control application, local session coordinator, local cache, local event bus, local diagnostics | Room execution, headset discovery, session fan-out, short-lived offline authority |
| XR playback | Quest 3 VCM client, DRM module, playback engine, telemetry agent | Device authorization, playback, sensor telemetry, local recovery |
| Business access | Mobile application, internal admin dashboard APIs | Monitoring, token purchases, alert acknowledgement, support actions |

**Architectural sequence (logical)**

Mobile / Admin -> Cloud services -> Location control node -> Headsets  
Cloud services &lt;-&gt; Payment provider  
Cloud services &lt;-&gt; Monitoring / alerting stack  
Location control node &lt;-&gt; Headsets over local network  
Location control node &lt;-&gt; Cloud via TLS over internet

# 5\. Functional Scope

## 5.1 Mandatory capabilities in release scope

- Franchise and location provisioning.
- Headset registration and hardware binding.
- Token inventory purchase and ledger updates.
- Session reservation, start, playback monitoring, completion, failure classification, and audit recording.
- Local synchronized multi-device playback.
- Push notifications for low token balance, offline risk, device faults, and location suspension.
- Emergency kill switch at network or location level.
- Offline operation with signed local entitlement cache and bounded grace period.
- Fraud heuristics using presence, concurrency, motion, and session timing signals.
- Operational and financial reporting APIs.

## 5.2 Explicitly out of scope for first production release

- Marketplace for third-party content ingestion without internal review.
- Real-time seat map sales to end-consumers.
- On-headset direct consumer purchase flow.
- Arbitrary venue-managed AV-over-IP beyond the supported control node integration path.

# 6\. Canonical Terminology

| **Term** | **Definition** |
| --- | --- |
| Network | Commercial franchise group or owner umbrella containing one or more cinema points. |
| Cinema point | A specific physical operating location. |
| Control node | Authoritative desktop application and local coordinator running on the location PC. |
| Device | A registered Meta Quest 3 headset bound to a cinema point. |
| Token | One prepaid licensed viewing unit consumed by an authorized screening session. |
| Reservation | Temporary hold placed on a token before playback commit. |
| Commit | Final accounting action confirming that a licensed session has begun and token consumption is irreversible except by controlled compensation rules. |
| Offline entitlement pack | Cryptographically signed local bundle authorizing bounded token consumption without immediate cloud access. |
| Kill switch | Administrative action that disables future playback and optionally terminates active sessions. |

# 7\. Detailed Component Specification

## 7.1 Cloud control plane

- API Gateway: rate limiting, request authentication, request correlation ID injection, and version routing.
- Identity and Access Service: user auth, role claims, refresh token logic, passwordless support if selected later, device trust claims.
- Entitlement Service: canonical token balance, reservation logic, commit logic, rollback rules, offline pack issuance.
- Session Service: session state machine, idempotency enforcement, lifecycle events, conflict detection, and authoritative timestamps.
- Device Registry Service: device enrollment, whitelist status, software version policy, heartbeat freshness.
- Fraud Engine: rule processing, score calculation, evidence persistence, escalation hooks.
- Telemetry Ingest: receives device and control-node telemetry with backpressure controls and schema validation.
- Payment Service: Stripe integration, webhook verification, order capture, chargeback tagging, and finance exports.
- Notification Service: push notifications, email / SMS extensibility, alert deduplication, and policy-based routing.
- Analytics / Reporting: pre-aggregated operational metrics, token consumption trends, uptime, and language usage.

## 7.2 Location control node

- Runs on Windows 11 Pro or later, x64, with persistent local storage and service supervisor.
- Maintains local headset registry shadow, room session coordinator, local event journal, and offline entitlement cache.
- Acts as playback master for start/stop/recenter and as reference clock source for short-lived local synchronization.
- Exposes no unauthenticated local admin interface. Configuration changes require operator login or signed support bundle.
- Must survive process restart without ledger corruption and must resume in a safe, inspectable state.

## 7.3 Quest 3 client

- Built on Unity 2022 LTS or newer approved baseline with OpenXR.
- Contains native security module for integrity checks, hardware binding claims, and protected decryption path coordination.
- Handles staged preflight, content readiness, playback, telemetry, local error classification, and recovery attempts.
- Supports operator-controlled and user-visible recenter action.
- Must not expose plaintext asset files or long-lived decryption material on persistent storage.

## 7.4 Mobile application

- Flutter application for iOS and Android with secure authentication and role-based feature gating.
- Primary business flows: monitor locations, review token balance, purchase token packages, receive alerts, inspect recent session history.
- Must support read-only degraded mode if notification transport is unavailable but API access remains operational.

# 8\. Reference Hardware and Operating Environment

| **Component** | **Minimum requirement** | **Recommended production baseline** |
| --- | --- | --- |
| Headset | Meta Quest 3, supported OS version pinned by release policy | Meta Quest 3 with managed update window and known-good firmware cohort |
| Control PC | Intel i5 12th gen or equivalent, 16 GB RAM, NVMe SSD, Gigabit Ethernet | Intel i7 class, 32 GB RAM, dual NIC optional, UPS-backed |
| Network | Wi-Fi 6 dedicated SSID, PC on Ethernet | Wi-Fi 6E or enterprise Wi-Fi 6 with channel planning, VLAN separation, managed AP |
| Audio output | Professional USB audio interface | USB interface with four discrete outputs, low-latency ASIO path |
| Internet | Stable broadband with outbound TLS access | Business-grade line with LTE backup recommended |

# 9\. Session Lifecycle and State Machine

The session lifecycle is authoritative in the cloud and mirrored locally. All services must treat the session state as a strict state machine. Illegal transitions must be rejected and logged.

**Canonical session states**

INIT -> RESERVED -> AUTHORIZED -> PREPARING -> PLAYING -> COMMITTED -> COMPLETED  
PREPARING -> FAILED_PRESTART  
PLAYING -> INTERRUPTED -> RECOVERING -> PLAYING  
PLAYING -> FAILED_RUNTIME  
RESERVED -> EXPIRED  
ANY ACTIVE STATE -> TERMINATED_BY_ADMIN

| **State** | **Description** | **Entry condition** | **Exit condition** |
| --- | --- | --- | --- |
| INIT | Client intent exists but no ledger hold yet | Operator or API requests a new session | Reservation attempt begins |
| RESERVED | Token hold placed; session slot exists | Entitlement service confirms availability | Authorization granted or reservation expires |
| AUTHORIZED | Device and location claims validated | Control node + device policy check passes | Preflight starts |
| PREPARING | Device warming / content readiness / recenter window | Headset confirms readiness workflow started | Playback start signal accepted or startup failure |
| PLAYING | Media actively rendering | Playback clock has started | Commit, interruption, runtime failure, or admin termination |
| COMMITTED | Consumption irrevocably booked | Commit event accepted | Normal completion or terminal failure class |
| COMPLETED | Session ended normally | Playback reached end threshold | Closed |
| FAILED_PRESTART | Session failed before meaningful playback | Readiness or start condition failed | Closed with policy-defined rollback |
| FAILED_RUNTIME | Session failed after playback began | Playback terminated abnormally | Closed with policy-defined compensation review |
| TERMINATED_BY_ADMIN | Killed by admin or policy | Kill switch or enforcement event | Closed |

# 10\. Token Accounting and Commercial Logic

Token accounting is one of the two most critical subsystems, alongside playback control. The ledger must be robust against duplicate commits, missing callbacks, intermittent connectivity, and intentional manipulation.

## 10.1 Ledger principles

- A token is reserved before the room is allowed to start a session.
- A committed session counts as consumed once playback passes the commit threshold. Recommended threshold: earliest of playback start plus 15 seconds, or 5 percent of content duration, configurable by policy.
- Duplicate commit requests must be idempotent based on session ID plus commit idempotency key.
- Rollback is allowed only for pre-start failures and narrowly defined runtime classes. Human-readable operator claims alone are insufficient for automatic refund.
- All ledger mutations must be append-only in journal form, even if current balances are materialized in summary tables.

## 10.2 Package and pricing model

- Minimum top-up package size is 500 tokens unless commercial policy changes centrally.
- Different package price tiers may exist by geography, tax policy, or commercial agreement but ledger semantics remain identical.
- Tokens may optionally be tagged by campaign or promotional allocation, but consumption priority must be deterministic.

## 10.3 Recommended compensation policy

- Failure before start signal acknowledgement: automatic rollback.
- Failure after start but before commit threshold: automatic rollback if telemetry confirms no meaningful playback.
- Failure after commit threshold: mark consumed by default, optionally issue manual goodwill credit via finance workflow.
- Admin kill of a location during active shows: policy-defined batch compensation optional; must not mutate history silently.

# 11\. Offline-First Operation

The platform must tolerate loss of cloud connectivity without immediately blocking business operations. However, offline capability must be bounded, signed, and auditable.

## 11.1 Offline entitlement pack

- Generated by the entitlement service and signed with server-held private key.
- Contains location ID, device cohort, allowed token quantity, issuance time, expiry time, policy version, and pack signature.
- Cached on control node in encrypted local storage. Plaintext copies are forbidden.
- May be refreshed proactively whenever cloud connectivity exists and policy allows.

**Offline pack payload example (logical)**

{  
"location_id": "loc_athens_01",  
"pack_id": "off_20260326_00017",  
"allowed_tokens": 180,  
"issued_at": "2026-03-26T10:00:00Z",  
"expires_at": "2026-03-29T10:00:00Z",  
"policy_version": "v3",  
"signature": "base64..."  
}

## 11.2 Offline rules

- Control node may continue creating new sessions only while a valid offline pack exists and remaining signed inventory is positive.
- No new device enrollment is allowed while offline unless explicitly pre-authorized in a maintenance pack.
- Offline sessions must be journaled locally with immutable event order and uploaded on reconnect.
- If offline pack expires, the control node must deny new sessions but may allow safe completion of active sessions.

## 11.3 Reconciliation after reconnect

1.  Control node authenticates and uploads unsynced session journal entries in causal order.
2.  Cloud validates signatures, timestamps, monotonic counters, and anti-replay markers.
3.  Cloud commits accepted entries, flags conflicts, and computes any balance adjustment.
4.  Control node receives reconciliation result and current authoritative balance.
5.  Any suspicious gap or sequence break opens a fraud case automatically.

# 12\. DRM and Content Protection

DRM is not treated as a single checkbox. It is a layered system combining encrypted assets, short-lived decryption authority, hardware and app integrity checks, and operational controls. The target is commercially strong resistance, not absolute impossibility.

## 12.1 Content packaging

- Store media in segmented encrypted form, not as a monolithic open MP4.
- Encryption baseline: AES-256 for segments with per-title content keys and per-session wrapped working keys.
- Audio and video may be packaged separately if operational architecture requires desktop-controlled external audio.
- Package metadata must include content version, supported languages, checksum, expected duration, and commit threshold parameters.

## 12.2 Session key flow

**DRM key exchange - logical flow**

1\. Control node or headset requests session authorization.  
2\. Cloud returns short-lived session grant and wrapped content key reference.  
3\. Device integrity module validates app state and hardware claim.  
4\. Working key is derived or unwrapped only in volatile memory.  
5\. Playback engine decrypts segments on demand.  
6\. Key material is zeroized on session end or fatal error.

## 12.3 Client protections

- Obfuscation for managed code paths and symbol stripping for native modules.
- App integrity check at boot and periodically during active session.
- Detection of unsupported debug hooks, known tampering signatures, or modified package identifiers.
- Content file access restricted to app-private storage; no export UI or plaintext cache permitted.
- Long-lived master keys must never ship inside client binaries.

## 12.4 Realistic threat posture

- The system assumes determined attackers may extract binaries and inspect network traffic. Therefore trust is placed in signed entitlements, short-lived grants, and remote authority, not merely local secrecy.
- DRM compromise alone must not permit unlimited screenings because token accounting and location authorization still gate session creation.

# 13\. Anti-Fraud and Abuse Detection

Fraud prevention combines hard controls and soft signals. Hard controls prevent obvious abuse. Soft signals raise suspicion scores for review or automated restriction.

## 13.1 Hard controls

- Whitelisted device registration with hardware binding.
- Single active session per device at a time.
- Location suspension prevents new authorization even if media remains installed.
- Offline packs expire and are counter-based to prevent indefinite replay.
- Operator identities and privileges are role-scoped and fully audited.

## 13.2 Soft signals

| **Signal** | **Collection point** | **Typical interpretation** |
| --- | --- | --- |
| Proximity sensor absent while playback ongoing | Headset telemetry | Possible fake session or unattended device |
| Very low head-motion variance across repeated sessions | Headset telemetry | Possible non-viewed playback or staged abuse |
| Repeated short failures just before commit threshold | Session service | Possible attempt to avoid consumption |
| Device concurrency anomalies | Session + registry services | Misuse or duplicated control path |
| Long cloud disconnect with steady consumption | Control node / cloud | Operational risk or deliberate shielding |
| Sequence gaps in offline journal | Reconciliation | Tamper suspicion |

## 13.3 Fraud score model

Initial production implementation may use a deterministic weighted rule engine. Machine learning is explicitly optional and not required for release 1. What is required is a durable evidence model and adjustable thresholds.

**Illustrative scoring logic**

fraud_score =  
25 \* no_proximity_during_playback  
\+ 20 \* repeated_near_commit_failures  
\+ 15 \* abnormal_offline_consumption_rate  
\+ 20 \* telemetry_sequence_gap  
\+ 10 \* unauthorized_version_seen  
\+ 10 \* concurrency_conflict  
<br/>if fraud_score >= 60: flag high severity  
if fraud_score >= 80: optional automatic location hold pending review

## 13.4 Enforcement actions

- Low severity: log only and show in analytics.
- Medium severity: send owner alert and require control node reconnect validation.
- High severity: freeze issuance of new offline packs and require support review.
- Critical severity: automatic location suspension or forced online-only mode.

# 14\. Networking and Synchronization

Network design is operationally critical. A weak networking assumption is one of the most common causes of real-world VR installation failure. The local room network must be treated as infrastructure, not an afterthought.

## 14.1 Local network requirements

- Dedicated SSID and preferably dedicated VLAN for headset traffic.
- Control PC connected by wired Ethernet to the network core or dedicated AP uplink.
- No consumer-grade mixed-purpose Wi-Fi shared with guest traffic in production.
- AP channel plan must be documented per venue, especially in malls and event venues with crowded spectrum.
- IGMP / multicast assumptions must be avoided unless validated; service discovery needs a fallback path.

## 14.2 Discovery strategy

- Primary: authenticated headset registration to control node via known bootstrap endpoint or QR/device code flow.
- Secondary fallback: local UDP discovery limited to same subnet, used only for convenience, never as sole trust signal.
- Device identity is established cryptographically, not by IP address.

## 14.3 Synchronization strategy

The system must not rely on naive continuous broadcast timecode as the only method. Instead it uses an event-based synchronization model with local clock drift correction.

1.  Before playback, control node and headsets perform clock offset estimation over the local network.
2.  Control node sends start-at timestamp and session parameters.
3.  Each headset begins playback against the agreed local timeline.
4.  During playback, lightweight drift reports compare local position against expected position.
5.  If absolute drift is below tolerance, no correction is applied. If moderate, playback speed nudges slightly. If severe, controlled seek recovery is attempted.

**Reference drift policy**

if abs(delta_ms) <= 80: do nothing  
elif abs(delta_ms) <= 400: adjust speed in range 0.98x..1.02x  
else: perform controlled seek to target position and log resync event

# 15\. Playback Engine Specification

## 15.1 Media constraints

- Primary format target: 360-degree video, H.265 / HEVC or approved successor if production-proven on Quest 3.
- Master mezzanine assets may exceed operational profile, but deployed headset packages must stay within validated decoding envelope.
- If 8K profile is not stable under sustained thermal conditions, release policy must automatically downgrade affected titles or devices to a validated 4K / optimized profile.

## 15.2 Runtime pipeline

- Device loads session manifest and validates readiness before user-visible start.
- Segment buffer fills to a minimum threshold before transition to PREPARING complete.
- Playback loop reports state, position, decode health, dropped frames, and thermal state at configured intervals.
- On transient buffer starvation, playback may pause within bounded logic and report interruption class.
- On unrecoverable decoder failure, session moves to FAILED_RUNTIME with diagnostic snapshot.

## 15.3 Thermal and resource management

- Telemetry must include thermal state, available memory, battery level, and frame drop counters.
- If thermal state reaches policy threshold, client may reduce nonessential overlays, switch to lower validated stream profile, or mark device unavailable after current session.
- New session assignment to overheated devices must be blocked until cooled below policy threshold.

# 16\. Desktop Control Application

The desktop application is not a thin dashboard. It is the site orchestration engine and must be engineered as a durable runtime service with an operator UI layered on top.

## 16.1 Required modules

- Authentication and role-aware UI shell.
- Headset registry and health monitor.
- Content assignment and readiness manager.
- Session dispatcher and local event journal.
- Audio output controller and synchronization coordinator.
- Offline cache manager and reconciliation agent.
- Diagnostics export bundle generator for support.

## 16.2 Operator interface requirements

| **Area** | **Required information / actions** |
| --- | --- |
| Device grid | Per-device status, battery, thermal state, last heartbeat age, assigned content, ready / error state |
| Session control | Create room session, select content and language, include/exclude devices, start, stop, recenter, emergency pause |
| Token visibility | Current authoritative balance, local offline reserve, low-balance warning state |
| Alerts | Connectivity loss, device overheating, headset missing, reconciliation pending, fraud hold |
| Diagnostics | Open device details, logs, network quality snapshot, export support bundle |

## 16.3 Local persistence requirements

- Use durable local store (for example SQLite plus append-only journal) for events, offline packs, and device shadow state.
- Journal must be crash-safe and replayable after abrupt reboot.
- Sensitive local secrets must be protected with OS-backed secure storage where possible.

# 17\. Mobile Application Specification

## 17.1 Owner and franchise flows

- Sign in and session persistence with secure refresh.
- View owned networks and locations.
- View live token balance, active sessions, headset health summary, and unresolved alerts.
- Purchase token packages using Stripe-backed checkout.
- Review recent consumption, invoice references, and suspicious-session notices.

## 17.2 Push notification requirements

- Low token threshold warning (default at 100 remaining, configurable per policy).
- Offline entitlement nearing expiry.
- Location suspended or kill switch executed.
- Device fleet fault summary if multiple headsets are unavailable.
- Payment success, payment failure, chargeback, or refund events.

## 17.3 Security requirements

- Use platform secure storage for refresh tokens.
- Biometric unlock may be supported but is not a replacement for server session policy.
- No privileged admin controls without re-authentication and explicit role claim.

# 18\. Data Model and Persistence

The following logical entities are mandatory. Physical schema may vary, but semantics must remain stable.

| **Entity** | **Key fields** | **Notes** |
| --- | --- | --- |
| networks | id, name, status, billing_profile_id | Top-level commercial owner grouping |
| cinema_points | id, network_id, location_name, status, timezone, policy_profile_id | Physical operating location |
| devices | id, point_id, serial_number, hardware_claim, status, software_version, last_seen_at | Registered headset inventory |
| users | id, network_scope, role, auth_subject, status | Human operators and owners |
| content_titles | id, title, version, duration_ms, packaging_profile, active | Playable catalog entries |
| offline_packs | id, point_id, issued_tokens, consumed_tokens, issued_at, expires_at, signature | Bounded offline authority |
| sessions | id, point_id, content_id, operator_id, state, commit_state, started_at, ended_at | Authoritative room session lifecycle |
| session_devices | session_id, device_id, start_pos, end_pos, failure_code | Per-device participation record |
| ledger_entries | id, point_id, type, delta_tokens, source_ref, created_at | Append-only token accounting |
| fraud_cases | id, point_id, severity, score, status, opened_at | Analyst review record |
| audit_logs | id, actor_type, actor_id, action, target_type, target_id, payload, occurred_at | Cross-system audit trail |

# 19\. API Contract Requirements

This section defines the required API surface categories and representative contract shapes. Final delivery should include full OpenAPI 3.x schema generated from implementation code or authoritative contract repository. The endpoints below are mandatory categories, not optional examples.

## 19.1 Protocol and cross-cutting requirements

- All cloud APIs use HTTPS with TLS 1.2+ minimum; TLS 1.3 preferred.
- All mutating requests must support idempotency key headers where duplicate delivery is plausible.
- Every request and response includes correlation ID / trace ID.
- Version APIs under /v1 and preserve backward compatibility within minor releases where feasible.
- Pagination, filtering, and ordering rules must be consistent across list endpoints.

## 19.2 Endpoint categories

| **Category** | **Representative endpoints** | **Purpose** |
| --- | --- | --- |
| Auth | POST /v1/auth/login, POST /v1/auth/refresh, POST /v1/auth/logout | Human authentication and token lifecycle |
| Device registry | POST /v1/devices/register, POST /v1/devices/heartbeat, GET /v1/devices/{id} | Enrollment and health |
| Sessions | POST /v1/sessions/start, POST /v1/sessions/commit, POST /v1/sessions/fail, POST /v1/sessions/finish | Authoritative lifecycle |
| Entitlements | GET /v1/balance, POST /v1/offline-packs/issue, POST /v1/offline-packs/reconcile | Token state and offline authority |
| Payments | POST /v1/payments/checkout-session, POST /v1/payments/webhook/stripe | Purchases and webhook receipt |
| Admin control | POST /v1/points/{id}/suspend, POST /v1/points/{id}/resume | Policy enforcement |
| Telemetry | POST /v1/telemetry/device, POST /v1/telemetry/control-node | Operational signals |
| Reporting | GET /v1/reports/consumption, GET /v1/reports/uptime | Analytics and exports |

**Representative request: start session**

POST /v1/sessions/start  
Headers:  
Authorization: Bearer &lt;access_token&gt;  
Idempotency-Key: 97d9d8cc-...  
Body:  
{  
"point_id": "loc_athens_01",  
"content_id": "movie_pompeii_v2",  
"language": "en",  
"device_ids": \["dev_01", "dev_02", "dev_03"\],  
"requested_start_at": "2026-03-26T18:05:00Z",  
"operator_id": "usr_315"  
}

**Representative response: start session**

{  
"session_id": "ses_7822...",  
"state": "RESERVED",  
"reservation_expires_at": "2026-03-26T18:05:45Z",  
"token_hold_count": 3,  
"control_grant": "eyJ...",  
"device_grants": \[{"device_id":"dev_01","grant":"eyJ..."}\],  
"trace_id": "tr_98..."  
}

## 19.3 Error model

| **HTTP / code** | **Meaning** | **Client action** |
| --- | --- | --- |
| 400 / invalid_request | Malformed or semantically invalid input | Do not retry without correction |
| 401 / unauthorized | Missing or invalid auth | Refresh auth or re-login |
| 403 / forbidden | Role or policy denies action | Surface to user and log |
| 402 / insufficient_tokens | Not enough balance / entitlement | Prompt purchase or reduce scope |
| 409 / session_conflict | Illegal state transition or duplicate active session | Refresh session state and retry only if safe |
| 422 / policy_violation | Device / location / content policy mismatch | Operator correction required |
| 429 / rate_limited | Too many requests | Backoff with jitter |
| 500 / internal_error | Unexpected server failure | Retry using idempotent policy |

# 20\. Security Model

## 20.1 Trust boundaries

- Cloud services are authoritative for identity, ledger truth, and policy state.
- Control node is trusted only within bounded site scope and only while its credentials and software posture remain valid.
- Headset clients are semi-trusted for telemetry and playback execution but not for entitlement truth.
- Operators are authenticated humans whose actions remain fully auditable and reversible only through explicit admin workflows.

## 20.2 Required controls

- Short-lived access tokens with refresh token rotation for human users.
- Mutual trust establishment or signed device grants between control node and headset clients.
- Encryption in transit for all cloud traffic and signed local grants for edge control.
- Secrets stored in managed secret store in cloud environments; no raw secrets in source control or client bundles.
- Role-based access control with least privilege and explicit admin re-authentication for high-risk actions.
- Tamper-evident audit logs for admin, finance, and policy actions.

## 20.3 Sensitive data handling

- Payment card data must never transit or persist in VCM systems except via payment provider tokens / references.
- Headset serials, operator identities, and telemetry must be classified as operational data with retention policy.
- Crash dumps and support bundles must be scrubbed of secrets before export.

# 21\. Observability, Monitoring, and Alerting

A production platform without comprehensive observability is not complete. Monitoring is a first-class deliverable, not a post-launch add-on.

## 21.1 Logging

- Structured logs in JSON for all services.
- Mandatory fields: timestamp, service, environment, correlation_id, actor, point_id, session_id where applicable, severity, message, error_code.
- Sensitive values must be masked at source where possible.

## 21.2 Metrics

- Active sessions by state.
- Token reservations, commits, rollbacks, and reconciliation deltas.
- Device heartbeat freshness, battery distribution, thermal-state distribution.
- Cloud API latency, error rate, webhook success rate, offline pack issuance rate.
- Fraud score volume by severity and region.

## 21.3 Alerts

- High API error rate.
- Spike in near-threshold session failures.
- Locations consuming offline inventory unusually fast.
- Control node disconnected beyond policy threshold.
- Stripe webhook delivery failures or signature failures.
- Sudden fleet-wide software version drift.

# 22\. DevOps and Deployment Blueprint

## 22.1 Environment model

| **Environment** | **Purpose** | **Minimum requirements** |
| --- | --- | --- |
| Development | Feature work and local integration | Ephemeral services allowed, synthetic data only |
| Staging | Pre-production validation and UAT | Production-like configuration, test payment mode, controlled devices |
| Production | Live commercial operation | High availability, managed backups, strong secret handling, change control |

## 22.2 Deployment requirements

- Containerized backend services deployed on Kubernetes or equivalent orchestrator.
- Managed PostgreSQL with point-in-time recovery.
- Managed Redis for cache and coordination if used.
- CI/CD with automated tests, artifact signing, migration gating, and staged rollout support.
- Blue-green or canary strategy for high-risk service changes.
- Regional monitoring and alert routing.

## 22.3 Backup and recovery

- Database backups at least daily with PITR.
- Configuration and secret recovery runbooks.
- Control node local journals exportable and recoverable after machine replacement.
- Disaster recovery test at least quarterly for cloud persistence layers.

# 23\. QA, Test Strategy, and Acceptance

## 23.1 Test layers

- Unit tests for ledger logic, state machine validation, fraud scoring, and policy engines.
- Contract tests for APIs and webhooks.
- Integration tests covering session lifecycle from operator action to device playback.
- Soak tests for long running headset fleets.
- Chaos and network degradation tests for offline / reconnect logic.
- Security tests including auth bypass attempts, replay attempts, and tampered client behavior where feasible.

## 23.2 Mandatory acceptance criteria

| **Area** | **Acceptance criterion** |
| --- | --- |
| Ledger | No duplicate token consumption for retried start / commit requests with same idempotency key |
| Offline mode | Location continues authorized operation for configured grace window using valid offline pack, then blocks new starts after expiry |
| Playback | Synchronized multi-headset start within configured tolerance in validated network conditions |
| Recovery | Abrupt control node restart does not corrupt local journal and produces recoverable state |
| Payments | Successful Stripe webhook always produces exactly one ledger purchase entry |
| Security | Suspended location cannot start new sessions even if media remains installed locally |
| Observability | All session transitions appear in logs and metrics with consistent trace identifiers |

# 24\. Operational Runbooks and Support Expectations

- Low token balance response runbook.
- Location offline beyond threshold runbook.
- Headset overheating / battery degradation runbook.
- Kill switch execution and post-action validation runbook.
- Payment dispute and chargeback investigation runbook.
- Software rollback runbook for control node and headset client releases.

# 25\. Recommended Delivery Breakdown by Engineering Team

| **Team** | **Primary ownership** |
| --- | --- |
| Backend platform | Auth, sessions, entitlement ledger, payments, reporting, admin APIs, reconciliation |
| XR / Unity | Quest playback client, telemetry agent, recovery flows, overlay UX, device policy |
| Native security | Integrity checks, hardware binding helpers, protected key handling |
| Desktop application | Operator UI, local coordinator, offline cache, diagnostics, audio coordination |
| Mobile | Owner app, purchases, alerts, reporting surfaces |
| DevOps / SRE | Cloud infra, CI/CD, secrets, monitoring, deployments, backups |
| QA / automation | Cross-layer test suites, regression packs, load and chaos validation |

# 26\. Open Engineering Decisions To Confirm Before Implementation Freeze

- Exact content packaging stack and whether AVPro or alternative validated playback layer is used on Quest 3.
- Exact operator authentication approach at locations (password only, SSO, or federated identity).
- Final payment territories, taxation rules, and refund policy by commercial region.
- Whether control node requires full kiosk lockdown or standard desktop deployment.
- Whether local multi-channel audio is managed directly by VCM or by venue AV middleware integration.

_These are implementation choices, not architecture holes. They must be frozen early, but they do not invalidate the core specification._

# 27\. Final Implementation Mandates

- Do not implement post-session-only accounting. Token accounting must follow reservation plus commit semantics.
- Do not trust local clocks or local journals without signatures, counters, and reconciliation rules.
- Do not allow indefinite offline operation.
- Do not rely on device IP address as identity.
- Do not ship plaintext content assets or static long-lived keys in clients.
- Do not leave observability for later; logging and metrics are part of release scope.
- Do not allow support or admin shortcuts that bypass audit trails.

# 28\. Appendices

## 28.1 Sample event journal entries

**Example**

{"event":"session_reserved","session_id":"ses_1","point_id":"loc_1","ts":"2026-03-26T18:05:01Z"}  
{"event":"device_ready","session_id":"ses_1","device_id":"dev_1","ts":"2026-03-26T18:05:11Z"}  
{"event":"session_commit","session_id":"ses_1","commit_reason":"threshold_reached","ts":"2026-03-26T18:05:29Z"}  
{"event":"session_completed","session_id":"ses_1","ts":"2026-03-26T18:21:08Z"}

## 28.2 Suggested control-node local tables

- local_journal_events
- offline_pack_cache
- device_shadow_state
- pending_upload_queue
- support_bundle_exports
- config_snapshot_history

## 28.3 Documentation expected from the engineering team in addition to this package

- OpenAPI 3.x contract bundle.
- Sequence diagrams for start, commit, fail, reconcile, kill switch, and purchase flows.
- Threat model and security review log.
- Environment topology diagram.
- Release checklist and rollback checklist.
- Support knowledge base for field teams.