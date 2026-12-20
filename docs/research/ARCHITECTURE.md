# openpilot architecture — research notes

Reference snapshot: `1b90e806774cb4e1e00b6621da6e5e890a5c3748` (fork's master on 2026-12-19).
Upstream: [commaai/openpilot](https://github.com/commaai/openpilot) · [Official docs](https://docs.comma.ai).
Scope: architecture-level review with selected source-file inspection. No build, model benchmark, hardware test, safety certification, or full training-pipeline review has been performed.

## Overview

Openpilot is an embedded robotics runtime deployed as supervised driver assistance. It is not a driverless system. Independent Linux processes exchange typed messages; high-bandwidth camera frames travel through a dedicated IPC path. Learned motion predictions and desired actions are translated by feedback controllers into vehicle-specific messages, with independent microcontroller safety enforcement.

```mermaid
flowchart TD
  Camera["Road cameras / camerad"] --> VIPC["VisionIPC"]
  VIPC --> Model["modeld / tinygrad"]
  Model --> ModelV2["modelV2"]
  Model --> Odom["cameraOdometry"]
  IMU["Accelerometer and gyroscope"] --> Loc["locationd"]
  Odom --> Loc
  Loc --> Motion["deviceMotion"]
  CAN["Vehicle CAN"] --> Panda["Panda / pandad"]
  Panda --> Card["card / opendbc"]
  Card --> State["carState"]
  State --> Plan["plannerd"]
  ModelV2 --> Plan
  Plan --> Long["longitudinalPlan"]
  State --> SD["selfdrived"]
  SD --> Engage["selfdriveState / onroadEvents"]
  State --> Controls["controlsd"]
  Motion --> Controls
  ModelV2 --> Controls
  Long --> Controls
  Engage --> Controls
  Controls --> Cmd["carControl"]
  Cmd --> Card
  Card --> Send["sendcan"]
  Send --> Panda
  Panda --> Vehicle["Vehicle actuators"]
```

This is a simplified logical view; most named topics use cereal/msgq and additional dependencies, calibration, monitoring, radar and health signals are omitted.

## Source map

| Entry point or dependency | Responsibility |
|---|---|
| [modeld.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/modeld/modeld.py) | Camera input, inference, model action derivation |
| [fill_model_msg.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/modeld/fill_model_msg.py) | Tensor-output to typed-message conversion |
| [plannerd.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/controls/plannerd.py) | Longitudinal planning and lane-departure warning |
| [controlsd.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/controls/controlsd.py) | Lateral and longitudinal feedback control |
| [selfdrived.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/selfdrived/selfdrived.py) | Engagement, health, driver monitoring and event handling |
| [card.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/car/card.py) | Vehicle interface, state and CAN message translation |
| [pandad.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/pandad/pandad.py) | Panda firmware readiness and communication daemon wrapper |
| [locationd.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/selfdrive/locationd/locationd.py) | IMU and learned visual-motion estimation |
| [process_config.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/system/manager/process_config.py) | Process declaration and lifecycle predicates |
| [services.py](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/cereal/services.py) | Names, nominal frequencies, logging and queue sizes |
| [log.capnp](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/openpilot/cereal/log.capnp) | Message schemas and event types |
| [Development tools](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/tools/README.md) | Setup, simulation, logs and replay |
| [.gitmodules](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/.gitmodules) | Pinned external code dependencies |

## Camera-to-action inference

The model daemon imports VisionIPC, image transforms, tinygrad, output parsing and message fillers. Camera geometry and calibration matter: frames are transformed to the representation expected by the model. Its prediction may include trajectory, lane and road geometry, lead-vehicle estimates, visual motion, lane-change intent and a numerical driving action. It is a task-specific learned policy, not an LLM issuing text instructions.

The inspected `get_action_from_model` function supports two output styles. If the network produces a plan but not a direct action, helpers extract desired acceleration from predicted velocity/acceleration and curvature from orientation and yaw rate at an action horizon. If a direct action is available, acceleration is read from the action output and its lateral component is converted to curvature using squared vehicle speed (with a speed floor). Longitudinal acceleration is smoothed; very-low-speed curvature handling avoids unstable updates. Results include desired curvature, desired acceleration and stop intent.

`fill_model_msg.py` converts outputs to structured messages and preserves frame identifiers, drop estimates, inference timing, action and path information. The driving model output and camera-based motion estimates are different downstream products. Tinygrad provides tensor execution and compiled GPU inference; the repository exposes runtime inference but should not be assumed to provide every training data set or internal training process.

## IPC and timing

Cereal provides typed Cap'n Proto messages and Python/C++ interfaces; msgq supplies shared-memory pub/sub; VisionIPC moves image buffers separately from small metadata messages. `SubMaster` and `PubMaster` are the main Python interfaces. Topics carry validity and timing semantics, and the system uses monotonic time for local scheduling. This is closer to a local robotics bus than a durable event-streaming platform.

Nominal service frequencies from the inspected `services.py` (not measured latency or guaranteed deadlines):

| Topic | Hz | Nominal period |
|---|---:|---:|
| gyroscope, accelerometer | 104 | 9.6 ms |
| can, sendcan, carState, carControl, controlsState, selfdriveState | 100 | 10 ms |
| modelV2, drivingModelData, cameraOdometry | 20 | 50 ms |
| longitudinalPlan, deviceMotion | 20 | 50 ms |
| pandaStates | 10 | 100 ms |
| extrinsicsCalibration | 4 | 250 ms |

The inference cadence does not dictate the feedback-control cadence. Topic frequency checks, validity, frame-age and queue/backpressure behavior are central to system reliability.

## Planning and feedback control

`plannerd` polls for modelV2 and updates the longitudinal planner, publishes longitudinalPlan, and publishes driverAssistance lane-departure information. Lateral control also consumes model output directly; not all lateral planning is a distinct daemon.

`controlsd` waits for vehicle parameters, subscribes to vehicle state, model outputs, engagement state, calibration, device motion and plans, and publishes carControl and controlsState. It selects steering-angle, curvature, PID or torque lateral controllers according to the vehicle interface. The longitudinal controller translates desired speed/acceleration behavior into actuation. In simplified flat-road dynamics, curvature is the inverse of turn radius and lateral acceleration equals speed squared times curvature; real controllers also consider vehicle model, roll, steering dynamics, limits and feedback.

## State estimation and safety

The inspected location estimator uses a pose Kalman filter and inertial observations plus learned camera-odometry rotation and translation. It checks timing, source validity and plausible measurement ranges; this is not a complete general-purpose 3D SLAM or global-position system. Separate calibration and vehicle parameter estimators supply additional information.

`selfdrived` handles engagement and events with monitoring and health inputs. `card` reads incoming CAN and publishes state, consumes carControl, and uses opendbc vehicle-specific interfaces to produce outgoing CAN. Panda microcontroller firmware and opendbc safety policies provide command enforcement separate from the Linux AI process. A full firmware-level safety audit remains outstanding; none of these layers should be disabled or bypassed.

## Data and development workflow

Record sensor data, model outputs and telemetry; replay representative routes against changed algorithms; compare outputs and regressions before hardware tests. Logger/encoder processes are declared by the manager. Upstream tools include replay, simulation, CAN inspection, plotting and log reading.

For a Linux development environment, follow the pinned [tools README](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/tools/README.md):
```bash
git clone https://github.com/macgreene14/openpilot.git
cd openpilot
git submodule update --init --recursive
tools/op.sh setup
source .venv/bin/activate
scons -u
```
These are reference instructions, not a tested installation. Inspect setup scripts first; use an isolated development machine, not a live vehicle.

## Reusable dependencies and licensing

| Project | Why study it |
|---|---|
| [msgq](https://github.com/commaai/msgq) | Local messaging and camera buffer sharing |
| [rednose](https://github.com/commaai/rednose) | Symbolic Kalman-filter generation and execution |
| [tinygrad](https://github.com/tinygrad/tinygrad) | Lightweight inference and GPU compilation |
| [opendbc](https://github.com/commaai/opendbc) | Hardware/protocol abstraction and safety-policy tests |
| [panda](https://github.com/commaai/panda) | Independent embedded communications and safety enforcement |
| [teleoprtc](https://github.com/commaai/teleoprtc) | Real-time remote communication patterns |

The root [license](https://github.com/commaai/openpilot/blob/1b90e806774cb4e1e00b6621da6e5e890a5c3748/LICENSE) is MIT. Preserve the copyright and permission notice; audit each submodule, model artifact and data set separately before redistribution or commercial use. A root license does not automatically cover every dependency or training artifact.

## Related notes

- [UAV applications](UAV_APPLICATIONS.md)
- [Follow-up research roadmap](ROADMAP.md)
