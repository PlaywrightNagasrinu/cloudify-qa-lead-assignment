# QA Strategy and Quality Gate Framework for Lighthouse Workflow Delivery Pipeline

## Objective

The objective of this strategy is to ensure reliable, secure, and scalable delivery of workflow events from HubSpot to Xero through the Lighthouse platform. The strategy focuses on preventing data loss, duplicate invoice creation, transformation failures, authorization defects, and integration failures while enabling rapid delivery through automated quality gates.

---

## Test Pyramid

```text
                E2E Tests
           Critical User Flows
                   10%

            Integration Tests
       APIs, Lambda, SQS, Database
                   30%

               Unit Tests
    Business Logic, Filters, Mapping
                   60%
```

The majority of testing effort should be focused on unit tests because they provide fast feedback and are inexpensive to maintain. Integration tests validate interactions between services, while E2E tests are reserved for critical customer journeys.

---

## Unit Testing Scope

### Payload Transformation

Function:

```js
transformDealToInvoice()
```

Coverage:

* Deal name trimming
* Date conversion
* Company validation
* Currency validation
* Quantity defaulting
* Price precision
* Description validation

### CEL Filter Evaluation

Function:

```js
evaluateFilter()
```

Coverage:

* Valid European Closed Won deal
* Invalid stage
* Empty line items
* Non-European region
* Missing fields
* Null values

## Unit Testing Execution

Unit tests run during Pull Request validation through GitHub Actions using Vitest.

---

## Integration Testing Scope

Validate interactions between:

```text
HubSpot Event
↓
Transformation
↓
SQS Queue
↓
Lambda
↓
Xero API
```

External services are stubbed or mocked.

Coverage:

* Queue message creation
* Retry logic
* Dead Letter Queue handling
* OAuth token expiration
* Workflow re-run behavior
* Authorization controls

## Integration Testing Execution

Integration tests execute after successful unit tests.

Because SST resource bindings are required, integration tests are executed using:

```bash
sst bind vitest run
```

---

## End-to-End Testing Scope

Validate critical business workflows.

Example:

```text
Create HubSpot Deal
↓
Move Deal to Closed Won
↓
Workflow Triggered
↓
Invoice Created in Xero
```

Tool:

* Playwright

## End-to-End Execution

Executed in Staging before Production deployment.

---

## Quality Gates

## Before Staging

| Gate                   | Owner         |
| ---------------------- | ------------- |
| Pull Request Review    | Engineer      |
| Unit Tests Pass        | Engineer      |
| Integration Tests Pass | Engineer      |
| Coverage Threshold Met | QA Lead       |
| Security Scan Pass     | Platform Team |

### Before Staging Requirements

* Unit Test Pass Rate = 100%
* Integration Test Pass Rate = 100%
* Coverage ≥ 80%

---

## Before Production

| Gate                    | Owner   |
| ----------------------- | ------- |
| Smoke Tests Pass        | QA      |
| Critical E2E Tests Pass | QA      |
| Defect Review Complete  | QA Lead |
| Release Approval        | QA Lead |

### Before Production Requirements

* No open Critical defects
* Smoke tests successful
* Monitoring enabled
* Rollback plan documented

---

## Coverage Standards

### Platform Squad

Current maturity is highest.

Target:

* Unit Coverage ≥ 85%
* Integration Coverage ≥ 75%

## Apps Squad

Target:

* Unit Coverage ≥ 70%
* Integration Coverage ≥ 50%

## Custom Integrations Squad

Current maturity is lowest.

Initial target:

* Basic CI pipeline
* Smoke test coverage
* Unit Coverage ≥ 50%

Coverage requirements should increase gradually as projects mature.

---

## QA Guild

A monthly QA Guild will align embedded QA engineers across squads.

Topics:

* Automation standards
* Coverage review
* Escaped defects
* Framework improvements
* Release quality metrics

Metrics reviewed:

* Defect leakage
* Test coverage
* Automation stability
* Production incidents
* Release success rate

---

## Rollout Strategy

### Phase 1 – Platform Squad

Reason:

* Highest maturity
* Existing automation foundation
* Largest impact across the organization

## Phase 2 – Apps Squad

Focus:

* Expand automation coverage
* Add CI quality gates
* Standardize testing approach

## Phase 3 – Custom Integrations Squad

Focus:

* Introduce GitHub Actions
* Establish Vitest framework
* Add smoke and integration testing
* Build quality culture from zero

This phased approach maximizes return on investment while minimizing disruption to delivery commitments.
