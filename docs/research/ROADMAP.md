# Openpilot research roadmap

Start with [architecture](ARCHITECTURE.md) and [UAV applications](UAV_APPLICATIONS.md). Preserve upstream source and license notices; these are fork-specific reference notes. Baseline snapshot: `1b90e806774cb4e1e00b6621da6e5e890a5c3748`.

| Stage | Work | Deliverable / exit criteria |
|---|---|---|
| 1. Reproducible baseline | Record main commit, gitlink SHAs, platform, build dependencies, and artifact versions; inspect upstream setup | Reproducible environment and dependency/license inventory |
| 2. Trace data flow | Follow camera frame acquisition through VisionIPC, preprocessing, tensor inference, output parsing, modelV2 and downstream subscriptions | Source-linked sequence diagram and schema/rate matrix |
| 3. Model characterization | Inspect model inputs, temporal context, normalization, calibration, tensor shapes and action/plan output formats; distinguish public runtime from non-public training components | Documented model interface and offline test inputs |
| 4. Control and estimation | Trace longitudinal and lateral control laws, estimator state/observation definitions, coordinate frames and vehicle parameters | Equations, units, feedback paths, documented assumptions |
| 5. Safety architecture | Audit engagement events, health checks, independent interface safety policies, heartbeat, command and state validation; inspect existing tests | Layered safety responsibility matrix and regression scenarios; no safety bypasses |
| 6. Replay and simulation | Run supported recorded-data replay and offline tests; benchmark processing and scheduling under load | Reproducible logs, latency percentiles, memory/CPU/GPU measurements, regression results |
| 7. Component evaluation | Compare msgq, rednose and tinygrad with ROS 2/DDS, established VIO/SLAM and accelerator runtimes; assess portability and licensing | Reuse/build decision matrix and proof-of-concept scope |
| 8. UAV research prototype | In a separate repository, design simulated sensor producers, message contracts, estimator and advisory planning; interface with ArduPilot SITL | Deterministic replay, stale-data handling, measured end-to-end timing and simulated safety tests |

## Suggested reading order

1. Manager process configuration and cereal service registry.
2. VisionIPC and model daemon, output parser and message marshaling.
3. plannerd, drive helpers, controlsd and vehicle-model implementation.
4. selfdrived, state transitions and driver monitoring.
5. card, opendbc and Panda/firmware safety tests.
6. locationd, pose-filter model and rednose.
7. loggerd and replay/simulation tooling.

Track open questions rather than assume guarantees. In particular, verify actual inference hardware, GPU compilation and memory transfers, whether model weights can legally be reused, filter observability, message drop behavior, timing jitter, safety-test coverage, and model training availability. Do not benchmark or test against a live vehicle or aircraft without appropriate authorization, hazard controls and supervision.

## Fork maintenance

Keep research changes in documentation-only commits. For future experiments, prefer a separate project or feature branches. A local clone can retain an upstream remote for comparison:

```bash
git remote add upstream https://github.com/commaai/openpilot.git
git fetch upstream
git log --oneline upstream/master..master
```

Review upstream changes and reconcile documentation deliberately; do not force-push or discard research commits. Treat source links pinned to the baseline as historical references when later versions change.

## Status

- [x] Fork created and baseline architecture notes documented.
- [ ] Full build and dependency/license audit.
- [ ] Complete code execution trace and model tensor inventory.
- [ ] Offline replay, benchmarks and safety-test audit.
- [ ] Separate simulated robotics prototype.
