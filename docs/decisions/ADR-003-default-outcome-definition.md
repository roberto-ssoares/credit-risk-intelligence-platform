# ADR-003 — Credit Risk Outcome Definition

**Status:** Accepted with Source Limitation  
**Decision Type:** Outcome Semantics  
**Scope:** R1 — Application Risk Core  
**Release:** R0 — Domain & Semantic Foundation  
**Date:** 2026-08-13

---

## 1. Context

The Credit Risk Intelligence Platform requires an explicit definition of
the outcome predicted by the Application Risk model.

R1 uses the Home Credit application datasets:

- `application_train`
- `application_test`

The training dataset contains the binary field `TARGET`.

The available source data dictionary defines `TARGET` as:

> 1 — client with payment difficulties: the client had a late payment
> greater than X days on at least one of the first Y installments of the
> loan in the sample.

All other cases are represented by `TARGET = 0`.

The source documentation available to this project does not specify the
numerical values represented by X and Y.

Therefore, the dataset provides an operational label for payment
difficulty, but the available documentation does not support reconstructing
a precise delinquency threshold or performance horizon.

---

## 2. Problem

Credit-risk terminology must distinguish concepts such as:

- payment difficulty;
- delinquency;
- default;
- bad borrower;
- probability of default;
- regulatory default.

These concepts are related but are not semantically interchangeable.

If `TARGET = 1` were automatically renamed as `default`, the project would
implicitly assert information that is not supported by the source
documentation.

For example, the project currently cannot establish from the available
source:

- the exact days-past-due threshold;
- the exact number of installments observed;
- a conventional 30+, 60+ or 90+ DPD definition;
- a 12-month performance horizon;
- a regulatory default definition;
- cure rules;
- write-off criteria;
- restructuring criteria.

Such assumptions would create false semantic precision.

---

## 3. Decision

For R1, the canonical source outcome will be represented as:

`PaymentDifficultyOutcome`

The physical source field remains:

`TARGET`

The canonical semantic mapping is:

    application_train.TARGET
              │
              ▼
    PaymentDifficultyOutcome
              │
              ├── 0 = no payment difficulty according
              │        to the source definition
              │
              └── 1 = payment difficulty according
                       to the source definition

The project will model:

> Probability of the source-defined payment-difficulty outcome.

Until a more precise and authoritative outcome definition becomes
available, the project will not claim that `TARGET = 1` is equivalent to
a regulatory or institution-specific definition of default.

---

## 4. Source Definition

### Physical field

`TARGET`

### Source table

`application_train`

### Type

Binary outcome.

### Positive class

`TARGET = 1`

### Source meaning

Client with payment difficulties.

### Operational description available

The client experienced a late payment greater than X days on at least one
of the first Y installments of the loan.

### Negative class

`TARGET = 0`

All other cases according to the source definition.

---

## 5. Known Semantic Limitation

The values represented by:

- X days;
- Y installments;

are not specified in the source documentation currently available to the
project.

Therefore:

    Known
      │
      ├── binary target
      ├── payment difficulty
      ├── late-payment condition
      └── early-installment observation
                │
                ▼
             TARGET
                │
                ▼
    Unknown from available documentation
      │
      ├── exact DPD threshold
      ├── exact installment horizon
      ├── exact calendar horizon
      ├── cure logic
      └── regulatory default equivalence

This limitation must remain visible throughout R1.

---

## 6. Controlled Vocabulary

The following terminology is established.

### Payment Difficulty

Canonical term for the observed source outcome represented by `TARGET`.

### Positive Outcome

A record where:

`TARGET = 1`

### Negative Outcome

A record where:

`TARGET = 0`

### Credit Risk

Broader domain concept describing uncertainty regarding future repayment
performance.

### Default

A domain-level credit-risk concept.

It must not be treated as exactly equivalent to `TARGET = 1` unless an
explicit business definition establishes that equivalence.

### Probability of Payment Difficulty

Model-estimated probability associated with the source-defined target.

### Probability of Default — PD

Reserved term.

R1 must not automatically label its output as regulatory or institutional
PD solely because it predicts `TARGET`.

---

## 7. Model Output Semantics

The direct probabilistic model output in R1 will therefore be interpreted
as:

`P(PaymentDifficultyOutcome = 1 | information available at t0)`

Conceptually:

    Application information at t0
                │
                ▼
           Risk Model
                │
                ▼
    Probability of Payment Difficulty
                │
                ▼
           Risk Ranking
                │
                ▼
           Risk Bands
                │
                ▼
        Decision Simulation

This preserves the semantics actually supported by the source.

---

## 8. Relationship to Application Risk

ADR-001 established that the first analytical problem is Application Risk.

ADR-002 established that R1 uses only the application datasets.

ADR-003 now establishes what R1 attempts to predict.

Together:

    Decision moment
        Application
            │
            ▼
    Observation point
            t0
            │
            ▼
    Information set
      Application-only
            │
            ▼
         Model
            │
            ▼
    Payment Difficulty
         Outcome
            │
            ▼
       Risk Ranking
            │
            ▼
     Decision Support

This becomes the initial R1 analytical contract.

---

## 9. Outcome Ontology

The ontology must distinguish the observed dataset label from broader
credit-risk concepts.

A preliminary representation is:

    CreditApplication
           │
           ├── HAS_OBSERVATION_POINT ──► ApplicationTime
           │
           │
           └── HAS_OUTCOME ────────────► PaymentDifficultyOutcome
                                              │
                                              ├── NegativeOutcome
                                              │
                                              └── PositiveOutcome
    
    PaymentDifficultyOutcome
           │
           └── IS_RISK_SIGNAL_FOR ─────► CreditRisk
    
    Default
           │
           └── IS_A ───────────────────► CreditRiskOutcome

`PaymentDifficultyOutcome` and `Default` therefore remain distinct
concepts unless an explicit mapping is later justified.

---

## 10. Physical-to-Semantic Mapping

The semantic layer should eventually contain a mapping similar to:

    source:
      dataset: application_train
      field: TARGET
    
    semantic_object:
      name: PaymentDifficultyOutcome
      type: outcome
    
    values:
      0: negative
      1: positive
    
    observation_context:
      moment: post-application loan performance
    
    source_definition:
      condition:
        late_payment_days: X
        installment_horizon: Y
    
    documentation_status:
      late_payment_days: unspecified
      installment_horizon: unspecified
    
    semantic_status:
      source_defined: true
      regulatory_default_equivalent: false
      limitation_documented: true

This mapping will later be represented in governed ontology artifacts.

---

## 11. Guardrails

### G-007 — No Unsupported Default Equivalence

`TARGET = 1` must not be presented as equivalent to a regulatory default
definition without supporting evidence.

### G-008 — Preserve Source Semantics

The original meaning "payment difficulties" must remain traceable from
the physical field to model output and business interpretation.

### G-009 — Unknown X and Y Must Remain Unknown

The project must not infer or invent the values of X or Y.

### G-010 — PD Terminology Requires Qualification

If the term "Probability of Default" is used for educational or
comparative purposes, the documentation must state that the actual model
predicts the source-defined payment-difficulty outcome.

The preferred R1 terminology is:

`Probability of Payment Difficulty`

### G-011 — Outcome Definition Is Versioned

Any future refinement of the target semantics requires an explicit
version change and architectural review.

---

## 12. Evaluation Consequence

Model evaluation metrics remain valid for the binary target.

R1 may evaluate:

- ROC-AUC;
- Gini;
- KS;
- Precision;
- Recall;
- F1;
- calibration;
- rank ordering;
- decile analysis;
- risk-band separation.

However, these metrics measure the model's ability to predict and rank the
source-defined `TARGET`.

They must not be interpreted as validation against a different default
definition.

---

## 13. Business Interpretation Consequence

Business communication should prefer language such as:

> The model estimates the relative probability of payment difficulty
> according to the outcome definition provided by the source dataset.

Avoid:

> The model estimates regulatory probability of default.

Also avoid:

> TARGET = 1 means 90+ DPD.

unless future authoritative documentation establishes those definitions.

---

## 14. Decision Policy Consequence

R1 may simulate credit decisions using the model output.

For example:

    Lower estimated risk
            │
            ▼
       lower-risk band
    
    Intermediate estimated risk
            │
            ▼
       review band
    
    Higher estimated risk
            │
            ▼
       higher-risk band

These are analytical simulations.

They are not production credit policies and must not be presented as
regulatory cutoffs.

---

## 15. Future Refinement

A future version may replace or enrich this outcome definition if the
project obtains authoritative information specifying:

- exact delinquency threshold;
- exact performance horizon;
- default definition;
- write-off rules;
- cure rules;
- restructuring rules;
- regulatory criteria.

Such refinement should produce a new semantic version of the outcome.

Example:

    PaymentDifficultyOutcome v1
                 │
                 ▼
       authoritative mapping
                 │
                 ▼
    InstitutionalDefaultOutcome v2

The original source definition must remain preserved for lineage.

---

## 16. Alternatives Considered

### Alternative A — Rename TARGET directly to Default

Rejected.

The available source documentation does not establish exact equivalence.

### Alternative B — Assume a conventional 90+ DPD definition

Rejected.

No supporting evidence exists in the currently available source
documentation.

### Alternative C — Keep only the physical name TARGET

Rejected.

Although technically safe, this would leave the business semantics hidden
inside a dataset-specific field name.

### Alternative D — Use PaymentDifficultyOutcome as canonical concept

Accepted.

This preserves source meaning while preventing unsupported semantic
claims.

---

## 17. Consequences

### Positive

- prevents false semantic precision;
- preserves source lineage;
- separates dataset labels from domain concepts;
- improves ontology quality;
- supports future regulatory alignment;
- makes model communication more defensible;
- strengthens model-risk governance.

### Trade-offs

- terminology is less familiar than generic "default";
- some conventional credit-scoring language must be qualified;
- documentation becomes more explicit;
- future business datasets may require outcome remapping.

These trade-offs are accepted.

Semantic accuracy has priority over convenient terminology.

---

## 18. Related ADRs

Depends on:

- ADR-001 — Application Risk Before Behaviour Risk
- ADR-002 — Application-Only Scope for Release 1

Prepares:

- ADR-004 — Feature Availability at t0
- ADR-005 — No Post-Outcome Leakage

Feeds:

- controlled vocabulary;
- credit-risk ontology;
- metrics catalog;
- semantic lineage;
- Notebook 00;
- R1 model documentation.

---

## 19. Decision Principle

> A model predicts the outcome that the data actually defines — not the
> outcome we wish the variable name represented.

---

## 20. Status

**Accepted with Source Limitation**

The canonical R1 outcome is `PaymentDifficultyOutcome`.

`TARGET = 1` represents the source-defined positive payment-difficulty
outcome.

The exact values of X days and Y installments remain explicitly unknown
under the documentation currently available to the project.



---


