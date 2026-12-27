**Smart Contract Security Testing with Echidna**

Property-based security testing of interacting Solidity smart contracts, focusing on access control, state consistency, and the correctness of a time-dependent commit–reveal protocol.

The project translates security requirements into executable invariants, uses stateful fuzzing to discover counterexamples, and investigates the underlying causes before implementing and testing mitigations.

**Solidity 0.8.22+ · Echidna 2.2.7 · Stateful fuzzing · Smart contract security**

---

**System under test**

The case study consists of two interacting contracts:

- [`Taxpayer.sol`](contracts/Taxpayer.sol) — models marriage and divorce, age-based tax allowances, allowance transfers, and authorization of state updates.
- [`Lottery.sol`](contracts/Lottery.sol) — implements a multi-round commit–reveal lottery, with participant eligibility, phase-specific operations, winner selection, and round cleanup.

The lottery interacts with taxpayer contracts to award an increased allowance. This makes the case study useful for testing security properties that span contract boundaries rather than isolated function calls.

**Testing methodology**

- **Invariant design:** express application requirements as predicates over observable contract state and cross-contract relationships.
- **Stateful exploration:** let Echidna generate sequences of calls, including marriage, transfers, age progression, commitments, reveals, and round transitions.
- **Adversarial modeling:** use dedicated participant and attacker contracts to exercise distinct caller identities and unauthorized state transitions.
- **Stateful probes:** store snapshots and construct targeted scenarios to test write-once semantics, deferred postconditions, and state restoration.
- **Counterexample analysis:** inspect failing execution traces, identify root causes, implement targeted fixes, and repeat fuzzing campaigns.

**Security findings**

The report investigates 14 security requirements across four stages. The following table summarizes the principal findings and mitigations documented during development.

| Area | Observed failure | Mitigation |
| --- | --- | --- |
| Cross-contract consistency | Invalid spouse references and asymmetric marriage or divorce states | Contract checks and reciprocal state updates |
| Access control | A malicious contract could spoof an interface predicate to modify tax allowances | Explicit caller authorization and one-time lottery registration |
| Business-logic integrity | Age transitions and divorce could leave inconsistent allowances | Age-dependent updates and restoration of base allowances |
| Commitment integrity | Existing commitments could be overwritten | Per-participant write-once guard |
| Reveal integrity | Duplicate reveals could add multiple entries for one participant | Per-round reveal tracking |
| Availability | Closing a round with no reveals triggered division by zero | Empty-reveal handling with unconditional cleanup |
| Round isolation | Commitments, flags, and participant data could persist across rounds | Explicit cleanup of participant state |
| Protocol enforcement | Ineligible participants or out-of-phase operations were accepted | Eligibility checks and strict temporal guards |

Additional properties address marriage stability, allowance pooling, round restartability, and winner membership in the revealed participant set.

**Test harness design**

| Component | Purpose |
| --- | --- |
| [`TestTaxpayer.sol`](contracts/TestTaxpayer.sol) | Cross-contract invariants, allowance conservation, state restoration, and targeted reachability actions |
| [`AttackerTaxpayer.sol`](contracts/AttackerTaxpayer.sol) | Models interface impersonation and unauthorized allowance updates |
| [`TestLottery.sol`](contracts/TestLottery.sol) | Distinct participant identities, duplicate-operation probes, phase checks, and round lifecycle postconditions |
| [`TestableLottery.sol`](contracts/TestableLottery.sol) | Injectable clock with saturating arithmetic for controlled exploration of temporal boundaries |

A notable testing challenge was separating a real contract defect from a **test-model artifact**. An extreme synthetic timestamp could make round initialization overflow even after cleanup was corrected. The harness therefore bounds observable time when a round is closed, while preserving the ability to reach its end during an active round.

**Running the fuzzers**

Install [Echidna](https://github.com/crytic/echidna) and a compatible Solidity compiler (`^0.8.22`). Echidna 2.2.7 was used in the original experiments.

From the repository root:

```bash
cd contracts

echidna TestTaxpayer.sol --contract TestTaxpayer --test-mode property --test-limit 50000 --workers 4

echidna TestLottery.sol --contract TestLottery --test-mode property --test-limit 50000 --workers 4
```

These settings mirror the test budget and worker count shown in the report. The repository currently exposes 9 taxpayer properties and 7 lottery properties. The historical Part 2 allowance-bound property is disabled in the final harness because it predates the age-dependent model.

**Results and limitations**

The original experiments document counterexamples and subsequent passing fuzzing campaigns with a 50,000-call budget, including the seven lottery properties in the final reported lottery campaign. See the [technical report](report/gloria_fiammengo_2254256.pdf) for property definitions, execution traces, root-cause analysis, and experimental screenshots.

The reported results refer to the development campaigns; the exact archived revision has not been independently re-run. In particular, successful non-empty lottery closure should be re-validated with the registered lottery address correctly initialized in each player wrapper.

Passing fuzzing campaigns do not constitute a formal proof or a comprehensive security audit. The case study evaluates specific modeled requirements; it does not establish production readiness, cryptographic randomness, or lottery fairness.

---

**Academic context**

Security in Software Applications · MSc Computer Science, Sapienza University of Rome · 2025–2026

**Author:** Gloria Fiammengo
