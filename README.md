# Telos

Software assurance by design.

**Build by journey. Verify through experience. Assure through evidence.**

Telos is an agent-facing framework for constructing and assuring software around its purpose: meaningful user journeys. The UX constitutes the observable system; expressed intent defines correctness. The methodology constrains construction so that independent QA agents can investigate the actual system through its UX.

## Load

Always load [INVARIANTS.md](INVARIANTS.md). Invoke the relevant skill and load [CONTRACTS.md](CONTRACTS.md) for artifact definitions.

| Task | Skill |
| --- | --- |
| Discover or change the system's definition | [telos-define](skills/telos-define/SKILL.md) |
| Design, implement, or correct the system | [telos-build](skills/telos-build/SKILL.md) |
| Investigate journeys and the UX | [telos-verify](skills/telos-verify/SKILL.md) |
| Evaluate evidence and drive remediation | [telos-assure](skills/telos-assure/SKILL.md) |

## Execution model

```
DEFINE ────────→ BUILD ────────→ VERIFY ────────→ ASSURE
  ↑                ↑               ↑               │
  │                └───────────────┼── findings ───┤
  │                                └── reverify ───┤
  └────────── approved intent evolution ───────────┘
```

- Definition: enumerate the system by purpose, not interaction permutations.
- Build: realize journeys and expose consequential state through authorized UX.
- Verify: exercise real personas, paths, outcomes, and adverse behavior; visually inspect the entire visible state throughout each flow.
- Assure: synthesize actual evidence, classify defects, remediate, and independently reverify.

## Adopt

1. Place these files in a repository and configure the agent/harness to always load the invariants.
2. Establish the project's Telos artifacts using the definition skill.
3. Apply the build skill for every relevant implementation change.
4. Run independent journey and surface investigations.
5. Use the assurance skill to gate completion and prioritize remediation.

The framework does not supply a browser runtime, orchestration engine, or deterministic verifier. Integrate it with agents capable of interacting with and visually observing the running application. Enforce its gates in the harness where available.

Telos provides bounded, evidence-backed assurance, not proof that every possible defect has been eliminated.
