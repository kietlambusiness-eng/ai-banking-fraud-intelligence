# Platform Workflow — AI Banking Fraud Intelligence

**Status:** Proposed workflow  
**Scope:** Risk Intelligence Agent + Financial Security Agent  
**Principle:** The platform provides evidence-based risk intelligence and controlled recommendations. The bank retains authority over payment approval, holds, restrictions and execution.

## 1. High-level architecture

```mermaid
flowchart TD
    A[Bank channels and systems] --> B[API Gateway / Integration Layer]
    B --> C[Event Validation and Normalisation]
    C --> D[Identity, Consent and Data-Access Controls]
    D --> E[Orchestration Layer]

    E --> R[Risk Intelligence Agent]
    E --> F[Financial Security Agent]

    R --> R1[Sender Assessment]
    R --> R2[Receiver Assessment]
    R --> R3[Transaction Behaviour]
    R --> R4[Device and Session]
    R --> R5[Identity and Deepfake Signals]
    R --> R6[Communication Signals]
    R --> R7[Fraud Network Graph]
    R1 --> R8[Risk Evidence and Assessment]
    R2 --> R8
    R3 --> R8
    R4 --> R8
    R5 --> R8
    R6 --> R8
    R7 --> R8

    F --> F1[Payment Instruction Verification]
    F --> F2[Beneficiary and Invoice Controls]
    F --> F3[Financial and Cash-flow Analysis]
    F --> F4[Company and Project Exposure]
    F --> F5[Limits, Approvals and Policy Checks]
    F1 --> F6[Financial Security Assessment]
    F2 --> F6
    F3 --> F6
    F4 --> F6
    F5 --> F6

    R8 --> G[Decision Orchestrator]
    F6 --> G
    G --> H[Explainable Decision Package]
    H --> I[Bank Policy / Human Authorisation]
    I --> J[Payment System or Case Management]
    J --> K[Post-transaction Monitoring]
    K --> L[Investigation Feedback and Model Governance]
    L --> R
    L --> F
```

## 2. Agent responsibilities and boundaries

### Agent A — Risk Intelligence

**Question answered:** How risky are the parties, transaction, identities, devices, communications and connected network based on the evidence available?

Inputs:
- Sender and receiver account profiles and permitted history.
- Transaction metadata and behavioural baselines.
- Device, session and authentication signals.
- Identity verification and liveness results from authorised providers.
- Communication metadata, URLs, email headers and payment instructions.
- Permitted fraud indicators and graph relationships.

Processing:
1. Validate input completeness, source and timestamp.
2. Assess sender and receiver independently.
3. Compare transaction with historical behaviour and relevant baselines.
4. Analyse device, session and identity assurance.
5. Inspect communication and payment-instruction signals.
6. Query graph relationships for connected accounts, devices and beneficiaries.
7. Correlate signals, remove duplicates and identify contradictory evidence.
8. Produce an explainable assessment.

Outputs:
- Sender risk assessment.
- Receiver risk assessment.
- Transaction risk assessment.
- Identity/session assurance.
- Network findings and related entities.
- Evidence list, source, freshness and confidence.
- Recommended next action and reason codes.

The agent must not label a person a fraudster based on one anomaly or an unverified association. A risk score is not a fraud probability unless separately calibrated and validated.

### Agent B — Financial Security

**Question answered:** Is the payment instruction, beneficiary, financial exposure and approval process financially safe and consistent with authorised controls?

Inputs:
- Payment request, amount, currency and purpose.
- Beneficiary details and verified change history.
- Invoice, contract, purchase order and supporting documents.
- Approval matrix, limits and segregation-of-duties rules.
- Available company financial data and project budgets.
- Cash-flow, liquidity and exposure data where authorised.

Processing:
1. Verify the payment request against the authenticated source workflow.
2. Compare beneficiary details with approved records.
3. Detect changed account details, invoice anomalies and duplicate payments.
4. Match amount, currency, purpose and supporting documents.
5. Check approval limits, dual-control requirements and policy constraints.
6. Assess financial exposure and relevant company/project indicators.
7. Identify missing documents, inconsistent figures and unusual payment timing.
8. Produce an explainable financial-security assessment.

Outputs:
- Payment instruction verification status.
- Beneficiary verification status.
- Invoice/document consistency findings.
- Approval and policy-control status.
- Financial exposure and relevant indicators.
- Exceptions, missing evidence and recommended controls.

This agent must never execute, approve or change a payment or beneficiary solely because an email, chat message or invoice requests it. Payment execution remains within the bank's authenticated payment workflow and approval controls.

## 3. Transaction workflow — step by step

| Step | Component | Action | Output |
|---|---|---|---|
| 1 | Bank channel | Receive transaction initiation or payment event | Transaction event |
| 2 | API gateway | Authenticate source, validate schema and apply rate limits | Validated request |
| 3 | Data controls | Check permissions, consent/legal basis, data minimisation and access policy | Permitted data scope |
| 4 | Normalisation | Standardise identifiers, currency, timestamps and event format | Canonical transaction record |
| 5 | Orchestrator | Create a traceable assessment case and route required data | Agent tasks |
| 6 | Risk Intelligence | Assess sender, receiver, transaction, identity, device, communication and network | Risk assessment |
| 7 | Financial Security | Verify payment instruction, beneficiary, documents, approvals and exposure | Financial-security assessment |
| 8 | Correlation | Join agent outputs by transaction/case ID; check conflicts and missing evidence | Combined evidence package |
| 9 | Decision orchestrator | Apply bank policy, hard-stop controls and decision thresholds | Recommendation |
| 10 | Bank authorisation | Route to automated bank rules or authorised human reviewer | Authorised bank decision |
| 11 | Payment system | Execute, reject, pause or return for verification only through existing authorised systems | Payment status |
| 12 | Monitoring | Monitor onward transfers, account behaviour and post-payment exceptions | Follow-up alerts |
| 13 | Case management | Record evidence, reviewer action, rationale and outcome | Auditable case record |
| 14 | Governance | Feed confirmed outcomes into evaluation and controlled model updates | Validated feedback |

## 4. Decision and escalation flow

```mermaid
flowchart TD
    A[Agent assessments complete] --> B{Mandatory control failure?}
    B -->|Yes| C[Apply bank-defined hard stop]
    B -->|No| D{Evidence sufficient?}
    D -->|No| E[Request verification or escalate]
    D -->|Yes| F{Risk and financial controls acceptable?}
    F -->|Yes| G[Recommend proceed]
    F -->|Uncertain / elevated| H[Pause where authorised and human review]
    F -->|Severe / confirmed issue| I[Recommend restriction or investigation]
    C --> J[Bank-authorised decision]
    E --> J
    G --> J
    H --> J
    I --> J
    J --> K[Record rationale and audit trail]
    K --> L[Monitor outcome]
```

Decision meanings:
- **Proceed:** available evidence meets configured controls; this is not a guarantee of safety.
- **Verify:** obtain missing or independently verified information.
- **Pause:** temporary hold only where the bank's rules and authority permit it.
- **Escalate:** route to a specialist or authorised reviewer.
- **Investigate:** open a case and preserve relevant evidence.
- **Restrict/block:** only under the bank's authority, policy and applicable law.

Hard-stop examples include confirmed sanctions matches, mandatory authentication failure, unauthorised beneficiary changes, confirmed identity mismatch, or missing mandatory approval. Each rule must be defined and maintained by the bank.

## 5. Example: high-value investment transfer

A company requests a large investment transfer to a beneficiary account.

1. The bank receives the request through its authenticated channel.
2. Risk Intelligence checks both sender and receiver, transaction deviation, device/session assurance and relevant network links.
3. Financial Security checks the signed investment agreement, beneficiary ownership, amount, currency, payment purpose, approval chain and any changed bank details.
4. The agents return separate findings. A high amount relative to the receiver's history is treated as an anomaly requiring verification, not proof of fraud.
5. The orchestrator checks mandatory controls and packages the evidence.
6. The bank decides whether to proceed, request verification, pause or escalate.
7. If authorised and approved, the existing bank payment system executes the transfer.
8. Post-payment monitoring checks whether funds move in ways inconsistent with the declared purpose or established patterns.

## 6. Core data contract between agents

Use a shared case identifier but keep each agent's assessment separate.

```json
{
  "case_id": "case_demo_001",
  "transaction_id": "txn_demo_001",
  "agent": "risk_intelligence",
  "assessment_timestamp": "ISO-8601",
  "overall_risk_score": 0,
  "risk_band": "low|medium|high|critical",
  "evidence": [
    {
      "signal": "new_beneficiary",
      "source": "authorised_bank_event",
      "observed_at": "ISO-8601",
      "verification_status": "verified|unverified|inferred",
      "confidence": 0.0,
      "explanation": "Beneficiary has not previously appeared in the permitted account history."
    }
  ],
  "missing_information": [],
  "recommended_action": "proceed|verify|pause|escalate|investigate",
  "human_review_required": false
}
```

For Financial Security, use the same envelope but set `agent` to `financial_security` and return payment-control, beneficiary, document, approval and exposure findings. Do not merge the two agents' scores into a single opaque score.

## 7. Required platform services

- **API and connector service:** bank APIs, identity providers and approved data sources.
- **Event bus:** reliable event delivery, retries and idempotency.
- **Identity and access service:** service authentication, RBAC, MFA and scoped permissions.
- **Orchestration service:** case creation, agent routing, timeout handling and correlation.
- **Agent services:** separately deployable Risk Intelligence and Financial Security services.
- **Evidence store:** encrypted source references, timestamps, hashes and access history.
- **Operational databases:** transaction/case records in PostgreSQL; relationship graph in a graph database where justified.
- **Policy engine:** versioned bank rules and mandatory controls.
- **Case management:** analyst queue, evidence review, disposition and audit trail.
- **Monitoring and governance:** latency, availability, false positives, drift, model versions and outcome feedback.

## 8. Security, reliability and governance requirements

- Encrypt data in transit and at rest; manage keys separately.
- Enforce least privilege, service-to-service authentication and tenant isolation.
- Apply data minimisation, retention limits and jurisdiction-specific access controls.
- Preserve source provenance, timestamps, model/rule versions and decision rationale.
- Use idempotency keys and durable event handling to prevent duplicate processing.
- Define fail-open/fail-closed behaviour per transaction type with the bank; never silently bypass mandatory controls.
- Provide human review, override reasons, appeals and auditability.
- Validate models using time-based backtesting, out-of-time tests and representative fraud/non-fraud samples.
- Measure precision, recall, false-positive rate, detection latency, calibration and performance by relevant customer segments.
- Do not train on live customer data without approved legal basis, security controls and governance.

## 9. MVP implementation sequence

1. **Foundation:** canonical transaction schema, API gateway, identity/access controls, audit logging and case IDs.
2. **Rule-based baseline:** sender, receiver and transaction features with explainable reason codes.
3. **Two-agent separation:** deploy Risk Intelligence and Financial Security independently with versioned output contracts.
4. **Decision orchestration:** policy checks, human-review queue and case evidence.
5. **Graph and device signals:** add only when authorised data and validated use cases are available.
6. **Backtesting:** test historical, synthetic and labelled cases; measure false positives and missed fraud.
7. **Pilot integration:** connect to a sandbox or approved bank test environment.
8. **Production readiness:** security assessment, resilience testing, monitoring, operational runbooks and bank sign-off.

**MVP boundary:** begin with transaction, sender, receiver, beneficiary and payment-instruction checks. Treat deepfake detection, cross-bank intelligence, broad company credibility scoring and predictive financial analysis as later integrations unless reliable authorised data and validation are available.
