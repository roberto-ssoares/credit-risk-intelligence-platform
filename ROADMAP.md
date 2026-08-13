# Credit Risk Intelligence Platform — Roadmap

## R0 — Domain & Semantic Foundation

Goal:

Define the decision problem before modelling.

Deliverables:

- Business decision framing
- Credit lifecycle
- Application vs Behaviour boundary
- Observation point
- Outcome definition
- Prediction horizon
- Controlled vocabulary
- Credit risk ontology
- Metrics catalog
- Business rules
- Semantic feature families
- Analytical guardrails
- Stage gates

---

## R1 — Application Risk Core

Primary sources:

- application_train
- application_test

Goal:

Develop the first application-risk decision capability using only
information available at application time.

Key outputs:

- semantic data understanding
- application snapshot
- baseline model
- challenger models
- PD estimation
- calibration
- KS / Gini
- score bands
- decision policy simulation

---

## R2 — Application Risk 360

Additional sources:

- bureau
- bureau_balance
- previous_application
- POS_CASH_balance
- credit_card_balance

Goal:

Measure the incremental value of historical information available at
application time.

Key question:

> How much does each additional information layer improve risk decision quality?

---

## R3 — External Risk Intelligence

Goal:

Evaluate external signals and quantify their incremental information value.

Key concerns:

- predictive value
- availability
- stability
- latency
- cost
- governance

---

## R4 — Behavioural Risk

Goal:

Transition from application-level snapshots to longitudinal customer risk.

Analytical grain:

`customer × observation_date`

Key concepts:

- observation window
- performance window
- MOB
- delinquency states
- roll rates
- temporal leakage
- censoring
- early warning



---


