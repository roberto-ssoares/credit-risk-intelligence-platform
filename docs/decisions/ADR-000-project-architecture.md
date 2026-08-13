# ADR-000 — Project Architecture

**Status:** Accepted  
**Decision Type:** Architecture  
**Scope:** Project-wide

## Context

The project aims to evolve from application credit scoring toward a
broader credit-risk decision intelligence capability.

A traditional notebook-only structure would make it difficult to preserve
architectural decisions, semantic definitions, model evolution and public
communication over multiple releases.

## Decision

The project will be organized as an evolutionary analytical platform with
four principal releases:

1. Application Risk Core
2. Application Risk 360
3. External Risk Intelligence
4. Behavioural Risk

A preliminary release — R0 — will establish the domain and semantic
foundation before model development begins.

The architecture will separate:

- notebooks for analytical narrative;
- Python modules for reusable logic;
- ontology artifacts for semantic definitions;
- ADRs for architectural decisions;
- tests for engineering quality;
- GitHub Pages for public communication.

## Consequences

### Positive

- analytical decisions become traceable;
- semantics are explicit;
- notebooks remain focused;
- reusable logic can be tested;
- later releases can evolve without redesigning the project;
- the public portfolio reflects the real evolution of the solution.

### Trade-offs

- more documentation is required;
- early project stages contain less modelling code;
- some decisions must be formalized before implementation.

## Guiding Principle

> The model is not the product. The decision capability is the product.



---


