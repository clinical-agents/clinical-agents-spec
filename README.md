# CAS — Clinical Agent Specification

An open specification and reference implementations for building, integrating, evaluating, and operating AI agents in clinical environments.

## Vision

Enable every healthcare organization to adopt AI agents safely, efficiently, and independently of technology vendors.

## Goals

- Simplify AI agent adoption for clinics.
- Reduce the cost and complexity of clinical AI integration.
- Enable interoperability between agents, EHRs, and healthcare systems.
- Make clinical AI behavior transparent, auditable, and measurable.
- Enable healthcare organizations to retain control over their data, workflows, and AI infrastructure.
- Create a reusable ecosystem of clinical agents, tools, and workflows.
- Accelerate the development and validation of clinical AI applications.

## Principles

| Principle | Description |
|---|---|
| **Open source** | Specifications, reference implementations, and development tools are publicly available. |
| **Transparent** | Agent capabilities, limitations, permissions, and actions are inspectable. |
| **Vendor independent** | Organizations can replace models, infrastructure, and service providers. |
| **Implementation agnostic** | No mandatory programming language, framework, or runtime. |
| **Simple by design** | Minimize abstractions, dependencies, and integration requirements. |
| **Standards first** | Reuse existing standards wherever possible. |
| **Composable** | Agents, tools, policies, and workflows can be independently developed and combined. |
| **Declarative** | Agent capabilities, requirements, and constraints can be described in machine-readable formats. |
| **Safe by default** | Clinical risks and unintended actions are explicitly addressed. |
| **Human oversight** | Healthcare professionals retain appropriate control over clinical decisions and actions. |
| **Least privilege** | Agents receive only the permissions and data required for their tasks. |
| **Privacy by design** | Minimize unnecessary exposure, transmission, and retention of patient data. |
| **Auditable** | Significant agent actions and their context can be traced and reviewed. |
| **Evaluable** | Agent performance, safety, and reliability can be systematically assessed. |
| **Deployment independent** | Support cloud, on-premises, hybrid, and isolated environments. |
| **Incremental adoption** | Organizations can start with a single use case and gradually expand. |

## Target audience

- Healthcare organizations and clinics
- Healthcare professionals
- Clinical AI application developers
- EHR and healthcare software vendors
- AI model and infrastructure providers
- Clinical researchers and quality assurance teams

## Scope

The specification defines how clinical AI agents are described, integrated, authorized, executed, supervised, and evaluated.

### 1. Agent definition

- Identity and version
- Intended purpose
- Supported clinical use cases
- Capabilities and limitations
- Input and output schemas
- Required clinical context
- Required tools and permissions
- Model requirements
- Human oversight requirements

### 2. Clinical context

- Patient and encounter context
- Practitioner and organization context
- Clinical data requirements
- Data retrieval and filtering
- Data provenance and freshness
- Context minimization
- Missing and conflicting information handling

### 3. Tools and interoperability

- Tool discovery and invocation
- EHR integration
- Clinical terminology services
- External knowledge sources
- Agent-to-agent communication
- Structured clinical outputs
- Error handling and recovery

### 4. Identity and authorization

- Agent identity
- User identity
- Delegated authorization
- Organization and tenant boundaries
- Patient-level access control
- Tool-level permissions
- Purpose of use
- Consent enforcement
- Credential lifecycle

### 5. Execution and workflows

- Synchronous and asynchronous execution
- Event-driven invocation
- Declarative workflows
- State management
- Long-running tasks
- Human-in-the-loop interactions
- Cancellation and recovery
- Retry and idempotency policies
- Resource and cost limits

### 6. Clinical safety

- Intended-use boundaries
- Risk classification
- Action restrictions
- Mandatory approval policies
- Deterministic validation
- Evidence and source attribution
- Uncertainty and abstention
- Escalation to healthcare professionals
- Failure and fallback behavior

### 7. Observability and audit

- Execution traces
- Tool calls and results
- Model and configuration versions
- Clinical data provenance
- Human approvals and overrides
- Audit events
- Performance and cost metrics
- Privacy-aware logging

### 8. Evaluation and quality assurance

- Evaluation datasets
- Clinical test scenarios
- Expected outcomes
- Safety and authorization tests
- Regression testing
- Model comparison
- Continuous evaluation
- Production monitoring

### 9. Lifecycle and governance

- Agent packaging and distribution
- Agent discovery
- Versioning and compatibility
- Deployment configuration
- Organizational policies
- Approval and activation
- Updates and rollback
- Suspension and decommissioning

## Existing standards

CAS should reuse existing standards and introduce new abstractions only where necessary.

| Area | Candidate standards |
|---|---|
| Clinical data | HL7 FHIR |
| Clinical application integration | SMART on FHIR |
| Clinical decision support | CDS Hooks |
| Clinical knowledge | CQL, FHIR Clinical Reasoning |
| Tool integration | MCP |
| Agent interoperability | A2A |
| Authentication | OpenID Connect |
| Authorization | OAuth 2.0 |
| API contracts | OpenAPI, JSON Schema |
| Events | CloudEvents |
| Observability | OpenTelemetry |
| Clinical terminology | SNOMED CT, LOINC, ICD, UCUM |
| Audit and provenance | FHIR AuditEvent, Provenance |

## Deliverables

| Component | Purpose |
|---|---|
| **CAS Specification** | Normative definitions, contracts, and behavioral requirements. |
| **CAS SDK** | Libraries for developing compatible clinical agents. |
| **CAS Runtime** | Reference implementation for executing clinical agents. |
| **CAS Gateway** | Integration with healthcare systems and external tools. |
| **CAS Registry** | Discovery and distribution of agents, tools, and workflows. |
| **CAS Evaluator** | Clinical evaluation and regression testing. |
| **CAS Inspector** | Development, debugging, and execution inspection. |
| **CAS Conformance Suite** | Automated verification of specification compliance. |
| **CAS Examples** | Reference agents, workflows, and integration examples. |

## Non-goals

- Building a complete EHR.
- Developing foundation models.
- Replacing existing healthcare interoperability standards.
- Mandating a specific AI architecture or agent framework.
- Requiring a centralized infrastructure provider.
- Defining universal clinical guidelines.
- Guaranteeing clinical correctness through specification compliance.
- Replacing regulatory approval or organizational clinical governance.

## Reference use cases

| Use case | Agent responsibility |
|---|---|
| Clinical scribe | Generate draft clinical documentation from consultations. |
| Patient summary | Prepare a structured, source-linked patient summary. |
| Pre-visit preparation | Identify relevant history and missing information before an appointment. |
| Clinical documentation review | Detect inconsistencies and incomplete documentation. |
| Referral assistant | Prepare referral documents for clinician approval. |
| Patient communication | Draft responses to patient inquiries. |
| Clinical coding | Suggest diagnosis and procedure codes for review. |
| Care gap detection | Identify potential gaps against configured clinical guidelines. |
| Administrative automation | Assist with scheduling, forms, and operational tasks. |
| Clinical research | Identify potentially eligible patients under authorized research protocols. |
