# Telos invariants

Load for all Telos tasks. MUST = mandatory. SHOULD = default unless justified. Do not waive a MUST by silently narrowing scope.

## Limits

Telos assures the correctness of the observable system. It makes no security assurances and does not intend to. Permissions are in scope only as personas experience them on the screens; resistance to attack or circumvention is out of scope. MUST NOT report a permission result as a security claim.

## Axioms

| ID | Axiom |
| --- | --- |
| A1 | The UX constitutes the system. Implementation realizes it. |
| A2 | Every consequential system state and effect belongs in the observable UX of at least one authorized persona. |
| A3 | The system's purpose is expressed as an enumerable set of user journeys. |
| A4 | Expressed intent defines desired behavior and correctness. Expanding journeys or intent evolves the system. |
| A5 | Effective correctness comprises positive conformance (intended behavior works) and negative conformance (prohibited behavior does not occur). |
| A6 | Assurance is justified confidence earned through evidence of actual behavior, not a claim inferred from implementation quality. |

## Definitions

| Term | Definition |
| --- | --- |
| UX | The screens of the running application, as a persona sees and uses them. APIs, CLIs, storage, and other internals are implementation. |
| Persona | Consumer defined by responsibilities, objectives, and authorized capabilities. |
| Journey | Persona pursuing a meaningful objective with an intended observable outcome. Not a sequence of clicks. |
| Path | One actual sequence of interactions that realizes or attempts a journey. |
| Intent | Product-specific and shared normative expectations, constraints, outcomes, and prohibitions. |
| Efficacy | Degree to which an objective is achievable. |
| Conformance | Whether observed behavior matches applicable intent. |
| Finding | Evidence-backed nonconformity or identified definition/construction/verification gap. |
| Independent | A separate fresh-context agent or a person who did not build the target and has not seen other investigators' findings before submitting. Of prior findings, a reverifier receives only the one under reverification and its reproduction, in addition to the normal assignment inputs. |

## Construction invariants

- **C1:** MUST expose every consequential state, transition, and outcome through an authorized persona's UX. If it matters but cannot be observed, record a construction gap. It cannot count as verified.
- **C2:** MUST make UX faithful to actual outcomes. A success message without the actual effect is not success.
- **C3:** MUST associate meaningful exposed affordances with a legitimate journey or shared responsibility. Account for orphaned UX; do not ignore it or invent legitimacy for it.
- **C4:** MUST preserve authorization, privacy, and applicable constraints. Observability is not unrestricted visibility.
- **C5:** MUST build against accepted intent; implementation behavior cannot create or silently change normative intent.
- **C6:** MUST enable representative persona accounts, starting states, and safe execution of consequential flows in a controlled environment.

## Verification invariants

- **V1 — Real experience:** MUST exercise the real running UX using representative personas, data, objectives, and interactions.
- **V2 — Screenshot-first:** MUST capture and visually analyze the initial state, each meaningful interaction's resulting state, consequential intermediate transitions, and final and downstream outcomes. Use the entire visible state; reveal relevant off-screen content. A capture without visual inspection is not an observation.
- **V3 — Open-ended observation:** MUST investigate both expected and unexpected behavior on every observed frame. Do not restrict analysis to a target element or predetermined assertion.
- **V4 — No static substitute:** MUST NOT substitute DOM/text parsing, code review, API calls, automated assertions, or a final screenshot for actual flow execution and sequential visual analysis. Those methods MAY assist navigation, discovery, and diagnosis. Corroborate only through the screens.
- **V5 — Dual scope:** MUST investigate declared journeys AND independently challenge the UX surface for prohibited, orphaned, and incidental behavior.
- **V6 — Honest evidence:** MUST record observed outcomes, reproduction, evidence references, and unresolved gaps. If real-flow visual analysis is unavailable, mark the investigation incomplete.
- **V7 — Independence:** MUST use independent investigators for every investigation and reverification. Do not self-certify construction or remediation.
- **V8 — Demonstrated detection:** MUST show that the investigator configuration detects seeded defects before relying on its finding of no defects.

## Assurance invariants

- **S1:** MUST account for every declared journey/persona and mapped UX area in the scope. Intelligent exploration replaces exhaustive path permutations. Excluding a core journey caps the verdict at limited assurance.
- **S2:** MUST bind evidence to the target build, intent, and relevant conditions. Invalidate affected claims when these change.
- **S3:** MUST distinguish efficacy, conformance, impediment, severity, LOE, and uncertainty. A working journey may coexist with Critical negative nonconformity.
- **S4:** MUST NOT equate no discovered defects, completed investigations, test coverage, or accepted risk with proven correctness.
- **S5:** MUST NOT certify completion without required evidence and independent review. Report material blocked/unverified scope and open findings; never hide them in an aggregate score.

## Assurance argument

Given journey and intent coverage, observable consequential behavior, rigorous positive and negative UX investigation, and valid favorable evidence, infer high assurance of effective correctness **within the investigated scope**. Unknown behavior remains unknown.

## Skill routing

| Need | Invoke |
| --- | --- |
| Establish or evolve system definition | `skills/telos-define/SKILL.md` |
| Construct, extend, or remediate | `skills/telos-build/SKILL.md` |
| Exercise journeys or adverse surface behavior | `skills/telos-verify/SKILL.md` |
| Coordinate investigation, adjudicate evidence, prioritize, gate | `skills/telos-assure/SKILL.md` |

Use [CONTRACTS.md](CONTRACTS.md) for canonical artifacts.
