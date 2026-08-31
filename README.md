# Spaza API

> **The shared API foundation for three independent spaza-shop solutions.**

This repository is the common technical foundation for **three collaborating teams** participating in the Cape Town Open Payments Hackathon 2026.

The teams will independently build their own solutions for improving digital payments and commerce for Mzansi's spaza shops, while sharing a common API and interoperability layer.

The purpose of this repository is to provide the teams with a **single source of truth for the shared API**.

---

## Architecture

The three teams are building **independent products**, not one application.

They connect through the shared Spaza API:

```text
                         ┌─────────────────────┐
                         │     SPaza API       │
                         │                     │
                         │   Shared Contract   │
                         │   & Integration     │
                         │      Layer          │
                         └──────────┬──────────┘
                                    │
                 ┌──────────────────┼──────────────────┐
                 │                  │                  │
                 ▼                  ▼                  ▼
          ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
          │   TEAM 1    │    │   TEAM 2    │    │   TEAM 3    │
          │             │    │             │    │             │
          │ Solution A  │    │ Solution B  │    │ Solution C  │
          │             │    │             │    │             │
          └─────────────┘    └─────────────┘    └─────────────┘
```

Each solution is independently developed and should be capable of standing on its own.

The shared API allows them to **communicate, exchange data, and eventually operate as parts of a larger ecosystem**.

---

## The Ecosystem

The goal is not to create three versions of the same application.

Instead, each team should solve a **different aspect of the spaza-shop problem**.

```text
                         SPaza API
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
     ┌──────────┐      ┌──────────┐      ┌──────────┐
     │ Solution │      │ Solution │      │ Solution │
     │    A     │      │    B     │      │    C     │
     └────┬─────┘      └────┬─────┘      └────┬─────┘
          │                 │                 │
          │                 │                 │
          └─────────────────┼─────────────────┘
                            │
                            ▼
                   ┌────────────────┐
                   │    Ecosystem   │
                   │                │
                   │ Multiple       │
                   │ independent    │
                   │ solutions      │
                   │ working        │
                   │ together       │
                   └────────────────┘
```

Think of the API as the **common language** between the three products.

---

## Independence by Design

The teams should **not depend on each other's implementation**.

Instead:

```text
                    Shared API Contract
                           │
              ┌────────────┼────────────┐
              │            │            │
              ▼            ▼            ▼
           Team 1       Team 2       Team 3
              │            │            │
              ▼            ▼            ▼
          Product A     Product B     Product C
```

Each team can therefore:

* Develop independently
* Choose its own technology stack where appropriate
* Design its own user experience
* Build and deploy its own application
* Test against the agreed API contracts
* Integrate with the other solutions through the API

A team should never need another team's internal codebase in order to build its own product.

---

## API Contracts

The exact API specification is **intentionally not defined yet**.

The teams will collaboratively agree on the contracts as the solutions and requirements become clearer.

Once agreed, this repository will become the authoritative source for things such as:

* API endpoints
* Request and response formats
* Authentication
* Data models
* Payment events
* Webhooks
* Error responses
* Integration requirements
* Sandbox/development configuration

Until then, this repository serves primarily as the **shared architectural foundation and collaboration point**.

---

## Guiding Principle

> **Three independent solutions. One shared API. One ecosystem.**

The objective is to demonstrate that a common payment and commerce API can enable multiple independent solutions to address different needs within the spaza-shop ecosystem.

The API should therefore remain **simple, well-defined, and useful to all three teams** rather than becoming tightly coupled to any single solution.

---

## Repository Structure

The structure will evolve as the teams agree on the API contracts.

A possible direction:

```text
spaza-api/
│
├── README.md
│
├── docs/
│   └── ...
│
├── contracts/
│   └── ...
│
├── examples/
│   └── ...
│
└── ...
```

The structure above is illustrative and may change as the project develops.

---

## Collaboration

This repository belongs to the **shared ecosystem effort**.

The three teams should use it to collaborate on the parts of the system that need to be common while keeping their individual products and implementations independent.

Changes to shared contracts should be discussed and agreed upon by the participating teams before being treated as stable.

---

## Hackathon

**Cape Town Open Payments Hackathon 2026**

Three teams.
Three solutions.
One API.
One ecosystem.
