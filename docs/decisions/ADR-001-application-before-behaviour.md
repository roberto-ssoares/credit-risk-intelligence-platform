# ADR-001 — Application Risk Before Behaviour Risk

**Status:** Accepted  
**Decision Type:** Analytical Architecture  
**Scope:** Credit Risk Lifecycle  
**Release:** R0 — Domain & Semantic Foundation  
**Date:** 2026-08-13

---

## 1. Context

The Credit Risk Intelligence Platform is designed as an evolutionary
decision-intelligence capability rather than as an isolated
machine-learning model.

Credit risk can be assessed at different moments of the customer and
credit lifecycle.

Two major analytical problems are relevant to this project:

### Application Risk

Risk assessed at or before the credit decision.

The fundamental question is:

> Given the information available at the moment of application,
> what is the applicant's expected future credit risk?

The analytical unit is initially:

> one row = one credit application

The information set may include:

- applicant profile;
- income and employment information;
- requested credit characteristics;
- household information;
- external bureau information available at application time;
- historical relationships known before the decision.

### Behaviour Risk

Risk assessed after a credit relationship has already been established.

The fundamental question becomes:

> Given the customer's observed behaviour up to a defined point in time,
> what is the probability of future credit deterioration or default?

The analytical unit becomes temporal, such as:

> customer × observation date

or:

> account × observation month

Behaviour Risk therefore introduces additional concepts such as:

- observation window;
- performance window;
- Months on Book (MOB);
- payment behaviour;
- balances;
- credit utilization;
- delinquency states;
- roll rates;
- temporal trends;
- censoring;
- early-warning signals.

These are related credit-risk problems, but they are not the same
analytical problem.

---

## 2. Problem

Building Application Risk and Behaviour Risk simultaneously would create
ambiguity in:

- observation moment;
- analytical grain;
- feature availability;
- target definition;
- prediction horizon;
- temporal validation;
- leakage controls;
- decision policy;
- interpretation of model outputs.

It could also cause historical or post-origination information to be used
without explicitly determining whether that information would have been
available at the decision point.

This would weaken both analytical validity and architectural clarity.

---

## 3. Decision

The Credit Risk Intelligence Platform will develop **Application Risk
before Behaviour Risk**.

The project evolution will follow:

### R0 — Domain & Semantic Foundation

Define:

- credit lifecycle;
- decision context;
- controlled vocabulary;
- domain ontology;
- temporal boundaries;
- analytical grain;
- outcome semantics;
- metrics;
- business rules;
- semantic feature families;
- analytical guardrails.

### R1 — Application Risk Core

Develop an Application Risk capability using information available at
application time.

Initial primary sources:

- `application_train`
- `application_test`

### R2 — Application Risk 360

Enrich the Application Risk capability with historical information that
can be demonstrated to have been available before or at the application
decision point.

Candidate sources include:

- bureau history;
- previous applications;
- previous credit relationships;
- previous payment behaviour;
- historical balances.

Historical behavioural information does **not automatically transform the
model into a Behaviour Score**.

If the information is known at the new application's observation point,
it remains part of an enriched Application Risk information set.

### R3 — External Risk Intelligence

Evaluate additional external information and measure its incremental value
for the application decision.

### R4 — Behavioural Risk

Only at this release will the platform explicitly transition to
longitudinal risk modelling.

This transition requires a new temporal analytical contract defining:

- observation date;
- observation window;
- performance window;
- prediction horizon;
- customer/account temporal grain;
- delinquency states;
- censoring;
- leakage controls;
- validation strategy.

---

## 4. Temporal Principle

The classification of a feature as valid for Application Risk will depend
primarily on **when the information was available**, not merely on the
dataset from which it originated.

The governing rule is:

> A feature may be used for Application Risk only if its information
> would have been available at or before the application observation
> point.

Therefore:

    Feature event time
            │
            ▼
    ────────────────┬────────────────────────────► time
                    │
             application t0
                    │
          ┌─────────┴─────────┐
          │                   │
       before t0           after t0
          │                   │
          ▼                   ▼
      potentially          prohibited
        valid             for application
                             scoring

Availability must still be verified individually because historical
records can contain derived fields or future information that would not
have been observable at `t0`.

---

## 5. Analytical Boundary

For Application Risk, the initial analytical contract is:

| Component             | Definition                                                  |
| --------------------- | ----------------------------------------------------------- |
| Decision moment       | Credit application                                          |
| Observation point     | `t0`                                                        |
| Analytical grain      | Credit application                                          |
| Information boundary  | Information observable at or before `t0`                    |
| Output                | Estimated future credit risk                                |
| Primary consumer      | Credit decision process                                     |
| Initial use           | Risk assessment / scoring                                   |
| Post-`t0` information | Prohibited unless explicitly part of the outcome definition |

For Behaviour Risk, a separate contract will later be established.

---

## 6. Ontological Consequence

The ontology must preserve the distinction between concepts associated
with application-time decisioning and post-origination behaviour.

A simplified conceptual structure is:

    Customer
       │
       ├── SUBMITS ───────► CreditApplication
       │
       ├── HAS ───────────► CustomerProfile
       │
       └── HAS ───────────► KnownCreditHistory
                                  │
                                  ▼
                           ApplicationRisk
                                  │
                                  ▼
                           CreditDecision
    
    
    CreditAccount
       │
       ├── GENERATES ─────► PaymentEvent
       ├── HAS ───────────► BalanceSnapshot
       ├── ENTERS ────────► DelinquencyState
       │
       └── PRODUCES ──────► BehaviourRiskSignal

Application Risk and Behaviour Risk may share entities and historical
information, but they must preserve distinct observation semantics.

---

## 7. Data Architecture Consequence

Dataset names will not determine the semantic role of information.

Instead, every candidate feature family must eventually document:

- source dataset;
- source field;
- business meaning;
- entity;
- event or state represented;
- analytical grain;
- reference time;
- availability at `t0`;
- transformation;
- leakage risk;
- approved analytical use.

This information will later contribute to the semantic lineage:

> Source → Field → Concept → Feature → Model → Risk Output → Decision

---

## 8. Modelling Consequence

R1 will not attempt to maximize predictive performance by using every
available Home Credit dataset.

Instead, R1 establishes a controlled baseline.

The progression becomes:

    Application-only
          │
          ▼
    Application + known history
          │
          ▼
    Application + external intelligence
          │
          ▼
    Longitudinal behaviour modelling

This enables the project to measure the **incremental information value**
of each layer rather than mixing all available information from the
beginning.

---

## 9. Evaluation Consequence

The project will eventually evaluate more than model discrimination.

Each release should allow analysis of:

- predictive performance;
- calibration;
- KS / Gini;
- stability;
- approval impact;
- bad-rate impact;
- information availability;
- operational cost;
- governance requirements;
- incremental information value.

This supports the broader objective of Credit Risk Decision Intelligence.

---

## 10. Guardrails

The following guardrails are established by this ADR.

### G-001 — Observation Point

Every modelling dataset must have an explicitly defined observation
point.

### G-002 — Feature Availability

Every feature must be defensible as available at or before the relevant
observation point.

### G-003 — No Post-Outcome Leakage

Information generated after the observation point cannot be used as a
predictor when it reveals future outcome information.

### G-004 — Explicit Analytical Grain

Application and Behaviour models must declare their analytical grain.

### G-005 — Historical Data Does Not Imply Behaviour Score

Historical behavioural information available at application time may
enrich Application Risk without changing the analytical problem into
Behaviour Risk.

### G-006 — Behaviour Requires a New Temporal Contract

Behaviour Risk cannot begin until observation windows, performance
windows, prediction horizons and temporal validation are explicitly
defined.

---

## 11. Alternatives Considered

### Alternative A — Start directly with Behaviour Risk

Rejected for the initial releases.

Behaviour Risk requires substantially more temporal architecture and would
make it harder to establish the semantic and decision foundations
incrementally.

### Alternative B — Combine all Home Credit sources immediately

Rejected.

Although this could improve predictive performance earlier, it would make
it difficult to measure incremental information value and increase the
risk of temporal leakage and semantic ambiguity.

### Alternative C — Build Application and Behaviour models in parallel

Rejected.

The two problems require different analytical grains, temporal contracts
and validation strategies.

Parallel development at this stage would unnecessarily increase project
complexity.

---

## 12. Consequences

### Positive

- clear temporal architecture;
- reduced leakage risk;
- explicit analytical grain;
- interpretable project evolution;
- measurable incremental information value;
- cleaner semantic lineage;
- easier governance;
- stronger distinction between scoring problems;
- reusable foundation for future Behaviour Risk.

### Trade-offs

- Behaviour Risk is deliberately postponed;
- early releases may use less available information;
- additional semantic documentation is required;
- feature availability must be validated explicitly.

These trade-offs are accepted because analytical validity and decision
traceability have priority over premature model complexity.

---

## 13. Related ADRs

This decision establishes the foundation for:

- **ADR-002 — Application-Only Scope for Release 1**
- **ADR-003 — Default Outcome Definition**
- **ADR-004 — Feature Availability at t0**
- **ADR-005 — No Post-Outcome Leakage**

These ADRs will progressively operationalize the principles established
here.

---

## 14. Decision Principle

> Credit-risk models are defined not only by the data they use, but by
> the decision moment, observation boundary and future outcome they are
> designed to predict.

---

## 15. Status

**Accepted**

This ADR becomes part of the architectural contract of the Credit Risk
Intelligence Platform and applies to all subsequent releases unless
superseded by another accepted ADR.



---


