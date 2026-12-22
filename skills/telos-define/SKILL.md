---
name: telos-define
description: Establish, discover, or evolve a Telos system definition. Enumerate real personas, core and supporting user journeys, expressed intent, and the UX surface; reconcile existing behavior without treating implementation as normative.
---

# Define

**Load:** [invariants](../../INVARIANTS.md), [contracts](../../CONTRACTS.md).

## Inputs

- Product purpose and accepted intent.
- Existing definition artifacts, if any.
- Running UX for discovery/reconciliation, when available.
- Proposed capabilities or changes.

## Outputs

`personas`, `intent`, `journeys`, `ux` records per contracts; unresolved definition gaps; change summary and affected IDs.

## Reduction

```
System → UX → meaningful persona objectives → journeys + intent
           ↘ mapped surface + shared/orphaned affordances
```

The journey catalog is the declared purpose, not an exhaustive behavioral state model.

## Procedure

1. **Establish purpose:** identify why the system exists and the outcomes it should enable.
2. **Define personas:** distinguish consumers by responsibility, objectives, permissions, and restrictions; include operational and administrative personas when consequential.
3. **Enumerate core journeys:** identify essential persona objectives and observable outcomes.
4. **Enumerate supporting and peripheral journeys:** include prerequisites, search, authorization, recovery, inspection, and auxiliary outcomes.
5. **Explore existing UX:** authenticate as each representative persona; walk actual flows and inspect meaningful views, transitions, controls, and exposed capabilities. Follow screenshot-first invariants. Inspect source only to supplement discovery.
6. **Map surface:** associate meaningful UX areas with journey IDs or shared responsibilities. Include alternate paths, shared controls, and unmapped affordances.
7. **Specify intent:** express outcomes, applicable MUST/SHOULD/MUST NOT/MAY expectations, cross-persona effects, data integrity, permissions, failures, and constraints where material. Reuse shared intent.
8. **Reconcile:**
   - Consolidate paths with equivalent persona objectives.
   - Split independently meaningful objectives.
   - Account for each meaningful affordance.
   - Mark declared but unrealized journeys.
   - Flag observed capabilities lacking approved intent.
   - Flag ambiguity and unobservable consequential effects.
9. **Obtain approval:** record new/changed personas and normative intent as `proposed` and submit it with unresolved decisions to the authorized product steward. Set `accepted` and `approved_by` only on actual approval. Do not infer approval from implementation.
10. **Persist and version:** preserve IDs, record changed scope, and notify assurance of potentially invalidated evidence.

## Classification

| Class | Criterion |
| --- | --- |
| Core | Directly realizes an essential purpose. |
| Supporting | Enables or materially supports core objectives. |
| Peripheral | Auxiliary value; nonessential to primary objectives. |

Granularity test: `persona + meaningful objective + observable result`. Reject individual clicks, entire multi-objective product areas, and redundant path variants as journeys.

Examples: **Create a case**; **Reassign a case**; **Resolve a case**. Opening a dropdown is a path step, not a journey.

## Scope decisions

| Observation | Action |
| --- | --- |
| Undocumented legitimate capability | Propose journey/intent; obtain approval. |
| Unintended exposed functionality | Record finding; remove or correct. |
| Shared UI affordance | Link to shared responsibility or journeys. |
| Declared but missing capability | Set `realization: unimplemented`; hand to build. |
| Ambiguous normative expectation | Record definition gap; do not certify. |
| Consequential state not visible | Record construction gap. |

## Gate

- [ ] Purpose, relevant personas, and core/supporting/peripheral journeys accounted for.
- [ ] Each accepted journey has an ID, persona, objective, outcome, and applicable intent.
- [ ] Meaningful known UX areas are mapped or explicitly flagged.
- [ ] New normative intent is approved or marked proposed.
- [ ] Unresolved gaps and changed IDs are recorded.

If the running UX is unavailable, distinguish planned definition from discovered surface coverage.
