# CAM-BOT

**Carrier-assisted Adaptive Manipulation with Bimanual Operational Technology** is a ROS 2 Humble visual simulation of CNC machine tending. A UR5 carries a four-joint bimanual placeholder between five stations. At each target the coordinator uses TF and a geometric reachability check to decide whether the local arms can proceed or the carrier needs to reposition. The trial records those decisions and the workpiece state. Physical grasp, collision-free motion and controller-actuated tending remain unverified.

| I want to… | Start here |
|---|---|
| Run one cycle in RViz | [Run the demo](#run-the-demo) |
| Change the mounted robot, workflow or station layout | [Change the robot or scenarios](#change-the-robot-or-scenarios) |
| Inspect my trial or reproduce the published plots | [Find trial results](#find-trial-results) |
| Give a live or offline presentation | [Present the project](#present-the-project) |
| Decide where a contribution belongs | [Repository map](#repository-map) and [contributing guide](CONTRIBUTING.md) |

## Run the demo

1. Open the repository root in VS Code. For a fresh private checkout, use your team's GitHub credentials and run `git lfs install --local` and `git lfs pull` from the clone so the data and presentation assets are available.
2. Follow the [VS Code setup](docs/demo/VSCODE.md) for the host Python dependencies and, on CachyOS, the patched Humble GUI container, checkout mount and display. On native Ubuntu 22.04, use the [Humble dependency and build instructions](docs/ayush/README.md#clean-checkout-quick-start). The core build is scoped to `colcon build --base-paths src --symlink-install --packages-select carrier_description carrier_control` because archived trials include copies of those packages.
3. Choose **Terminal → Run Task**. Run the following tasks in order. Each command in the right column is an alternative to its VS Code task, run from the repository root.

| VS Code task | Terminal equivalent |
|---|---|
| `CAM-BOT: 00 Check environment` | `bash tools/workbench.sh doctor` |
| `CAM-BOT: 01 Build visual demo` | `bash tools/workbench.sh build` |
| `CAM-BOT: 02 Test core packages` | `bash tools/workbench.sh test` |
| `CAM-BOT: 03 Launch RViz (wait for Start)` | `bash tools/workbench.sh launch` |
| `CAM-BOT: 04 Observe workflow` | `bash tools/workbench.sh observe` |
| `CAM-BOT: 06 Inspect ROS graph` | `bash tools/workbench.sh graph` |
| `CAM-BOT: 05 Start one cycle` | `bash tools/workbench.sh start` |

Leave Launch and Observe running in their own terminals. Before Start, check that `machine_tending_coordinator` is the sole publisher on `/joint_states`. Watch the workpiece go from raw input through staging, machine and output to `FINISHED_AT_S5`, followed by the carrier's return HOME. Stop Launch and Observe with Ctrl-C in each terminal before starting another scene. The launch terminal prints the run directory.

**To try a different layout**, replace task 03 with one row below. Use the same Observe, Graph and Start tasks. Build once after pulling new scenario files so the ROS package installs them.

| VS Code launch task | Terminal equivalent | What to watch |
|---|---|---|
| `CAM-BOT: 13 Scenario 1: compact shared workspace` | `bash tools/workbench.sh launch compact` | Nearby station pairs share a carrier pose. |
| `CAM-BOT: 14 Scenario 2: stepped-height cell` | `bash tools/workbench.sh launch tiered` | Local arm poses change across stations of unequal height. |
| `CAM-BOT: 15 Scenario 3: precision transfer cell` | `bash tools/workbench.sh launch precision` | Offset targets use tighter reachability bounds. |

The [task definitions](.vscode/tasks.json) call the [workbench script](tools/workbench.sh). Its [presentation launcher](tools/present_demo.sh) selects the installed configuration, writes the effective mirrored-arm plan into the run directory, and launches RViz with manual Start. The [direct ROS quick start](docs/ayush/README.md#clean-checkout-quick-start) exercises the underlying visual launch. See the [arm presentation guide](docs/demo/ARM_PRESENTATION.md) for the display and motion differences.

## Change the robot or scenarios

| Change | Edit here | Why |
|---|---|---|
| Flange or mounted arm geometry | [carrier_flange.xacro](src/carrier_description/urdf/carrier_flange.xacro) and [dual_arm.xacro](src/carrier_description/urdf/dual_arm.xacro) | Preserve the official UR5 chain through `tool0`. CAM-BOT attaches there via `carrier_flange → carrier_flange_interface → dual_arm_base_link`. |
| Presentation geometry, arm arrangement or camera | [presentation_model.py](src/carrier_description/carrier_description/presentation_model.py), [visual_motion.py](src/carrier_control/carrier_control/visual_motion.py) and [dual_arm_presentation.rviz](src/carrier_description/rviz/dual_arm_presentation.rviz) | The [demo launch](src/carrier_description/launch/dual_arm_demo.launch.py) selects the drawing style and applies the arm layout from the effective plan. |
| Default stations, visual joint targets, workspace or step sequence | [machine_tending.json](src/carrier_control/config/machine_tending.json) | The renderer and coordinator both read the plan. Dimensions and `visual_carrier_joints` are simulation assumptions. S1–S4 controller targets lack validation and S5's is unset. |
| Compact, tiered or precision layout | [scenario generator](tools/scenarios/generate_demo_scenarios.py) and [package configs](src/carrier_control/config/) | The three `scenario_*.json` files are generated from the base plan and a retained carrier model. Follow the [edit, regenerate and check workflow](docs/demo/DEMO_SCENARIOS.md#configuration-generation-and-verification). |
| Runtime behavior or trial logging | [FSM](src/carrier_control/carrier_control/machine_tending_fsm.py), [coordination policy](src/carrier_control/carrier_control/coordination_policy.py), [ROS coordinator](src/carrier_control/carrier_control/machine_tending_coordinator.py) and [metrics](src/carrier_control/carrier_control/metrics.py) | The FSM drives task transitions, the policy decides when to reposition, and the coordinator connects them to ROS and the trial logger. See [interfaces](docs/INTERFACES.md) for topics and services. |

After editing, rebuild and test the core packages with tasks 01 and 02. Rehearse the affected scene in a fresh run. Package regressions live alongside [control](src/carrier_control/test/) and [description](src/carrier_description/test/). The [architecture](docs/ARCHITECTURE.md) and [design decisions](docs/DECISIONS.md) explain the attachment, coordination and evidence choices.

## Find trial results

| Which result? | Where to look and how to read it |
|---|---|
| My latest workbench run | Open the printed `.cambot-runs/run.*/` in your checkout. Keep `plan.json`, `source-commit.txt`, `trials.csv` and its sibling `trials.events.jsonl` together. Task 04 writes topic logs to a separate `observers.*` folder. |
| Plots for my run | Run `CAM-BOT: 08 Analyze new trial` and paste the absolute **host** path to that CSV. Open the newly printed `.cambot-runs/analysis.*/analysis/` for trial metrics and its sibling `motion/` for joint excursions. |
| Published five-trial experiment | The [AY-10 capture](experiments/machine_tending/runs/ay10-visual-20261015-03/) contains [raw inputs](experiments/machine_tending/runs/ay10-visual-20261015-03/raw/) and [published plots and tables](experiments/machine_tending/runs/ay10-visual-20261015-03/raw_analysis/). Run `CAM-BOT: 09 Reproduce five-trial analysis` to regenerate into a fresh local directory. |
| Results for the four presentation layouts | The [November scenario record](docs/evidence/DELIVERY/scenarios_20261116/README.md) has one visual cycle per layout, with the effective plans, logs and motion reports. Each layout is a separate case. |

The October qualifying run recorded **5/5 successful visual cycles**, a **19.579117 s** mean cycle time and **25 completed visual carrier repositions**. The [experiment methods](experiments/machine_tending/README.md) define the timing boundary and explain why the two preliminary captures are counted separately. Keep raw files, source snapshots, checksums and published analyses at their recorded paths so others can reproduce these figures.

## Present the project

Use the [one-cycle demo guide](presentation/DEMO_GUIDE.md) for rehearsal and the [results walkthrough](presentation/RESULTS_WALKTHROUGH.md) to explain a run. For a room without ROS, open the [offline HTML replay](presentation/CAM-BOT.html) locally, or run `CAM-BOT: 12 Open presentation server` and visit `http://127.0.0.1:8765/CAM-BOT.html`. The replay shows recorded events with a static RViz image. The [presentation package](presentation/README.md) includes the editable slides, PDF, speaker notes, report and contribution record.

## Repository map

| Location | What belongs here and why |
|---|---|
| [src/](src/) | The two live ROS packages above, plus the optional [controller testbed](src/carrier_controller_testbed/). The testbed exercises controller protocols with mock feedback in its [own setup](docs/controllers/TASK7_CONTROLLER.md). |
| [docs/demo/](docs/demo/) and [tools/scenarios/](tools/scenarios/) | Demo setup, RViz arm view and layout guides. The scenario tools generate the packaged layouts, replay them, and measure joint motion. Their regression tests sit beside the scripts. |
| [docs/controllers/](docs/controllers/) and [tools/controllers/](tools/controllers/) | Bring-up guides, probes and benchmarks for the optional mock controllers. Use the runner in this directory when working on feedback or action handling. |
| [tools/](tools/) and [.vscode/](.vscode/) | The shared workbench, evidence capture commands and editor tasks. CAD tooling lives in [tools/cad/](tools/cad/), and reproducible Humble images in [tools/cloud/](tools/cloud/). |
| [design/](design/) | [Bimanual concept and load screen](design/bimanual_concept/README.md) and [compact module CAD and clearance study](design/compact_module/README.md). Keep candidate geometry here while evaluating it. The live demo loads the package Xacros. |
| [experiments/](experiments/) | Methods, inputs, analysis scripts and dated results for [machine tending](experiments/machine_tending/README.md), [workspace studies](experiments/workspace/README.md) and [mass sensitivity](experiments/mass_sensitivity/README.md). Retain each published capture under its original run path. |
| `.cambot-runs/` | Ignored local rehearsal outputs. Use a fresh directory per run or analysis so teammates can trace figures to a specific plan and CSV. |
| [docs/evidence/](docs/evidence/) and [artifacts/verification/](artifacts/verification/) | Retained acceptance records, failures, logs and machine-readable reports. Cite the specific run or gate when making a claim. |
| [docs/STATUS.md](docs/STATUS.md) and [AY ledger](docs/ayush/ledger.json) | The status matrix owns task dispositions. The ledger ties each AY item to commands and evidence. The [independent repeat](docs/evidence/AY-13/independent_repeat.md) and [closeout decision](docs/PROJECT_CLOSEOUT.md) explain the accepted visual scope. |
| [config/](config/), [Task2/](Task2/), [media/](media/), [docs/reference/](docs/reference/) and [docs/progress/](docs/progress/) | Historical waypoints, original reports, recordings, briefs and phase notes retain their paths for provenance. The [installed legacy waypoint source](src/carrier_control/config/waypoints.yaml) serves the earlier carrier-only cycle. |
| [presentation/](presentation/README.md) | Audience-facing exports and speaker material point back to the measurements and evidence used in the talk. |

For team roles see [task allocation](docs/TASK_ALLOCATION.md). For branch and review conventions see [contributing](CONTRIBUTING.md). CAM-BOT uses the [Apache 2.0 license](LICENSE).
