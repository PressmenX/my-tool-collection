# Sector Profiles — Domain Reference

Read this file when generating an exercise for a specific sector. Each profile provides the vocabulary, mental model, and failure modes that make an exercise feel *authentic* — not just a generic problem with an industry label.

When constructing an exercise, always:
1. Use the sector's real terminology in the Business Briefing
2. Assign the user a role that exists in that sector
3. Surface failure modes that actually happen in that industry
4. Pull best practices and debrief questions from the sector's context

---

## Table of Contents

1. [Fintech](#1-fintech)
2. [E-commerce](#2-e-commerce)
3. [SaaS / B2B Platform](#3-saas--b2b-platform)
4. [EdTech](#4-edtech)
5. [HealthTech](#5-healthtech)
6. [Cybersecurity / IAM](#6-cybersecurity--iam)
7. [DevOps / Platform Engineering](#7-devops--platform-engineering)
8. [Data Engineering](#8-data-engineering)
9. [Logistics / Last-Mile](#9-logistics--last-mile)
10. [HR Tech](#10-hr-tech)
11. [LegalTech](#11-legaltech)
12. [AdTech](#12-adtech)
13. [Gaming / GameFi](#13-gaming--gamefi)
14. [Supply Chain](#14-supply-chain)
15. [Insurance](#15-insurance)
16. [GovTech](#16-govtech)
17. [AgriTech](#17-agritech)
18. [Media / Content Tech](#18-media--content-tech)

---

## 1. Fintech

**What this sector is about**: Moving, storing, and accounting for money. Correctness is not a feature — it's a legal requirement.

**Key Domain Concepts**
- Double-entry bookkeeping (every debit has a credit)
- Ledger immutability — records are never deleted, only corrected via reversal entries
- Idempotency keys — retrying a payment must never charge twice
- KYC/AML — Know Your Customer / Anti-Money Laundering regulatory obligations
- Settlement vs authorization — a payment can be authorized but not yet settled
- Reconciliation — ensuring internal records match external (bank, gateway) records
- Proration — calculating partial billing for mid-cycle changes

**Typical Roles in Exercises**
- Backend Engineer on the Payments Team
- Platform Engineer on the Core Banking Squad
- Software Engineer on the Fraud & Risk Team

**Real Failure Modes**
- Double charges due to non-idempotent retry logic
- Negative balances due to race conditions on concurrent withdrawals
- Wrong proration formula causing overbilling on plan upgrades
- Audit trail gaps making regulatory reporting impossible
- Ledger inconsistency between services due to eventual consistency misuse

**Best Practices to Surface**
- Idempotency on all write operations
- Optimistic locking or database-level constraints for concurrent balance updates
- Append-only ledger design
- Separate authorization and capture flows
- Full audit trail with actor, timestamp, and before/after state

**Example Scenarios (by mode)**
- *Micro-feat*: Implement a wallet top-up flow with idempotency and ledger entry generation
- *Refactoring*: Untangle a billing service where discount logic, tax, and proration are all in one function
- *Debugging*: A refund service is issuing wrong amounts for partial returns on multi-item orders

---

## 2. E-commerce

**What this sector is about**: Selling goods at scale. Business rules are numerous, interacting, and constantly changing.

**Key Domain Concepts**
- Cart lifecycle — draft → active → checkout → abandoned/converted
- Inventory reservation vs decrement — reserve at add-to-cart, decrement at payment
- Stacked promotions — multiple discount rules that may conflict or compound
- Fulfillment states — pending → picked → packed → shipped → delivered → returned
- Return merchandise authorization (RMA)
- Marketplace vs direct — platform takes commission, seller manages inventory

**Typical Roles in Exercises**
- Backend Engineer on the Checkout Team
- Platform Engineer on the Catalog & Pricing Squad
- Software Engineer on the Fulfillment Team

**Real Failure Modes**
- Overselling due to inventory not being reserved at cart-add
- Promotions stacking incorrectly (e.g., percentage discount applied after fixed discount)
- Order status getting stuck due to missing state transition guards
- Tax calculation wrong for cross-region orders
- Flash sale logic not handling race conditions under load

**Best Practices to Surface**
- Pessimistic locking for inventory during checkout
- State machine pattern for order and fulfillment lifecycle
- Separating pricing calculation from cart persistence
- Idempotent order creation

**Example Scenarios**
- *Micro-feat*: Build a promotion engine that applies stacked discounts with priority rules
- *Refactoring*: Clean up an order service where fulfillment, payment, and notification logic are entangled
- *Debugging*: Inventory goes negative during flash sales — find the race condition

---

## 3. SaaS / B2B Platform

**What this sector is about**: Multi-tenant software sold as a subscription. The system must serve many customers simultaneously while keeping their data isolated.

**Key Domain Concepts**
- Tenant isolation — customer A must never see customer B's data
- Subscription lifecycle — trial → active → past_due → canceled → reactivated
- Seat-based vs usage-based billing
- Feature flags and plan entitlements — which features each plan unlocks
- Churn signals — usage patterns that predict cancellation
- Webhook delivery — notifying customers of events reliably

**Typical Roles in Exercises**
- Backend Engineer on the Billing Team
- Platform Engineer on the Multi-Tenancy Infrastructure Squad
- Software Engineer on the Integrations Team

**Real Failure Modes**
- Tenant data leakage via missing WHERE clauses in shared-schema databases
- Subscription status not updating correctly after payment failures
- Feature access not revoked after downgrade
- Webhook delivery failures causing customers to miss critical events
- Usage metering miscounting due to race conditions in event aggregation

**Best Practices to Surface**
- Row-level security or tenant scoping at the query layer
- Idempotent webhook delivery with retry + deduplication
- Entitlement checks decoupled from feature code
- Event-driven subscription state machine

**Example Scenarios**
- *Micro-feat*: Build a usage meter that tracks API calls per tenant per billing period and blocks over-quota requests
- *Refactoring*: Restructure a permissions system where plan checks are scattered across 12 different controllers
- *Debugging*: Users on the free plan are accessing paid features after an upgrade/downgrade sequence

---

## 4. EdTech

**What this sector is about**: Enabling learning at scale. Progress, access, and completion rules are core domain logic.

**Key Domain Concepts**
- Learning path — ordered or adaptive sequence of content units
- Prerequisites — content gating based on prior completion
- Mastery threshold — minimum score to unlock next content
- Cohort — a group of learners moving through content together on a schedule
- Certificate issuance — triggered by completion of defined criteria
- Spaced repetition — content resurfaces based on forgetting curves
- Instructor vs learner roles — different views, permissions, and actions

**Typical Roles in Exercises**
- Backend Engineer on the Learning Experience Team
- Platform Engineer on the Cohort Management Squad
- Software Engineer on the Assessment Team

**Real Failure Modes**
- Content unlocking before prerequisites are truly completed (race condition on async grade saving)
- Certificates issued when not all requirements are met
- Learner progress lost due to non-idempotent progress-saving logic
- Cohort enrollment not enforcing seat limits
- Instructor making edits that affect in-progress learner state

**Best Practices to Surface**
- State machine for learner progress lifecycle
- Idempotent progress recording
- Separation between content access rules and content delivery
- Audit trail for grade changes

**Example Scenarios**
- *Micro-feat*: Build a prerequisite engine that gates content access based on completion and score thresholds
- *Refactoring*: Untangle a course completion handler that checks scores, issues certificates, and sends emails in one function
- *Debugging*: Learners are receiving certificates before completing all required modules

---

## 5. HealthTech

**What this sector is about**: Software in medical contexts where errors have human consequences. Compliance, access control, and data accuracy are critical.

**Key Domain Concepts**
- EHR (Electronic Health Record) — patient medical history, owned by the patient
- Consent management — patient must authorize who can view their records
- Role-based clinical access — doctors, nurses, admins have different access scopes
- Referral workflow — GP refers to specialist, record must transfer with audit
- Appointment lifecycle — requested → confirmed → checked-in → completed → billed
- HL7 / FHIR — health data interchange standards
- Data residency — patient data may be legally restricted to a specific country

**Typical Roles in Exercises**
- Backend Engineer on the Patient Records Team
- Platform Engineer on the Scheduling & Referrals Squad
- Software Engineer on the Compliance Team

**Real Failure Modes**
- Unauthorized record access due to missing consent check
- Appointment double-booking due to race condition on slot reservation
- Referral records not transferring completely between providers
- Audit log missing actor or timestamp fields
- Patient data exported to wrong region

**Best Practices to Surface**
- Consent-first access model — always check before returning records
- Immutable audit trail with actor, action, timestamp, and resource ID
- Least-privilege role design
- Idempotent appointment booking

**Example Scenarios**
- *Micro-feat*: Build an appointment booking system with conflict detection and consent-gated record access
- *Refactoring*: Clean up a records access module where consent checking is inconsistently applied
- *Debugging*: Patients are seeing each other's appointment history due to a tenancy bug

---

## 6. Cybersecurity / IAM

**What this sector is about**: Protecting systems, data, and identities. Logic errors here are security vulnerabilities.

**Key Domain Concepts**
- Authentication vs authorization — proving who you are vs what you're allowed to do
- OAuth 2.0 / OIDC — token-based delegation flows
- Token lifecycle — issuance, refresh, revocation, expiry
- Permission inheritance — roles inherit from parent roles; groups inherit from parent groups
- Audit logging — who did what, when, and to what resource
- Threat detection — rules-based or ML-based identification of suspicious patterns
- Zero trust — never trust, always verify, regardless of network location

**Typical Roles in Exercises**
- Security Engineer on the IAM Platform Team
- Backend Engineer on the Threat Detection Squad
- Platform Engineer on the Identity Services Team

**Real Failure Modes**
- Privilege escalation via role inheritance loop
- Token not invalidated after logout (missing revocation list check)
- Audit log missing sensitive actions (authorization decisions, admin operations)
- Detection rule producing too many false positives, causing alert fatigue
- IDOR (Insecure Direct Object Reference) — user accesses another user's resource by changing an ID

**Best Practices to Surface**
- Defense in depth — authorization checked at multiple layers
- Token revocation list with fast lookup
- Immutable, append-only audit logs
- Principle of least privilege in role design
- Input validation at every trust boundary

**Example Scenarios**
- *Micro-feat*: Build a token revocation system that invalidates all sessions for a user on account compromise
- *Refactoring*: Restructure a permission check system that mixes authentication logic with authorization logic
- *Debugging*: A role inheritance system allows users to escalate their own privileges

---

## 7. DevOps / Platform Engineering

**What this sector is about**: Making software delivery fast, reliable, and safe. The "product" is the developer experience and system reliability.

**Key Domain Concepts**
- CI/CD pipeline — automated path from commit to production
- Infrastructure-as-Code (IaC) — environments defined in version-controlled config
- Blue/green and canary deployments — risk-controlled rollout strategies
- SLO / SLA / SLI — service level objectives, agreements, and indicators
- On-call and incident response — who gets paged, what they do, how it's tracked
- Cost optimization — cloud resource efficiency, rightsizing, reserved vs on-demand
- Feature flags — decoupling deployment from release

**Typical Roles in Exercises**
- Platform Engineer on the Developer Experience Team
- Site Reliability Engineer (SRE) on the Reliability Squad
- DevOps Engineer on the Infrastructure Team

**Real Failure Modes**
- Deployment pipeline with no rollback mechanism
- Infrastructure drift — live state no longer matches IaC definition
- Alert rules that fire too broadly, causing on-call fatigue
- Cost overrun due to auto-scaling without spend caps
- Feature flag system that doesn't clean up stale flags

**Best Practices to Surface**
- Immutable infrastructure — replace don't patch
- Pipeline stages: build → test → security scan → deploy → verify
- Automated rollback on health check failure
- Cost tagging and budget alerts
- SLO-based alerting (symptom-based, not cause-based)

**Example Scenarios**
- *Micro-feat*: Build a deployment gate that checks health metrics before promoting to next stage
- *Refactoring*: Restructure a deployment script that does provisioning, migration, and notification in one bash file
- *Debugging*: A canary deployment is routing 100% of traffic despite the flag being set to 10%

---

## 8. Data Engineering

**What this sector is about**: Moving and transforming data reliably at scale. Correctness, freshness, and lineage are the core quality dimensions.

**Key Domain Concepts**
- ETL / ELT — Extract, Transform, Load (or Load then Transform)
- Schema evolution — adding/removing/renaming columns without breaking consumers
- Data quality checks — completeness, uniqueness, referential integrity, freshness
- Idempotent pipelines — rerunning produces the same result
- Late-arriving data — events that arrive out of order or delayed
- Data lineage — tracking where data came from and how it was transformed
- Partitioning — organizing data by date/region for query efficiency

**Typical Roles in Exercises**
- Data Engineer on the Analytics Platform Team
- Backend Engineer on the Event Streaming Squad
- Platform Engineer on the Data Infrastructure Team

**Real Failure Modes**
- Pipeline re-run causes duplicate records due to non-idempotent inserts
- Schema change in upstream source breaks downstream consumer silently
- Late-arriving events not included in aggregations
- Data quality issue not caught until it surfaces in a business report
- Partition explosion due to high-cardinality partition key

**Best Practices to Surface**
- Idempotent writes (upsert or deduplicate on natural key)
- Schema registry for contract enforcement between producers and consumers
- Data quality assertions at pipeline entry and exit
- Watermarks for handling late-arriving events
- Partition pruning for query performance

**Example Scenarios**
- *Micro-feat*: Build a data quality check runner that validates completeness, uniqueness, and freshness for a daily ingestion job
- *Refactoring*: Clean up a pipeline that mixes extraction, transformation, and loading in a single monolithic function
- *Debugging*: A daily report shows duplicate revenue figures after a pipeline re-run

---

## 9. Logistics / Last-Mile

**What this sector is about**: Getting physical things from A to B on time. SLA compliance, routing efficiency, and real-world unpredictability are central.

**Key Domain Concepts**
- Shipment lifecycle — created → picked up → in transit → out for delivery → delivered / failed
- Route optimization — most efficient sequence of stops given constraints
- SLA / delivery promise — committed delivery window, breach triggers escalation
- Proof of delivery (POD) — confirmation that delivery was completed
- Exception handling — failed delivery attempts, address issues, damaged goods
- Capacity constraints — vehicle weight, volume, number of stops
- Hub-and-spoke vs direct routing — aggregation point vs point-to-point

**Typical Roles in Exercises**
- Backend Engineer on the Shipment Tracking Team
- Platform Engineer on the Route Optimization Squad
- Software Engineer on the Driver Operations Team

**Real Failure Modes**
- Shipment status not updating correctly after failed delivery attempt
- SLA breach not triggering escalation because of timezone handling bug
- Driver assigned more stops than vehicle capacity allows
- POD recorded but shipment status not updated
- Route recalculation not accounting for already-completed stops

**Best Practices to Surface**
- State machine for shipment lifecycle
- Idempotent status updates (retrying a status update must be safe)
- SLA monitoring with timezone-aware deadline calculation
- Immutable delivery event log

**Example Scenarios**
- *Micro-feat*: Build an SLA monitoring service that detects at-risk shipments and triggers escalation before breach
- *Refactoring*: Restructure a route assignment module that handles capacity, priority, and driver scheduling in one class
- *Debugging*: Shipments are not being marked as failed after 3 unsuccessful delivery attempts

---

## 10. HR Tech

**What this sector is about**: Managing the employment lifecycle. Payroll errors have direct human impact; compliance failures carry legal risk.

**Key Domain Concepts**
- Payroll cycle — monthly/biweekly calculation of gross-to-net pay
- Leave management — accrual, approval, balance, carryover rules
- Org hierarchy — reporting lines, cost centers, headcount planning
- Performance cycle — goal setting, mid-year review, annual review, rating normalization
- Compensation banding — salary ranges by level and geography
- Offboarding — access revocation, final pay calculation, asset return

**Typical Roles in Exercises**
- Backend Engineer on the Payroll Engine Team
- Platform Engineer on the People Data Squad
- Software Engineer on the Leave Management Team

**Real Failure Modes**
- Leave balance going negative due to missing accrual cap logic
- Payroll running twice due to non-idempotent payroll trigger
- Wrong tax bracket applied due to incorrect income period normalization
- Manager approval bypassed due to org hierarchy not being enforced
- Terminated employee retaining system access after offboarding

**Best Practices to Surface**
- Idempotent payroll runs with run ID deduplication
- Immutable payroll records (corrections via reversal + reissue, not edits)
- Org hierarchy traversal for approval chains
- Audit trail on all compensation and leave changes

**Example Scenarios**
- *Micro-feat*: Build a leave accrual engine that handles monthly accrual with carryover caps and probation period exclusions
- *Refactoring*: Clean up a payroll calculator where tax logic, deductions, and net pay are computed in one entangled function
- *Debugging*: Employees are accruing leave during their probation period when they shouldn't be

---

## 11. LegalTech

**What this sector is about**: Digitizing legal workflows where precision, audit, and deadline management are non-negotiable.

**Key Domain Concepts**
- Contract lifecycle — draft → review → negotiation → execution → expiry/renewal
- Clause library — reusable, versioned standard clauses
- Approval workflow — multi-party sign-off with defined escalation paths
- Obligation tracking — commitments made in contracts with deadlines
- Matter management — legal case or project with tasks, documents, and parties
- Deadline calendaring — statute of limitations, filing deadlines, notice periods

**Typical Roles in Exercises**
- Backend Engineer on the Contract Management Team
- Platform Engineer on the Workflow Automation Squad

**Real Failure Modes**
- Contract expiry not triggering renewal notification
- Approval workflow bypassed when a step is skipped in code
- Obligation deadline missed because timezone was not normalized
- Wrong version of a clause used in a finalized contract
- Audit trail missing who approved a specific contract version

**Example Scenarios**
- *Micro-feat*: Build a contract deadline tracker that calculates notice periods and sends escalating alerts
- *Debugging*: An approval workflow is allowing contracts to be executed without all required signatures

---

## 12. AdTech

**What this sector is about**: Buying and selling digital advertising programmatically. Speed, fairness, and financial accuracy are paramount.

**Key Domain Concepts**
- Campaign lifecycle — draft → active → paused → ended → archived
- Budget pacing — spending budget evenly (or aggressively) over a campaign period
- Bid logic — how much to bid in an auction given targeting and budget remaining
- Impression tracking — counting ad views with deduplication
- Attribution — crediting a conversion to the correct ad touchpoint
- Click fraud / bot traffic — invalid traffic that wastes advertiser budget

**Typical Roles in Exercises**
- Backend Engineer on the Campaign Management Team
- Platform Engineer on the Bidding Infrastructure Squad

**Real Failure Modes**
- Budget overspend due to race condition in spend tracking
- Attribution giving credit to wrong campaign due to last-touch vs first-touch mismatch
- Impression deduplication failure inflating reported metrics
- Campaign not pausing when budget is exhausted

**Example Scenarios**
- *Micro-feat*: Build a budget pacing engine that distributes daily spend limits across hours with real-time enforcement
- *Debugging*: A campaign is overspending its daily budget due to a concurrency bug in the spend counter

---

## 13. Gaming / GameFi

**What this sector is about**: Interactive systems where fairness, economy balance, and real-time performance matter.

**Key Domain Concepts**
- Game economy — virtual currency, item scarcity, inflation control
- Matchmaking — grouping players by skill, latency, and wait time
- Virtual asset ownership — NFT or non-NFT digital items with provenance
- Anti-cheat — detecting and responding to rule violations
- Leaderboard — ranking system with tie-breaking and recency considerations
- Session state — what the server knows about an active game session

**Typical Roles in Exercises**
- Backend Engineer on the Game Economy Team
- Platform Engineer on the Matchmaking Squad
- Software Engineer on the Anti-Cheat Team

**Real Failure Modes**
- Currency duplication exploit due to non-idempotent trade logic
- Matchmaking creating unfair skill gaps due to wrong rating calculation
- Leaderboard manipulation via fake scores not being validated
- Session state desync causing client and server to disagree on game state

**Example Scenarios**
- *Micro-feat*: Build a virtual currency transfer system with idempotency and fraud detection rules
- *Debugging*: Players are duplicating in-game currency by rapidly retrying a trade endpoint

---

## 14. Supply Chain

**What this sector is about**: Managing the flow of goods from supplier to customer across complex networks.

**Key Domain Concepts**
- Purchase order lifecycle — draft → sent → confirmed → received → invoiced → paid
- Demand forecasting — predicting future inventory needs from historical patterns
- Reorder point — minimum stock level that triggers a new purchase order
- Supplier evaluation — lead time, quality rate, pricing, reliability scoring
- Bill of materials (BOM) — components required to produce a finished good
- Incoterms — international trade terms defining responsibility at each shipment stage

**Example Scenarios**
- *Micro-feat*: Build a reorder trigger system that monitors stock levels and generates purchase orders when thresholds are breached
- *Debugging*: Purchase orders are being duplicated for the same low-stock SKU on concurrent inventory checks

---

## 15. Insurance

**What this sector is about**: Pricing and managing risk. Underwriting rules, claims accuracy, and regulatory compliance are central.

**Key Domain Concepts**
- Policy lifecycle — quote → bind → active → lapsed → renewed / canceled
- Underwriting — evaluating risk to determine premium and coverage terms
- Claims adjudication — evaluating and approving/denying claims
- Actuarial calculation — statistical modeling of expected loss
- Reinsurance — insurers transferring risk to other insurers
- Subrogation — recovering paid claims from liable third parties

**Example Scenarios**
- *Micro-feat*: Build a claims eligibility checker that validates coverage, deductible status, and policy active state before approving a claim
- *Debugging*: Policy renewals are lapsing incorrectly due to a timezone bug in the expiry check

---

## 16. GovTech

**What this sector is about**: Public-sector systems where transparency, accessibility, and compliance are legally mandated.

**Key Domain Concepts**
- Permit workflow — application → review → approval/rejection → issuance
- Public service eligibility — rule-based determination of who qualifies
- Regulatory reporting — structured submissions to government bodies on schedule
- Audit and transparency — all decisions must be explainable and logged
- Accessibility — systems must meet WCAG standards
- Data sovereignty — citizen data may have strict residency requirements

**Example Scenarios**
- *Micro-feat*: Build a permit application workflow engine with multi-step approval, rejection reasons, and audit logging
- *Debugging*: An eligibility checker is approving applications that should fail due to incorrect rule ordering

---

## 17. AgriTech

**What this sector is about**: Applying software to agriculture — where weather, biology, and supply chains interact.

**Key Domain Concepts**
- Crop calendar — planting, growth stages, and harvest scheduling
- Yield forecasting — predicted output based on weather, soil, and inputs
- Input management — tracking seeds, fertilizer, water, and pesticide usage
- Market linkage — connecting farmers to buyers with price discovery
- Weather event handling — system behavior when conditions affect operations

**Example Scenarios**
- *Micro-feat*: Build a crop schedule generator that accounts for planting windows, frost risk periods, and labor availability
- *Debugging*: Yield forecasts are producing negative values for edge-case weather input combinations

---

## 18. Media / Content Tech

**What this sector is about**: Publishing, distributing, and monetizing digital content at scale.

**Key Domain Concepts**
- Content lifecycle — draft → review → published → archived / taken down
- Content moderation — human + automated review for policy violations
- Rights management — who owns what content, in which territories, on which platforms
- Recommendation engine — surfacing relevant content to the right user
- Paywall / access gates — content restricted by subscription or purchase
- Creator monetization — revenue split between platform and creator

**Example Scenarios**
- *Micro-feat*: Build a content access gate that checks subscription status, geography, and content rating before serving
- *Debugging*: Content is appearing in recommendation feeds after being taken down due to a caching layer not being invalidated