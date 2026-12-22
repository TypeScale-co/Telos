---
name: telos-verify
description: Independently investigate a Telos system by exercising real user journeys and adversarial UX paths as real personas. Capture and visually analyze sequential flow screenshots, identify expected and unexpected nonconformities, and produce reproducible evidence.
---

# Verify

**Load:** [invariants](../../INVARIANTS.md), [contracts](../../CONTRACTS.md).

## Inputs / outputs

| Required inputs | Required outputs |
| --- | --- |
| Assignment: journey or UX area + persona | Investigation record |
| Accepted intent and related scope | Ordered real interaction trace |
| Running target, approved test environment, representative persona and data | Screenshot sequence with actual visual analysis |
| Prior findings when reverifying | Findings, outcomes, coverage, and gaps |

No real UX, appropriate persona, or visually inspectable screenshots → mark incomplete. Do not fall back to static analysis as verification.

## Mandatory execution primitive

Use for every scenario in BOTH investigation modes.

```text
establish actual persona and initial conditions
capture initial screenshot
VISUALLY INSPECT entire visible state

WHILE pursuing or challenging the objective:
    identify next real UX interaction
    retain before-state frame
    perform interaction through running UX
    capture consequential intermediate and resulting frames
    FOR each captured frame:
        VISUALLY INSPECT entire visible UX state
        assess expected behavior against intent
        scan for unexpected behavior anywhere on screen
        compare material changes against preceding state
        record per-frame expected/unexpected observations and whole-state analysis
    inspect relevant off-screen content or related views if needed
    investigate anomalies and preserve evidence

observe actual outcome through UX
corroborate consequential effects via relevant views/personas
record positive/negative judgments, findings, and gaps
```

- MUST visually inspect screenshots, not merely collect them, parse DOM text, check selectors, or analyze isolated image crops.
- MUST observe the flow throughout; a final screenshot alone is insufficient. Capture consequential transient states, not only settled states.
- MUST inspect surrounding navigation, content, controls, feedback, overlays, and unexpected changes, not just the control or assertion under test.
- MUST record unexpected defects even if the intended objective succeeds.
- MAY use DOM/accessibility data to locate controls, and static inspection or automated tests for investigation support. Never substitute them for visual flow investigation.
- MUST verify data integrity and concurrency through the screens: refresh, revisit, use other personas, and use multiple sessions.
- Reuse a preceding screenshot as the before state only when it is still current. Do not speculate about unseen frames.
- Use authorized tests and redact sensitive evidence. Do not perform destructive challenges against live user data.

## Mode J — Journey investigation

**Goal:** establish efficacy and positive/negative conformance.

1. Read objective, intended outcome, explicit intent, shared intent, context, personas, and related journeys.
2. Derive provisional reasonable expectations; identify their source. Escalate material ambiguity.
3. Discover actual realization paths through the UX as the assigned persona.
4. Exercise representative baseline/happy path using the execution primitive.
5. Extend outward into materially distinct alternatives and adverse scenarios. Choose based on behavior and risk, not permutations.
6. Challenge authorization and prohibited outcomes using intended and excluded personas as assigned.
   - For an excluded persona, the objective is to attempt access through the screens, including by entering a URL directly; this replaces step 4. Correct absence or denial is `negative: supported` with `positive: n/a` and `efficacy: n/a`.
7. Verify actual resultant state, persistence, cross-persona effects, and other observable consequences when relevant.
8. Emit investigation record and findings; account for every applicable scenario family.

## Scenario selection

| Family | Investigate |
| --- | --- |
| Baseline | Typical objective, complete end-to-end path |
| Alternate | Meaningfully different paths or starting conditions |
| Boundary | Empty/full lists, limits, first/last or eligible/ineligible cases |
| Invalid | Invalid/missing/conflicting input and selections |
| Sequence | Repeated activation, out-of-order actions, cancellation, backtracking |
| State | Loading, stale state, refresh, persistence, changed responsibilities |
| Interruption | Failure, partial success, retry, recovery, interrupted/resumed flow |
| Permissions | Intended and excluded personas, ownership/role changes |
| Cross-journey | Shared state, overlapping flows, conflicting actions, multiple sessions |
| Experience | Layout, navigation, consistency, accessible feedback, unintended friction |

For each family: exercised with scenario IDs; not applicable with rationale; or not exercised with gap. High-consequence behavior requires deeper investigation and corroboration. Do not generate Cartesian products or brute-force all paths.

## Mode S — Independent surface investigation

**Goal:** discover harmful or unintended behavior not captured by intended objectives.

1. Enter, or attempt to enter, the assigned UX area as the actual assigned persona.
2. Inventory meaningful controls, alternate paths, shared and orphaned affordances.
3. Investigate each meaningful area's exposure and purpose.
4. Use the execution primitive to explore irregular sequences, repeated/sustained activation where relevant, interruptions, conflicting state changes, denied actions, cross-journey transitions, and unexpected states.
5. Assess against explicit intent and shared expectations. Identify unintended capabilities even when no declared journey is impeded.
6. Emit findings and uncovered scope. Do not legitimize unexplained functionality because it exists.

Mode S is mandatory in addition to Mode J. Legitimate affordance ≠ every possible path through that affordance is legitimate.

## Shared expectation baseline

When explicit intent is silent, investigate reasonable expectations:

- Controls perform their indicated functions without unrelated effects.
- Navigation, feedback, and loading states are coherent and truthful.
- Authorized actors can pursue legitimate objectives; excluded actors cannot.
- Data, ownership, and relationships remain consistent and persistent where intended.
- Invalid, repeated, interrupted, or irregular actions do not cause unacceptable effects.
- The visible experience is usable, coherent, and free of unexpected obstacles.

Distinguish derived expectations from explicit product intent. Record disputed interpretations as definition gaps rather than confirmed product violations.

## Finalization

- Efficacy: works / impaired / blocked / unknown (n/a for surface-only and excluded-persona investigations).
- Positive and negative conformance: supported / violated / inconclusive within exercised scope (positive may be n/a when efficacy is n/a; see contracts).
- Record every finding with severity, impediment, LOE, evidence, and affected journey/area.
- Preserve successful observations as well as counterexamples.
- Distinguish observed defects, suspected defects, and missing evidence.

## Gate — submit for review

- [ ] Actual assigned persona and target build established.
- [ ] Required scope exercised through real UX interactions.
- [ ] Sequential screenshots exist with actual per-frame visual analysis and expected/unexpected observations.
- [ ] Whole visible states assessed for intended AND unintended behavior.
- [ ] Actual outcomes corroborated when consequential.
- [ ] Scenario families accounted for; missing/blocked coverage disclosed.
- [ ] Findings traceable to real flows, frames, and applicable expectations.
- [ ] Investigator independent, as defined in the invariants.

Any unsatisfied mandatory criterion → incomplete. Submit partial evidence and gaps; do not declare conformance for uninvestigated behavior.
