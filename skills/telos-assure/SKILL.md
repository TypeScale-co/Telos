---
name: telos-assure
description: Coordinate and adjudicate a Telos assurance cycle. Dispatch independent journey and surface QA assignments, validate evidence, aggregate efficacy and conformance, classify and prioritize findings, direct remediation and independent reverification, and determine bounded assurance.
---

# Assure

**Load:** [invariants](../../INVARIANTS.md), [contracts](../../CONTRACTS.md).

## Inputs / outputs

| Inputs | Outputs |
| --- | --- |
| Target build, environment, accepted definition and intent | Scope manifest and assignments |
| Investigation records and screenshot evidence | Accepted/rejected scope assessments |
| Open findings and prior evidence | Deduplicated prioritized defect queue |
| Acceptance policy (default below) | Current assurance report and gate decision |

## Loop

```text
establish versioned scope

REPEAT:
    assign independent journey AND surface investigations
    collect actual evidence
    validate investigations; reject unsupported claims
    consolidate and classify findings
    aggregate efficacy, conformance, coverage, and residual risk
    apply acceptance gate

    IF gate satisfied:
        issue bounded assurance assessment
        STOP

    queue remediation by consequence and impediment
    IF blocked by evidence/definition/environment:
        expose blocker; request resolution or record unresolved scope
        STOP unless resolution or other remediation is available

    assign builders; record target change
    invalidate impacted evidence
    assign independent reverification + adjacent exploration
    IF remediation deferred or resources exhausted:
        issue insufficient/limited assurance; STOP
```

## 1. Partition

- Create scope for each declared journey × materially relevant persona, including excluded persona checks.
- Create separate area/persona surface assignments, including shared/orphaned UX and cross-journey interaction.
- Prioritize core, high-consequence, and changed scope. Account for all remaining scope.
- Give each investigator a bounded responsibility, intent, target, representative conditions, and expected outputs.
- Assign independently of the builder; parallelize where the runtime permits. Never assert parallel execution that did not occur.

## 2. Validate evidence

For each submitted investigation:

1. Check target, definition revision, persona, scope, timestamps, and scenario coverage.
2. Check referenced screenshot sequences exist and trace the actual interactions, intermediate states, and consequences.
3. Review visual evidence and per-frame/step full-state analysis; check investigation of unintended behavior. A screenshot attachment alone does not establish that visual analysis occurred.
4. Check material intent claims against observed results; verify consequential outcomes rather than success indications. Reject permission results worded as security claims.
5. Review unexplored cases, ambiguous intent, and limitations.
6. Accept if protocol and evidentiary depth are adequate; otherwise mark incomplete and reassign missing work. For high-consequence claims, seek independent corroboration or repeated investigation.

Artifact presence is machine-checkable; semantic sufficiency requires judgment. No green assertion or agent summary substitutes for adequate evidence.

## 3. Adjudicate findings

- Deduplicate by materially distinct nonconformity, retain all affected journey/persona/area references.
- Separate observed defect, suspected issue, definition gap, construction gap, and verification gap.
- Apply independent impediment, severity, and LOE classifiers from contracts.
- Preserve actual reproduction and screenshot evidence; do not invent root causes.
- An I0 negative-conformance finding may be Critical even if every journey works.

## 4. Prioritize

| Order | Work |
| --- | --- |
| 1 | Critical risks and prohibited outcomes |
| 2 | High-severity defects and blocked core journeys |
| 3 | Materially impaired core/supporting journeys |
| 4 | Remaining nonconformities |

Adjust only with rationale for dependencies, exposure, recoverability, and product risk. Use LOE within comparable priorities; never let a cheap cosmetic fix displace a Critical risk. Route definition gaps to define; construction/implementation failures to build; evidence gaps to verify.

## 5. Remediate and reverify

1. Builder pulls eligible finding; correct against existing accepted intent.
2. Record fix, build, affected scope, and status awaiting_reverification.
3. Invalidate evidence affected by implementation, intent, or relevant conditions. Broaden scope if impact is uncertain.
4. Independent investigator reproduces original failing flow against new build, inspects screenshots, verifies intended outcome, and explores adjacent risk.
5. Close only on adequate independent evidence; otherwise reopen. Preserve discovered scenarios for regression.

## 6. Report

Use the assurance report contract. Report efficacy by journey class, positive/negative conformance, current journey/persona coverage, independent surface coverage, severity/impediment/LOE distribution, gaps, and residual risk. Never compress into a single correctness percentage.

## Gate — high assurance (default)

- [ ] All declared in-scope journeys and meaningful surface/persona scopes accounted for.
- [ ] Required investigations accepted with current real-flow visual evidence.
- [ ] Core intended outcomes supported by evidence; no blocked core or materially unknown core behavior.
- [ ] No unresolved Critical or High findings within the claimed scope.
- [ ] No material unexplored negative-conformance risk or unobservable consequential effect within the claimed scope.
- [ ] No unacknowledged evidence or definition gaps; residual limitations explicit.
- [ ] Remediation required by acceptance policy independently reverified.

Verdict: **high assurance within stated scope / limited assurance / insufficient assurance**. State rationale and remaining risks. An authorized risk acceptance may permit release under policy; it does not turn an unverified or violated claim into a conforming one. No verdict is a security assurance.

Enforce required artifacts and acceptance decisions outside the investigator where the runtime permits. If no external gate exists, report that limitation; do not claim the skill itself supplies deterministic enforcement.
