# Fuzz Test Results

Structure-aware fuzzing of uplink NAS messages against free5GC and Open5GS. The raw data is in [`FUZZ_TEST_RESULT.tar.xz`](../FUZZ_TEST_RESULT.tar.xz).

```bash
mkdir -p fuzz-results && tar -xJf FUZZ_TEST_RESULT.tar.xz -C fuzz-results
```

## Setup

Each core was tested with a clean **control** run followed by a **mutated** run of the same 62 cases (seed 42, shared credentials).

| Target | Rule set | Deadline (control / mutated) | Run date (UTC) |
|--------|----------|------------------------------|----------------|
| Open5GS | `uplink-nas-v10` | 5000 ms / 3000 ms | 2026-11-16 |
| free5GC | `uplink-nas-v11` | 5000 ms / 3000 ms | 2026-11-16 |

The rule sets and deadlines differ, so keep that in mind when comparing results.

## Summary

Both control runs received 60 responses and 2 timeouts (cases 60–61, PDU Session Release Complete, which normally gets no reply).

| Mutated run | free5GC | Open5GS |
|-------------|--------:|--------:|
| Cases | 62 | 62 |
| Responses | 24 | 57 |
| Timeouts | 38 | 5 |
| `PASS` | 0 | 16 |
| `SUSPICIOUS` | 17 | 24 |
| `INCONCLUSIVE` | 45 | 22 |

**How to read the verdicts:**

- `SUSPICIOUS` means a mutated message reached a positive outcome. It is a lead to replay and check against core state, **not a confirmed vulnerability**.
- `INCONCLUSIVE` includes timeouts, which do not prove a core failure.

## Suspicious cases

| Area (case numbers) | free5GC | Open5GS |
|---------------------|---------|---------|
| Registration type | – | 2 |
| Registration ngKSI | 4, 5, 6 | 4, 5, 6 |
| Registration mobile identity | – | 7, 8, 9 |
| Service Request | 17, 19, 20, 21 | 18, 19, 20, 21 |
| Deregistration | 22, 23, 24, 25, 26 | 23, 24, 25, 26 |
| UL NAS Transport | – | 33, 35, 37, 46 |
| Security Mode Complete IMEISV | 47 | 47 |
| PDU Session Establishment | 54, 57 | 53, 55 |
| PDU Session Release | 58, 59 | 58, 59 |

Some flags are likely to be false positives. For example, the mutated message in free5GC case 6 is identical to the control, and accepting a fresh registration ngKSI or a changed IMEISV can be legitimate behaviour.

## Archive layout

```
fuzz-results_<core>/
├── structure-aware-control/     # manifest, cases, sends, results, observations
├── structure-aware/             # same, for the mutated run
├── structure-aware-analysis.md
└── free5gc/ or logs_5gc/        # core logs
```

`structure-aware-analysis.md` analyses the **free5GC** run. The copy in the Open5GS folder is identical and does not describe the Open5GS results. It also lists the rule set as `v10` and both deadlines as 5000 ms; the values in the table above come from the saved manifests.
