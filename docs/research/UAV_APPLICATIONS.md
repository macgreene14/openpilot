# Applying openpilot patterns to UAV robotics

Companion research note: [architecture](ARCHITECTURE.md). This is a proposed reference architecture for civilian industrial inspection and mapping, not an implementation, flight-tested design, or claim of autonomous flight capability. The automotive model and CAN control stack should not be transferred directly to a drone.

## Architectural translation

```mermaid
flowchart TD
  Cam["RGB / depth camera"] --> Perception["Onboard perception"]
  Range["Range sensing"] --> Est["Visual-inertial and range estimation"]
  IMU["IMU / telemetry"] --> Est
  Perception --> Bus["Typed local bus"]
  Est --> Bus
  Bus --> Plan["Local navigation and mission validation"]
  Plan --> FC["MAVLink interface / ArduPilot"]
  FC --> Motors["Flight controller / ESCs"]
  FC --> Bus
  Bus --> Log["Time-aligned sensor and telemetry logs"]
  Ground["Ground station / optional cloud reasoning"] --> Plan
  Bus --> Ground
```

The flight controller retains stabilization, motor mixing and configured failsafes. Companion software should send supported high-level requests through a constrained interface, never bypass independent limits or rely on a cloud response to avoid collisions. Onboard autonomy must consider loss of communication, estimator confidence, data freshness, energy and operator supervision.

| openpilot pattern | Candidate UAV analogue |
|---|---|
| camerad / VisionIPC | Synchronized camera capture and local shared buffers |
| modeld | Local visual inference: scene understanding, depth and motion estimates |
| locationd | Visual-inertial odometry and estimator-health diagnostics |
| plannerd | Constraint-aware 3D local trajectory proposals |
| card / opendbc | MAVLink adapter and platform capability abstraction |
| controlsd / Panda | ArduPilot control and separately enforced safety constraints (conceptual analogy, not equivalence) |
| selfdrived | Mission/engagement state, operator supervision and fault handling |
| cereal / msgq | Typed timestamped process messages |
| loggerd / replay | Reproducible sensor and flight-log analysis |
| UI / fleet data | Ground station and consented operational datasets |

## Proposed rate separation

| Function | Illustrative target | Location |
|---|---:|---|
| Attitude stabilization | 100–400+ Hz | Flight controller |
| Local navigation | 10–50 Hz | Companion computer |
| Perception | 10–30 Hz | Onboard accelerator |
| Mission reasoning | 0.2–2 Hz | Companion or optional cloud |
| Operator control and status | Event-driven | Ground station |

These are provisional engineering targets, not measured results or configuration recommendations. Select rates based on aircraft dynamics, available CPU/GPU, communication delays and measured end-to-end latency.

## Mission intelligence and video streaming

A desktop ground station (for example, Tauri with a local telemetry adapter) can present video, a map, mission state, telemetry and diagnostics. Cloud or local multimodal AI can interpret operator objectives, discuss imagery and propose mission changes. Treat AI output as advisory and require local validation and appropriate operator approval. Keep raw control and critical fail-safe logic independent of internet access.

## GPS-denied inspection and mapping

Visual-inertial estimation plus depth/range information may help estimate relative motion where GNSS is unavailable. Mines or other confined spaces are substantially harder than road driving: darkness, repetitive textures, dust, occlusion, communication loss, narrow geometry and drift can degrade observability. Do not infer reliable navigation from automotive visual odometry. Evaluate dedicated VIO/SLAM and mapping systems, appropriate illumination, sensor calibration, localization confidence and recovery behavior in simulation and controlled non-hazardous environments first.

For inspection, separate the flight-system state from mapping products (point clouds, images, posed observations and georeferenced outputs). Associate data with acquisition timestamps, coordinate frames, calibration versions and uncertainty so reconstruction can be repeated offboard.

## Evaluation principles

- Begin with recorded camera and sensor playback; verify message contracts, timestamps and coordinate frames.
- Benchmark inference latency distributions, dropped frames, queue lag, CPU/GPU memory use and thermal behavior.
- Test estimator uncertainty, tracking loss and data gaps with simulation/replay.
- Test command validation, stale-message rejection, operator intervention and failsafe behavior with software-in-the-loop before controlled hardware tests.
- Use existing flight-controller safety functions and comply with applicable aviation, site-access and industrial safety requirements.

## Reuse vs rebuild

Prefer mature flight-control, localization, mapping and transport tooling where appropriate. Evaluate msgq against ROS 2/DDS or simpler transport for the actual platform; rednose against existing estimation solutions; tinygrad against accelerator-supported inference runtimes. The greatest value may be adopting the process separation, typed contracts, replay, health checking and repeatable test architecture rather than importing automotive code.

Any deployment plan needs an independent safety and licensing review; this document contains no validated flight performance figures.
