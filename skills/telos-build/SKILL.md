---
name: telos-build
description: Design, implement, or remediate a Telos application from accepted persona journeys and intent. Make consequential state and effects observable in the authorized UX and prepare real-user verification.
---

# Build

**Load:** [invariants](../../INVARIANTS.md), [contracts](../../CONTRACTS.md).

## Inputs

- Accepted journey IDs, personas, intent, and UX map.
- Requested implementation change or evidence-backed finding.
- Existing architecture and engineering constraints.

Missing or materially ambiguous intent → invoke define. Do not invent normative intent.

## Outputs

- Running implementation and updated UX map.
- Affected journeys, persona/intent/UX references, and changed build.
- Builder-readiness evidence, limitations, and handoff for independent verification.

## Construction rules

| Consequential behavior | UX MUST expose |
| --- | --- |
| Create/update/delete | Actual resulting state and persistence when intended |
| Ownership/permissions | Authorized capabilities and appropriate denial |
| Async processing | Relevant pending, running, success, failure, cancellation |
| Integrations/side effects | Trustworthy outcome, observable effect, or receipt |
| Invalid input/retry/recovery | Truthful feedback and actual recoverability |
| Audit/operations | Necessary history/status for authorized responsible persona |

Do not create a screen for every implementation variable. Do create appropriate authorized means of observing every consequential state or effect. Never expose secrets or confidential data to satisfy observability.

## Procedure

1. Identify the intended journey objective, outcome, relevant personas, and applicable constraints.
2. Identify affected and adjacent journeys; locate affected UX areas and shared intent.
3. Design/implement end-to-end realizations through the UX. Include normal and significant negative conditions.
4. Make outcomes observable, including cross-persona effects, failures, persistence, and material intermediate states.
5. Ensure every new meaningful affordance has a legitimate purpose. Remove or reconcile orphaned affordances.
6. Preserve applicable authorization and shared invariants across interaction variations.
7. Enable representative account/data setup, safe test conditions, and reproducible access to consequential states.
8. Exercise the real UX as the builder to confirm readiness. Capture and visually analyze actual flow states; confirm consequential effects through affected views/personas when applicable.
9. Update the map and affected references. Set `realization: implemented` for journeys the build now realizes. Report intent changes as proposed changes, not implicit fixes.
10. Hand off target build, affected scope, evidence, and known gaps to independent verification.

## Do not

- Count an API, test stub, component, or database change as a completed journey.
- Treat a toast, optimistic display, or request dispatch as proof of actual persistence or downstream effect.
- Modify intent to make a failing implementation pass.
- Self-certify independent assurance or close a finding before independent reverification.
- Retain evidence against a changed build without justifying applicability.

## Gate — ready for independent QA

- [ ] Accepted objectives and constraints realized through the running UX.
- [ ] Consequential states and outcomes inspectable by authorized personas.
- [ ] Failure, denial, recovery, and relevant downstream effects observable.
- [ ] Relevant new/changed affordances mapped.
- [ ] Safe realistic test prerequisites established.
- [ ] Target version, affected scope, readiness evidence, and gaps recorded.

Failure of a criterion → correct or record a construction/definition gap. Builder readiness is not system assurance.
