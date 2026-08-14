# ADR-004 — Feature Availability at t0

**Status:** Accepted  
**Decision Type:** Temporal & Feature Governance  
**Scope:** R1 — Application Risk Core  
**Release:** R0 — Domain & Semantic Foundation  
**Date:** 2026-08-13

---

## 1. Context

The Credit Risk Intelligence Platform develops R1 as an Application Risk
capability.

ADR-001 established that Application Risk precedes Behaviour Risk.

ADR-002 restricted R1 to the application datasets:

- `application_train`
- `application_test`

ADR-003 established the canonical modelling outcome as:

`PaymentDifficultyOutcome`

The next requirement is to define which candidate predictors are
legitimate at the application observation point.

The governing observation point is:

`t0 = application decision context`

A field being physically present in an approved source dataset does not
automatically imply that it is valid for model development.

Feature eligibility depends on the information that would have been
available when the risk decision was made.

---

## 2. Problem

Predictive datasets frequently contain variables whose temporal semantics
are less obvious than their physical location suggests.

A field may:

- exist in an application table;
- describe historical information;
- contain a derived value;
- summarize information from another process;
- have been updated after the original event;
- indirectly encode future information.

Therefore, this rule is insufficient:

> The field exists in `application_train`, so it can be used.

The correct question is:

> Could this information reasonably have been known by the decision
> system at or before t0?

Without this distinction, the project risks:

- temporal leakage;
- unrealistic model performance;
- non-reproducible production behaviour;
- semantic ambiguity;
- invalid decision simulations.

---

## 3. Decision

Every candidate predictor in R1 must receive an explicit temporal
availability classification before becoming an approved feature.

The canonical classification is:

- `AVAILABLE_AT_T0`
- `HISTORICAL_AVAILABLE_AT_T0`
- `DERIVED_FROM_T0_INFORMATION`
- `UNKNOWN_AVAILABILITY`
- `POST_T0`
- `OUTCOME_RELATED`

Only the first three classes are eligible for modelling by default.

The remaining classes require exclusion or explicit resolution.

---

## 4. Observation Point

For R1:

`ObservationPoint = ApplicationTime`

Conceptually:

    historical past
          │
          │
          ▼
    ──────────────── t0 ───────────────────────► future
                     │
                     │
              application decision
                     │
           ┌─────────┴─────────┐
           │                   │
      information          information
      known by t0          after t0
           │                   │
           ▼                   ▼
       candidate            prohibited
        feature              predictor

The feature vector must represent the information state available at this
observation boundary.

---

## 5. Availability Classes

### 5.1 AVAILABLE_AT_T0

Information directly observable as part of the application process.

Examples may include:

- declared income;
- employment status;
- household characteristics;
- requested credit amount;
- application characteristics.

Status:

`eligible`

---

### 5.2 HISTORICAL_AVAILABLE_AT_T0

Information describing events before t0 that could have been retrieved or
known at application time.

Examples may include:

- previous credit history;
- historical bureau information;
- previous repayment behaviour.

For R1, historical information is eligible only when physically present in
the approved application datasets.

Additional historical datasets remain deferred to R2 under ADR-002.

Status:

`potentially eligible`

Temporal availability must still be verified.

---

### 5.3 DERIVED_FROM_T0_INFORMATION

Features calculated exclusively from information already available at or
before t0.

Example:

    AMT_CREDIT
        +
    AMT_INCOME_TOTAL
        │
        ▼
    credit_to_income_ratio

If both source fields are valid at t0, the derived feature may also be
valid at t0.

Status:

`eligible if lineage is valid`

---

### 5.4 UNKNOWN_AVAILABILITY

The project cannot establish when the information became available.

Status:

`quarantined`

Such fields must not enter the certified R1 model until their temporal
semantics are resolved.

Unknown availability is not equivalent to available.

---

### 5.5 POST_T0

Information generated after the application observation point.

Status:

`prohibited`

Examples conceptually include:

- future repayments;
- future delinquency;
- future balances;
- future collections activity;
- future account performance.

---

### 5.6 OUTCOME_RELATED

Information that directly or indirectly reveals the modelling outcome.

Status:

`prohibited`

`TARGET` is the obvious example for supervised model development.

Outcome-derived fields must never enter the predictor set.

---

## 6. Temporal Feature Contract

Every candidate feature should eventually be represented by a contract
containing at least:

| Attribute            | Meaning                                       |
| -------------------- | --------------------------------------------- |
| `feature_name`       | Analytical feature name                       |
| `source_dataset`     | Physical source                               |
| `source_field`       | Original field                                |
| `business_concept`   | Semantic meaning                              |
| `entity`             | Entity represented                            |
| `reference_time`     | Time represented by the field                 |
| `availability_class` | Temporal classification                       |
| `available_at_t0`    | Yes / No / Unknown                            |
| `derivation`         | Transformation used                           |
| `source_features`    | Inputs used by derived feature                |
| `leakage_risk`       | Low / Medium / High                           |
| `r1_status`          | Candidate / Approved / Quarantined / Rejected |
| `decision_reason`    | Reason for classification                     |

This contract becomes part of feature governance.

---

## 7. Feature Approval Pipeline

Physical columns must pass through the following process:

    Source Dataset
          │
          ▼
      Source Field
          │
          ▼
    Business Meaning
          │
          ▼
     Reference Time
          │
          ▼
    Availability at t0
          │
          ▼
      Leakage Review
          │
          ▼
    Semantic Feature
          │
          ▼
      R1 Approval

Therefore:

`physical presence != analytical eligibility`

---

## 8. Derived Features

Derived features inherit the strictest temporal constraint of their
inputs.

For a derived feature:

`F = f(X1, X2, ..., Xn)`

the feature is valid at t0 only if every required input is valid at t0.

Formally:

`available(F, t0) = AND(available(X1,t0), ..., available(Xn,t0))`

If one input has unknown availability:

`availability(F) = UNKNOWN_AVAILABILITY`

If one input is post-t0:

`availability(F) = POST_T0`

This rule prevents feature engineering from laundering temporally invalid
information into apparently legitimate predictors.

---

## 9. Missingness Features

Missingness may itself contain predictive information.

For example:

`FLAG_EXT_SOURCE_1_MISSING`

may be constructed if the original variable is available within the t0
information process.

However, missingness indicators inherit the same temporal boundary as
their source variables.

The project must distinguish:

- information genuinely unavailable at application time;
- system/process missingness;
- structurally non-applicable information;
- values lost during downstream processing.

These conditions are not semantically equivalent.

---

## 10. External Scores

Fields representing external risk scores require particular attention.

A score may physically exist in the application dataset while its exact:

- provider;
- calculation date;
- refresh policy;
- input data;
- availability latency;

is not fully documented.

Therefore, external scores may initially receive:

`AVAILABLE_AT_T0`

only when their role as application-time information is sufficiently
supported.

Otherwise:

`UNKNOWN_AVAILABILITY`

must be used.

Predictive importance must not override temporal uncertainty.

---

## 11. Time-Derived Variables

Variables representing age, employment duration, registration age or
similar temporal concepts require semantic normalization.

A physical representation such as:

`DAYS_BIRTH`

may later generate:

`age_years_at_application`

The semantic feature should explicitly anchor its reference time:

`age at t0`

Likewise:

`DAYS_EMPLOYED`

may represent:

`employment tenure at t0`

The transformation must preserve the original temporal meaning.

---

## 12. Feature Registry

R1 will maintain a governed feature registry.

A preliminary schema is:

    feature_id
    feature_name
    semantic_family
    source_dataset
    source_field
    business_definition
    entity
    reference_time
    availability_class
    available_at_t0
    transformation
    leakage_risk
    r1_status
    rationale
    reviewed_by
    review_date
    version

Example:

    feature_name:
      credit_to_income_ratio
    
    semantic_family:
      affordability
    
    source_dataset:
      application_train
    
    source_fields:
      - AMT_CREDIT
      - AMT_INCOME_TOTAL
    
    reference_time:
      application_t0
    
    availability_class:
      DERIVED_FROM_T0_INFORMATION
    
    available_at_t0:
      true
    
    leakage_risk:
      low
    
    r1_status:
      candidate

This registry will later support semantic lineage.

---

## 13. Semantic Lineage

Temporal availability becomes part of the broader lineage:

    Physical Source
          │
          ▼
      Source Field
          │
          ▼
    Business Concept
          │
          ▼
     Reference Time
          │
          ▼
    Semantic Feature
          │
          ▼
        Model
          │
          ▼
    Risk Estimate
          │
          ▼
       Decision

A model prediction should therefore be traceable back not only to a field,
but also to the temporal justification for using that field.

---

## 14. Ontological Consequence

The ontology should represent time as part of feature meaning.

Conceptually:

    CreditApplication
           │
           └── OCCURS_AT ─────────────► ApplicationTime
    
    ApplicantInformation
           │
           └── AVAILABLE_AT ──────────► ApplicationTime
    
    HistoricalCreditInformation
           │
           ├── DESCRIBES ─────────────► PastCreditEvent
           │
           └── KNOWN_AT ──────────────► ApplicationTime
    
    PaymentDifficultyOutcome
           │
           └── OBSERVED_AFTER ────────► ApplicationTime

This makes temporal validity part of the semantic model rather than an
informal modelling convention.

---

## 15. Unknown Semantics

When documentation is insufficient, the project will preserve uncertainty.

The following pattern is explicitly prohibited:

    documentation missing
            │
            ▼
       assumption
            │
            ▼
      approved feature

The required pattern is:

    documentation missing
            │
            ▼
    UNKNOWN_AVAILABILITY
            │
            ▼
       quarantine
            │
            ▼
    investigate / document
            │
            ▼
       approve or reject

This follows the same semantic discipline established for the unknown X
and Y parameters in ADR-003.

---

## 16. Train/Test Consistency

An approved production-like feature must also be reproducible in the
inference dataset.

Therefore, R1 feature approval requires checking:

- field availability in training;
- field availability in test/inference;
- compatible semantic meaning;
- compatible transformation;
- compatible datatype;
- compatible missingness treatment.

A feature available only during model development is not automatically
deployable.

---

## 17. Guardrails

### G-012 — Dataset Presence Is Not Feature Approval

A field is not approved merely because it exists in an approved dataset.

### G-013 — Unknown Availability Means Quarantine

Fields with unresolved temporal semantics cannot enter the certified R1
feature set.

### G-014 — Derived Features Inherit Temporal Constraints

A transformation cannot make an invalid source temporally valid.

### G-015 — Feature Importance Cannot Override Leakage Controls

High predictive power is never sufficient justification for using a
temporally invalid feature.

### G-016 — t0 Must Be Explicit

Every certified R1 feature must be interpretable relative to the
application observation point.

### G-017 — Production Reproducibility

Features used by the certified model must be reproducible under the
inference information boundary.

### G-018 — Temporal Decisions Are Versioned

Changes to feature availability classifications must be documented and
versioned.

---

## 18. Validation Strategy

Before modelling, the project should produce an availability matrix such
as:

| Feature                     | Semantic Family  | Available at t0 | Leakage Risk | R1 Status   |
| --------------------------- | ---------------- | ---------------:| ------------ | ----------- |
| `AMT_INCOME_TOTAL`          | affordability    | Yes             | Low          | Candidate   |
| `AMT_CREDIT`                | requested credit | Yes             | Low          | Candidate   |
| derived affordability ratio | affordability    | Yes             | Low          | Candidate   |
| `TARGET`                    | outcome          | No              | Certain      | Rejected    |
| unresolved field            | unknown          | Unknown         | Unknown      | Quarantined |

This matrix becomes evidence for the R1 stage gate.

---

## 19. Release Gate Consequence

R1 cannot enter certified model development until:

- candidate features are inventoried;
- semantic families are assigned;
- reference times are documented;
- availability classes are assigned;
- outcome-related fields are removed;
- unknown fields are quarantined;
- derived-feature lineage is established;
- leakage review is completed.

The resulting artifact becomes the:

`R1 Feature Availability Contract`

---

## 20. Alternatives Considered

### Alternative A — Trust all fields in application_train

Rejected.

Physical table membership does not prove temporal validity.

### Alternative B — Detect leakage only through suspicious model performance

Rejected.

Leakage is a data-governance problem and must be investigated before model
evaluation.

### Alternative C — Allow unknown fields until evidence of leakage appears

Rejected.

This reverses the burden of proof.

The project requires positive justification for feature eligibility.

### Alternative D — Explicit temporal feature contract

Accepted.

This provides the strongest combination of analytical validity,
traceability and future production reproducibility.

---

## 21. Consequences

### Positive

- stronger leakage prevention;
- explicit feature governance;
- reproducible inference boundary;
- improved semantic lineage;
- clearer feature engineering;
- stronger model-risk documentation;
- better preparation for R2;
- auditable modelling decisions.

### Trade-offs

- additional documentation;
- some potentially useful variables may initially be quarantined;
- feature engineering becomes more deliberate;
- modelling begins later.

These trade-offs are accepted.

Predictive performance must be achieved inside a valid information
boundary.

---

## 22. Related ADRs

Depends on:

- ADR-001 — Application Risk Before Behaviour Risk
- ADR-002 — Application-Only Scope for Release 1
- ADR-003 — Credit Risk Outcome Definition

Prepares:

- ADR-005 — No Post-Outcome Leakage

Feeds:

- `domain_vocabulary.yaml`
- `credit_risk_ontology.yaml`
- semantic feature families;
- feature registry;
- semantic lineage;
- Notebook 00;
- Semantic Data Understanding;
- Data Quality & Temporal Integrity.

---

## 23. Decision Principle

> A predictive feature is valid only when its information could have
> existed inside the model's real decision boundary.

---

## 24. Status

**Accepted**

R1 adopts `application_t0` as its observation boundary.

Every candidate feature must receive an explicit temporal availability
classification before becoming part of the certified Application Risk
feature set.



---


