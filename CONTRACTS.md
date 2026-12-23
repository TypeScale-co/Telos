# Telos artifact contracts

## Storage convention

```text
.telos/
  personas.yaml
  intent.yaml
  journeys.yaml
  ux.yaml
  runs/<run-id>/
    scope.yaml
    investigations/<investigation-id>.yaml
    evidence/<investigation-id>/<frame-id>.png
    findings/<finding-id>.yaml
    assurance.md
```

The layout and YAML notation are defaults; equivalent structured Markdown or storage is valid. Required fields, stable IDs, references, and lifecycle rules are invariant. The records below define required fields unless marked optional; sample values and abbreviated collections are illustrative. Use empty collections for not applicable; never fabricate a value.

## Definition artifacts (authoritative)

### Persona

```yaml
id: case-manager
role: Case manager
objectives: [Manage case ownership]
permissions: [view-assigned-cases, reassign-eligible-cases]
restrictions: [other-organizations]
```

### Intent

```yaml
id: INT-001
level: must                  # must | should | must_not | may
statement: Personas see and change only cases in their own organization.
scope: global                # global | journey IDs | UX area IDs
```

Store shared product intent once. Journey-specific intent may be inline with stable IDs. General UX expectations are derived from the baseline in telos-verify; identify these as derived, not approved requirements.

### Journey

```yaml
id: CASE-002
name: Reassign a case
class: core                  # core | supporting | peripheral
personas: [case-manager]
excluded_personas: [guest, unrelated-case-worker]
objective: Transfer responsibility for an existing case.
preconditions: [An active assigned case exists.]
outcome: New assignee has actual observable responsibility.
intent_refs: [INT-001]
intent:
  - id: CASE-002.1
    level: must
    statement: Reassignment preserves case history.
  - id: CASE-002.2
    level: must_not
    statement: Failed reassignment is displayed as successful.
  - id: CASE-002.3
    level: should
    statement: Confirmation identifies the new assignee.
ux_refs: [case-detail, case-assignment, my-cases, case-history]
related_journeys: [CASE-001]
```

Omit unrelated prerequisites; do not encode click sequences or permutations. Retain stable IDs across UX implementation changes.

### UX area

```yaml
id: case-assignment
locator: Case detail > Assignment
personas: [case-manager]
journeys: [CASE-002]
shared_responsibilities: []
unmapped_affordances: []
```

Map meaningful views, controls, transitions, and shared areas at a useful granularity. An area without a purpose is an open gap, not an invisible exclusion.

## Run artifacts (observed)

### Scope manifest

```yaml
id: RUN-001
target: build-identifier
definition_revision: commit-or-revision
environment: controlled-test
conditions: [representative seeded cases]
journey_assignments:
  - id: J-001
    journey: CASE-002
    persona: case-manager
    investigator: qa-1
surface_assignments:
  - id: S-001
    ux_area: case-assignment
    persona: unrelated-case-worker
    investigator: qa-2
excluded_scope: []           # item + explicit reason + consequence
acceptance_policy: default   # or explicit stricter policy
```

Account for excluded/unassigned scope. Actual persona identities/credentials remain separate.

### Investigation

Each scenario lists expectation IDs or names with their sources (explicit, derived from shared intent, or doctrine). Each frame records the actual visual judgment; each step records the transition and linked anomalies.

```yaml
id: J-001
run: RUN-001
kind: journey                # journey | surface
scope_ref: CASE-002           # journey ID or UX area ID
persona: case-manager
investigator: qa-1
target: build-identifier
initial_conditions: [Active assigned case exists.]
scenarios:
  - id: SC-01
    family: baseline
    objective: Reassign an eligible case.
    expectations: [CASE-002.1, CASE-002.2, CASE-002.3]
    steps:
      - action: Open case in the actual UI.
        before: F001
        resulting_frames: [F002, F003] # intermediate and settled
        expected_observation: Case details visible.
        transition_analysis: Case detail rendered after navigation.
        finding_refs: []
      - action: Select new assignee, submit, and refresh.
        before: F003
        resulting_frames: [F004, F005]
        expected_observation: Actual new assignment.
        transition_analysis: Success shown; assignment remains unchanged after refresh.
        finding_refs: [TEL-017]
    outcome: Intended reassignment not achieved.
    verdict: violated         # supported | violated | inconclusive
    evidence_refs: [F001, F002, F003, F004, F005]
  # additional representative scenarios, including SC-02
frames:
  - id: F001
    file: evidence/J-001/F001.png
    captured_at: timestamp
    whole_state_analysis: Case list, nav, actions, and visible data consistent.
    expected_observations: [Existing case appears assigned.]
    unexpected_observations: [] # describe unexpected issues + finding refs
  # one record with these fields per screenshot/frame
family_coverage:
  baseline:
    state: exercised
    scenarios: [SC-01]
  alternate:
    state: exercised
    scenarios: [SC-02]
  boundary:
    state: not_applicable
    reason: Explain why no material boundary applies.
  permissions:
    state: not_exercised
    reason: Excluded persona assignment pending.
positive: violated            # supported | violated | inconclusive
negative: violated
efficacy: blocked             # works | impaired | blocked | unknown | n/a
findings: [TEL-017]
gaps: [Excluded persona not yet exercised.]
state: incomplete             # incomplete | submitted | accepted
```

- A real record includes all applicable scenario families, frame files, actions, observations, and gap reasons.
- Per-step before/after references may reuse the prior settled frame if the state is unchanged.
- For transient behavior, retain the relevant intermediate frames or a time-indexed recording and inspect its relevant frames.
- The investigator—not an artifact generator—MUST actually view every frame and inspect the whole visible state. Record expected and unexpected observations per frame, and material changes per transition. No blank analysis or bare pass label.
- Separate scenario verdicts from the assessment of overall scope; one passing scenario proves only that observed case.
- Surface investigations use an area instead of a journey, record challenged expectations and all affected journeys, and set efficacy to n/a when no legitimate objective is being pursued. Journey investigations by an excluded persona also set efficacy to n/a.

### Finding

```yaml
id: TEL-017
run: RUN-001
title: Success notification without reassignment
kind: negative_nonconformity
journeys: [CASE-002]
ux_areas: [case-assignment, my-cases]
personas: [case-manager, case-worker]
expectation: CASE-002.2
expectation_source: explicit # explicit | shared-derived | doctrine
observed: Success reported, but old assignee remains after refresh.
reproduction: J-001/SC-01
evidence_refs: [J-001/F004, J-001/F005]
impediment: I3
severity: high
loe: unknown
confidence: observed         # observed | suspected | inconclusive
status: open                 # open | fixing | awaiting_reverification |
                             # independently_verified | deferred
```

Finding kinds: positive_nonconformity, negative_nonconformity, construction_gap, definition_gap, verification_gap. Use empty journey IDs for unmapped or unrelated surface findings. Record hypothesis separately from observation; do not claim a suspected defect as established.

## Classifiers

| Impediment | Meaning |
| --- | --- |
| I0 | Legitimate objective unaffected |
| I1 | Friction; objective achievable |
| I2 | Material degradation, workaround, or intermittent failure |
| I3 | Intended objective blocked under material conditions |

| Severity | Meaning |
| --- | --- |
| critical | Unacceptable harmful outcome, significant unauthorized access, or destructive integrity or safety failure |
| high | Essential functionality or substantial constraint violated |
| medium | Meaningful bounded or recoverable defect |
| low | Minor nonconformity |

LOE: XS (localized), S (small), M (coordinated), L (significant), unknown. Estimate effort, not importance. Impediment and severity are independent.

## Assurance report contract

Required sections:

1. Target, definition revision, environment, scope, and policy.
2. Journey coverage: totals and accepted/unverified assignments by class/persona.
3. Efficacy distribution: works/impaired/blocked/unknown by class. Name every blocked journey.
4. Positive and negative conformance: supported/violated/inconclusive; distinguish full assigned scope from partial results.
5. Independent surface coverage: investigated areas/personas, findings, gaps.
6. Open findings grouped by severity, impediment, affected journey, and LOE.
7. Prioritized remediation queue and independently reverified resolutions.
8. Evidence quality, stale claims, residual risks, decision, and rationale.

Never turn absence of evidence into favorable coverage. Count a journey once in the class rollup; incorporate materially affected personas and disputed or unverified conditions. Never average away a Critical finding or blocked core journey.
