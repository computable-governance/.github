# Computable Governance

Practice-driven, open-source governance tooling for autonomous AI systems,
grounded in the ODP Enterprise Language (ISO/IEC 15414:2015).
Developed by practitioners with formal foundations.

---

## The Core Question

Autonomous agents in regulated domains — clinical AI, financial services,
government — act under delegated obligations. The governance question is:

> Can we formally prove that an obligation delegated to an autonomous agent
> will eventually be discharged, regardless of what else happens?

Natural language policies and audit logs cannot answer this. A computable
governance framework can.

---

## What We Build

The toolchain has four layers: a formal grammar capturing governance 
structure, a validator and reasoner tracing accountability chains, 
a runtime enforcement engine, and a verification layer that formally 
proves whether obligations will be discharged across all possible 
futures — not just in the expected case.

---

## Repositories

| Repository | Status | Description |
|---|---|---|
| [ODP-EL-textX](https://github.com/computable-governance/ODP-EL-textX) | Public | ODP-EL grammar, semantic validator, accountability reasoner, and Kripke verifier — in active development |

---

## Research Context

The grammar and toolchain are described in:

- **Milosevic, Z. (2026).** *Computable Governance for Autonomous Agents.*
  EDOC 2026. *(in preparation)*
- **Linington, P., Milosevic, Z., Tanaka, A., Dejanović, I. (2025).**
  *Using DSLs to manage consistency in long-lived enterprise language
  specifications.* Software and Systems Modeling, 24, 741–754.
  [doi:10.1007/s10270-024-01243-4](https://doi.org/10.1007/s10270-024-01243-4)
- **Milosevic, Z., Dejanović, I. (2024).** *Accountability using DSL for
  ODP Enterprise Language.* EDOC 2024.

The DSL is implemented using [textX](https://textx.github.io/textX/),
a Python meta-language framework for domain-specific languages.

---

## Key Concepts

**ODP Enterprise Language** defines governance constructs for distributed
systems: communities (purpose-bound groupings), roles, deontic tokens
(obligations, permissions, prohibitions), speech acts (commitment,
delegation, authorization, declaration), and policies.

**Deontic tokens** are first-class objects that can be created, delegated,
and discharged. An accountability chain traces a token from its current
holder back to the root party who committed to the obligation — the party
who remains ultimately accountable regardless of how many delegations
have occurred.

**Kripke verification** (ISO/IEC 15414 Annex C) verifies modal properties
over all possible futures: AF φ means the obligation *will* eventually
discharge on every path; EF φ means there *exists* a path to discharge.
The gap between EF and AF is the enforcement gap.

---

## Organisation

The `computable-governance` organisation was established by
[Zoran Milosevic](https://github.com/zoranm) (Deontik, Brisbane, Australia) and
[Igor Dejanović](https://github.com/igordejanovic) (University of Novi Sad, Serbia)
to develop open, practice-driven tooling for computable governance of autonomous systems.

Contributions and collaborations welcome — see individual repository
READMEs for how to engage.
