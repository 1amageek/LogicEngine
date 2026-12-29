# LogicEngine

LogicEngine transforms and analyzes portable LogicDesign IR through lowering,
simulation, synthesis, functional proof, and typed execution artifacts.

## Responsibility

| LogicEngine owns | LogicEngine does not own |
|---|---|
| Logic lowering, native simulation, synthesis, and execution diagnostics | Canonical database persistence |
| Deterministic stimuli, reports, provenance, and raw evidence | RTL lint/CDC/RDC policy owned by RTLVerificationEngine |
| Native and explicit external backend contracts | Tool qualification or release authorization |
| CLI execution over exact inputs | Workspace ledger, review, or reference promotion |

`LogicDesign` owns the portable IR. Xcircuite composes executions through
FlowRuntime and binds evidence to exact candidates.

## Public products

| Product group | Role |
|---|---|
| `LogicEngineCore` | Bounded artifact reads, identities, and typed failures |
| `LogicLowering`, `LogicSimulation`, `LogicSynthesis` | Domain execution stages |
| `LogicProof` | CNF/RUP checking and functional circuit equivalence |
| `LogicEngineRuntime` | Host execution, required STA, and checked reload |
| `LogicEvidence` | Typed raw evidence and validation |
| `LogicEngine` | High-level composition |
| `logic-engine` | Headless CLI |

## Start here

```bash
swift build
swift run logic-engine capabilities
```

## Documentation

- [Detailed execution reference](docs/reference.md)
- [Design](DESIGN.md)
- [Requirements](REQUIREMENTS.md)
- [Current work](REMAINING_TASKS.md)
