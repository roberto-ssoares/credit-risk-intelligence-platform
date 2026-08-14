# ADR-002 — Application-Only Scope for Release 1

**Status:** Accepted  
**Decision Type:** Analytical Scope  
**Scope:** R1 — Application Risk Core  
**Release:** R0 — Domain & Semantic Foundation  
**Date:** 2026-08-13

---

## 1. Context

The Credit Risk Intelligence Platform follows an evolutionary analytical
architecture.

ADR-001 established that Application Risk will be developed before
Behaviour Risk.

The next architectural decision is to define the information boundary of
the first modelling release.

The available Home Credit ecosystem contains multiple related datasets,
including:

- application data;
- bureau history;
- bureau balance history;
- previous applications;
- previous POS/CASH behaviour;
- previous credit-card behaviour.

Using all available data from the beginning could improve predictive
performance, but it would eliminate an important analytical baseline:

> How much risk information is already contained in the application
> snapshot itself?

Without this baseline, the project would not be able to measure the
incremental value provided by later information layers.

---

## 2. Problem

If R1 immediately combines application data with all historical sources,
the project loses the ability to answer several important questions:

- How strong is the application-only signal?
- Which semantic families are useful before historical enrichment?
- How much does bureau information improve discrimination?
- How much do previous relationships improve calibration?
- Does additional data improve decisions enough to justify its cost?
- Which information layer creates the largest marginal gain?
- Which sources increase complexity without proportional business value?

A fully enriched model built at the start would optimize model performance
prematurely while weakening the project's experimental and decision
architecture.

---

## 3. Decision

R1 — Application Risk Core will use only:

- `application_train`
- `application_test`

No additional Home Credit source will be incorporated into the R1
analytical feature set.

The R1 information boundary is therefore:

    Customer
       │
       ▼
    CreditApplication
       │
       ├── applicant profile
       ├── demographic information
       ├── household information
       ├── employment information
       ├── income information
       ├── requested credit characteristics
       ├── application-time external scores
       └── application-time derived attributes
                    │
                    ▼
              Application Risk
                    │
                    ▼
                PD / Score
                    │
                    ▼
              Credit Decision

R1 will intentionally remain an application-only analytical baseline.

---

## 4. Approved Data Sources

### DS-R1-001 — application_train

Approved for:

- semantic data understanding;
- data-quality analysis;
- target analysis;
- feature engineering;
- model development;
- model validation;
- score construction;
- decision-policy simulation.

The dataset contains the observed target required for supervised learning.

### DS-R1-002 — application_test

Approved for:

- structural comparison with training data;
- inference;
- pipeline consistency checks;
- final scoring/submission;
- assessment of production-like feature availability.

The dataset does not contain the target and therefore cannot be used for
supervised model fitting.

---

## 5. Explicitly Deferred Sources

The following datasets are excluded from R1:

### Deferred to R2 — Application Risk 360

- `bureau`
- `bureau_balance`
- `previous_application`
- `POS_CASH_balance`
- `credit_card_balance`

Their exclusion from R1 is methodological, not a judgment that they are
unimportant.

They are deliberately reserved for the next experiment:

> What is the incremental information value of historical data when added
> to the Application Risk Core?

---

## 6. Inclusion Rule

A field may be considered for R1 only when all of the following conditions
are satisfied:

1. it exists in the approved application dataset;
2. its business meaning can be identified;
3. its analytical grain is compatible with the application record;
4. its availability at the application observation point can be defended;
5. it does not reveal future outcome information;
6. its use does not violate an analytical or governance guardrail.

Physical presence in `application_train` is therefore necessary, but not
sufficient, for feature approval.

---

## 7. Important Distinction

This ADR approves the **datasets**, not every field within them.

The following statement is invalid:

> "The column is in application_train, therefore it is automatically safe."

Every candidate feature must still pass semantic, temporal and leakage
review.

The proper logic is:

    Approved dataset
          │
          ▼
    Candidate field
          │
          ▼
    Semantic validation
          │
          ▼
    Temporal validation
          │
          ▼
    Leakage validation
          │
          ▼
    Feature approval

This distinction will be operationalized by later ADRs.

---

## 8. Analytical Grain

The R1 analytical grain is:

> one row = one credit application

The primary identifier is expected to represent the application/customer
record used in the Home Credit application dataset.

The exact semantic role of the identifier will be verified during
Semantic Data Understanding.

Any transformation that changes the grain must be explicitly documented.

For example:

    source application row
             │
             ▼
      semantic mapping
             │
             ▼
       feature vector
             │
             ▼
     one application row

R1 must not introduce longitudinal customer-month or account-month
structures.

---

## 9. Target Boundary

R1 is a supervised binary classification problem.

The target concept represents future repayment difficulty/default-related
behaviour associated with the application outcome available in the
training dataset.

However, the precise operational definition of the target is **not
finalized by this ADR**.

It will be formalized in:

> ADR-003 — Default Outcome Definition

Until ADR-003 is accepted:

- `TARGET` is treated as the provided modelling outcome;
- its semantic interpretation remains provisional;
- no stronger business definition of default should be assumed.

---

## 10. Semantic Families for R1

R1 may organize application features into semantic families such as:

- identity and application control;
- demographic profile;
- household structure;
- employment profile;
- income and affordability;
- requested credit characteristics;
- asset and housing profile;
- application-time external risk signals;
- social-circle indicators;
- application-time bureau-request indicators;
- documentation flags;
- temporal maturity indicators.

These families are conceptual containers.

They do not imply that every associated field will be used by the model.

The semantic classification will support:

> Business Concept → Data Field → Feature → Model → Decision

---

## 11. What R1 Is Designed to Learn

R1 is not merely a "simple first model."

It is designed to establish four baselines.

### Baseline A — Data Baseline

What information exists in the application snapshot?

### Baseline B — Statistical Baseline

How much discrimination can application-only information provide?

### Baseline C — Semantic Baseline

Which business concepts contribute useful risk signal?

### Baseline D — Decision Baseline

What approval/risk trade-offs can be supported before historical
enrichment?

These baselines become the comparison point for R2 and R3.

---

## 12. Incremental Information Value

Later releases will be evaluated relative to R1.

Conceptually:

    Performance(R1)
          │
          ▼
    + Historical Layer
          │
          ▼
    Performance(R2)

Then:

    Incremental Value R2
      =
    Value(R2) - Value(R1)

The same logic will apply to R3.

Incremental value should not be measured only by ROC-AUC.

Candidate dimensions include:

- KS improvement;
- Gini improvement;
- calibration improvement;
- approval-rate change;
- bad-rate change;
- stability improvement;
- reduction in uncertainty;
- operational complexity;
- latency;
- acquisition cost;
- governance burden.

---

## 13. Model Complexity Principle

R1 will separate **information complexity** from **algorithm complexity**.

The project must not assume that additional algorithm complexity
compensates for limited or poor information.

Therefore R1 should support comparison between:

- interpretable statistical baseline;
- more flexible challenger models.

This permits two independent questions:

### Information question

How much can application data explain?

### Algorithm question

How much additional performance comes from a more flexible estimator?

This separation is essential for later experimental interpretation.

---

## 14. Prohibited Actions in R1

The following actions are prohibited unless this ADR is superseded.

### P-R1-001 — Multi-source historical enrichment

Do not join:

- bureau;
- bureau balance;
- previous application;
- POS/CASH balance;
- credit-card balance.

### P-R1-002 — Behavioural temporal modelling

Do not create:

- customer-month observations;
- account-month observations;
- post-origination rolling windows;
- behavioural trend variables.

### P-R1-003 — Future-information enrichment

Do not include data produced after the application observation point.

### P-R1-004 — Silent external enrichment

Do not add external datasets without a new architectural decision.

### P-R1-005 — Benchmark contamination

Do not alter the R1 definition after R2 begins merely to improve the
baseline retrospectively.

Any material R1 change after baseline certification must be versioned.

---

## 15. Experiment Contract

R1 is considered the certified Application Risk Core when it has produced:

### Data evidence

- semantic inventory;
- data-quality report;
- temporal-integrity assessment;
- approved feature registry.

### Modelling evidence

- statistical baseline;
- at least one challenger model;
- validation evidence;
- calibration analysis.

### Risk evidence

- ROC-AUC;
- KS;
- Gini;
- rank ordering;
- score/risk bands.

### Decision evidence

- initial threshold analysis;
- approval simulation;
- bad-rate analysis;
- decision-policy interpretation.

### Governance evidence

- feature lineage;
- leakage review;
- limitations;
- reproducibility evidence.

The original business challenge already emphasizes KS, Gini, score
ordering and production capability, which remain important evaluation
dimensions for the platform. 

---

## 16. Release Gate

R1 may progress to R2 only when the Application Risk Core baseline is
sufficiently documented to support a valid before/after comparison.

The R1 → R2 gate requires:

- target definition accepted;
- observation point accepted;
- feature availability reviewed;
- leakage controls established;
- baseline model frozen/versioned;
- evaluation metrics recorded;
- decision simulation recorded;
- known limitations documented.

If these conditions are not satisfied, historical enrichment must not
begin.

---

## 17. Alternatives Considered

### Alternative A — Use all Home Credit datasets in R1

Rejected.

Reason:

It would maximize early information but destroy the application-only
benchmark and obscure incremental information value.

### Alternative B — Use application + bureau in R1

Rejected.

Reason:

Bureau history is strategically important enough to deserve its own
incremental-value analysis.

### Alternative C — Select datasets according to preliminary feature

importance

Rejected.

Reason:

Dataset inclusion should follow the analytical architecture, not the
results of exploratory modelling.

---

## 18. Consequences

### Positive

- clean analytical baseline;
- interpretable project evolution;
- easier leakage control;
- measurable marginal value of new sources;
- lower initial integration complexity;
- stronger experimental design;
- clearer business storytelling;
- easier portfolio communication.

### Trade-offs

- R1 may underperform a fully enriched model;
- useful historical signal is intentionally postponed;
- some business questions cannot yet be answered;
- R2 will require additional engineering work.

These trade-offs are accepted.

The goal of R1 is not to produce the maximum possible predictive
performance.

The goal is to establish a **certified and interpretable Application Risk
Core**.

---

## 19. Related ADRs

Depends on:

- ADR-001 — Application Risk Before Behaviour Risk

Prepares:

- ADR-003 — Default Outcome Definition
- ADR-004 — Feature Availability at t0
- ADR-005 — No Post-Outcome Leakage

Supports future:

- R2 — Application Risk 360
- R3 — External Risk Intelligence

---

## 20. Decision Principle

> The first model should establish what the application snapshot knows
> before asking what additional data can add.

---

## 21. Status

**Accepted**

R1 is formally defined as an application-only analytical release using
`application_train` and `application_test`.

Any expansion of the R1 information boundary requires a new or superseding
architectural decision.



---


