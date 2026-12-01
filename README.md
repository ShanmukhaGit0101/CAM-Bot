# CAM-BOT

**Carrier-assisted Adaptive Manipulation with Bimanual Operational Technology** simulates CNC machine tending in ROS 2 Humble. A UR5 carries a four-joint bimanual placeholder through five stations.

**Raw input → staging → machine → output → finished**

At each target, the coordinator uses live frame transforms (TF) to choose local arm motion or carrier repositioning and logs the decision. Physical grasp, collision-free motion and controller-actuated tending remain unverified.

**First visit?** [Start with setup and requirements](#setup-and-requirements). On GitHub, select the `docs/team-onboarding` branch to see this guide.

## Run the demo

Open the repository root in VS Code and choose **Terminal → Run Task**, or use Bash from the same directory.

| VS Code task, in order | Bash equivalent |
|---|---|
| `CAM-BOT: 03 Launch RViz (wait for Start)` | `bash tools/workbench.sh launch` |
| `CAM-BOT: 04 Observe workflow` | `bash tools/workbench.sh observe` |
| `CAM-BOT: 06 Inspect ROS graph` | `bash tools/workbench.sh graph` |
| `CAM-BOT: 05 Start one cycle` | `bash tools/workbench.sh start` |

Leave Launch running in terminal 1 and Observe in terminal 2. In terminal 3, check that `machine_tending_coordinator` is the **only** publisher on `/joint_states`, then start the cycle. Look for `FINISHED_AT_S5` and the carrier's return HOME. Press Ctrl-C in Launch and Observe before changing scenes.

Replace task 03 with **13** (`launch compact`, nearby stations share a carrier pose), **14** (`launch tiered`, stepped heights), or **15** (`launch precision`, tighter reach bounds). [Scenario guide](docs/demo/DEMO_SCENARIOS.md) · [All task names](.vscode/tasks.json)

## Repository map

| To work on… | Start here |
|---|---|
| Robot geometry and RViz | Edit the [flange and mounted-arm Xacros](src/carrier_description/urdf/). Preserve the UR5 chain through `tool0`. The [arm-view guide](docs/demo/ARM_PRESENTATION.md) explains the mirrored layout and camera. |
| Stations and scenarios | Edit the [base plan](src/carrier_control/config/machine_tending.json) or the [scenario generator](tools/scenarios/generate_demo_scenarios.py). Rebuild after changing packaged JSON. Station dimensions and visual joint targets are assumptions. S1–S4 controller targets lack validation and S5's is unset. |
| Workflow and logging | Task steps, coordination, reach checks and trial metrics live in the [control package](src/carrier_control/carrier_control/). [ROS topics and services](docs/INTERFACES.md) |
| Mechanical models and studies | [CAD-model/](CAD-model/) holds the SolidWorks parts and assemblies, STEP model and JPG previews. [design/](design/) holds candidate geometry, load estimates and clearance studies. The live RViz model comes from the Xacros under [src/](src/). |
| Mock controllers | The optional [controller testbed](src/carrier_controller_testbed/) exercises controller feedback. Follow its [separate setup](docs/controllers/TASK7_CONTROLLER.md). |
| Results and project history | [experiments/](experiments/) holds methods and published runs. [Evidence](docs/evidence/) and [verification reports](artifacts/verification/) support the [status matrix](docs/STATUS.md) and [AY ledger](docs/ayush/ledger.json). [Earlier reports](docs/progress/), [waypoints](config/) and [recordings](media/) retain their original paths. |

For design rationale, team roles and review conventions, see [decisions](docs/DECISIONS.md), [task allocation](docs/TASK_ALLOCATION.md) and [contributing](CONTRIBUTING.md). [Apache 2.0 license](LICENSE)

## Find trial results

- **Your run.** Launch prints a fresh `.cambot-runs/run.*/` directory. Task 04 saves topic logs in a separate `observers.*` folder. Keep `trials.csv`, `trials.events.jsonl`, `plan.json` and `source-commit.txt` together. In `CAM-BOT: 08 Analyze new trial`, enter the absolute **host** path to the CSV. The Bash equivalent is `bash tools/workbench.sh analyze-run "$csv"`, where `csv` is that host path. See `analysis/` for plots and `motion/` for joint travel.
- **Published result.** The fixed October experiment recorded **5/5 successful visual cycles**, **19.579117 s** mean cycle time and **25 visual carrier repositions**. Task 09 (`bash tools/workbench.sh analysis`) reproduces the plots in a fresh folder. Keep the sealed captures and plots at their recorded paths. The November layouts have one recorded run each. [October methods and data](experiments/machine_tending/README.md) · [November results](docs/evidence/DELIVERY/scenarios_20261116/README.md)

## Present the project

Show one live cycle and its trial plot. For an offline talk, complete setup steps 1–2. Task 12 (`bash tools/workbench.sh presentation`) generates the deck and serves it on your own machine. To generate just the files, run the commands below. Open the HTML locally to see recorded events alongside a static RViz image. [Presentation generator](tools/build_presentation.py)

```bash
deck_dir="$(mktemp -d)/slides"
.venv/bin/python tools/build_presentation.py --output "$deck_dir"
printf 'Open %s/CAM-BOT.html\n' "$deck_dir"
```

## Setup and requirements

For live RViz, use **Bash on a Linux desktop** with the team's patched Docker image or native Ubuntu 22.04/Humble. For analysis or slides alone, complete steps 1–2. VS Code is optional.

### 1. Get the team checkout

You need internet access, a writable folder and permission to install system packages. Install Git, LFS, Python and system certificates for your host:

| Host | One-time prerequisite command |
|---|---|
| Ubuntu 22.04 | `sudo apt update && sudo apt install git git-lfs python3-venv python3-pip ca-certificates` |
| CachyOS | `sudo pacman -S --needed git git-lfs python python-pip ca-certificates` |

Open a terminal in the folder where you keep projects. Use the HTTPS clone command below. If you already have this branch checked out, open that repository root and skip the first two lines. Run all later commands from the root.

```bash
git clone --branch docs/team-onboarding https://github.com/voidAyush-tsx/CAM-BOT.git
cd CAM-BOT
git status --short --branch
git rev-parse HEAD
git lfs install --local
git lfs pull
git lfs fsck
```

Check the branch, commit and `Git LFS fsck OK` before using the data. [LFS storage notes](docs/GIT_LFS.md)

### 2. Prepare host Python

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r tools/workbench-requirements.txt
.venv/bin/python -m pip check
```

The [requirements file](tools/workbench-requirements.txt) pins or bounds NumPy, SciPy, Matplotlib, PyYAML and python-pptx. The workbench selects this venv for analysis. Leave it deactivated in ROS terminals.

### 3. Prepare one ROS environment

<details>
<summary><strong>Docker on Linux — team RViz environment</strong></summary>

Install Docker Engine, Buildx and the display utilities for your desktop:

- **CachyOS:** `sudo pacman -S --needed docker docker-buildx xorg-xhost`. For Wayland, also install `xorg-xwayland`.
- **Ubuntu:** Follow [Docker Engine installation](https://docs.docker.com/engine/install/ubuntu/) including the Buildx plugin. Install `xhost` with `sudo apt install x11-xserver-utils`. For Wayland, also install `xwayland`.

Start Docker with `sudo systemctl start docker`. Run `docker info` as the same user who will launch VS Code. If it reports a socket permission error, have your administrator enable Docker access for that account, then sign out and back in before retrying. [Docker user setup](https://docs.docker.com/engine/install/linux-postinstall/)

Run this **in a desktop terminal**. Building a missing image requires a readable system CA bundle and access to Docker Hub, GitHub and the Ubuntu and ROS package mirrors. [Image recipe and pinned RViz patch](docs/CLOUD_HUMBLE.md)

On x86-64, if the Ubuntu archive times out on your network, set `export UBUNTU_MIRROR=https://mirrors.mit.edu/ubuntu` before the block, or use a reachable Ubuntu mirror carrying Jammy updates and security packages. APT verifies the signed package indexes.

```bash
(
  set -e
  docker info --format '{{.ServerVersion}}'
  docker buildx version
  test -n "${DISPLAY:-}" && test -d /tmp/.X11-unix || { echo 'Open a graphical desktop terminal'; exit 1; }
  if ! docker image inspect cambot-humble:ay13-reproducible >/dev/null 2>&1; then
    ca_bundle=/etc/ssl/certs/ca-certificates.crt
    test -r "$ca_bundle" || ca_bundle=/etc/ssl/cert.pem
    test -r "$ca_bundle"
    docker buildx build --load -f tools/cloud/Dockerfile.humble --build-arg UBUNTU_MIRROR \
      --secret "id=ca,src=$ca_bundle" -t cambot-humble:ay13-reproducible .
  fi
)
```

**Existing container?** Check its image, mount and `DISPLAY` with `docker inspect cambot-vscode`. If they match, rerun the `xhost` command and use `docker start cambot-vscode`. If they differ, follow the [replacement instructions](docs/demo/VSCODE.md). On hosts with native Humble too, export `CAMBOT_CONTAINER=cambot-vscode` in each shell and before starting VS Code to select Docker.

**New container?** Create it once. The mounts share the display and checkout. The matching user ID keeps build outputs writable.

```bash
xhost "+SI:localuser:$(id -un)" &&
docker run -d --pull=never --name cambot-vscode \
  --user "$(id -u):$(id -g)" -w /workspace/CAM-BOT \
  --mount "type=bind,src=$(pwd -P),dst=/workspace/CAM-BOT" \
  --mount type=bind,src=/tmp/.X11-unix,dst=/tmp/.X11-unix,readonly \
  -e DISPLAY="$DISPLAY" -e HOME=/tmp/cambot-vscode-home \
  -e QT_QPA_PLATFORM=xcb -e QT_X11_NO_MITSHM=1 -e LIBGL_ALWAYS_SOFTWARE=1 \
  -e ROS_DOMAIN_ID=109 -e ROS_LOCALHOST_ONLY=1 \
  cambot-humble:ay13-reproducible bash -c 'mkdir -p "$HOME" && exec sleep infinity'
```

</details>

<details>
<summary><strong>Native Ubuntu 22.04 — ROS 2 Humble</strong></summary>

Use Ubuntu **22.04 (Jammy)** with a UTF-8 locale. Check `locale charmap` for `UTF-8`. On a fresh installation, enable Universe, install the ROS repository configuration and apply Ubuntu's pending system updates before installing ROS. If `apt-cache policy ros-humble-desktop` already shows a candidate, skip the repository setup block. [Official Humble installation and locale instructions](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)

```bash
(
  set -e
  . /etc/os-release
  test "${VERSION_CODENAME:-}" = jammy
  sudo apt update
  sudo apt install software-properties-common curl ca-certificates
  sudo add-apt-repository -y universe
  release_url="$(curl -fsSL -o /dev/null -w '%{url_effective}' https://github.com/ros-infrastructure/ros-apt-source/releases/latest)"
  version="${release_url##*/}"
  deb="$(mktemp -d)/ros2-apt-source.deb"
  curl -fL "https://github.com/ros-infrastructure/ros-apt-source/releases/download/$version/ros2-apt-source_${version}.jammy_all.deb" -o "$deb"
  sudo dpkg -i "$deb"
  sudo apt update
  apt-cache policy ros-humble-desktop
)
```

Once apt lists a candidate, run the following from this checkout. In a prepared Humble Distrobox, run these ROS commands inside the box with a working display.

```bash
sudo apt update
sudo apt install ros-humble-desktop ros-dev-tools liburdfdom-tools
set +u
source /opt/ros/humble/setup.bash
if [ ! -f /etc/ros/rosdep/sources.list.d/20-default.list ]; then sudo rosdep init; fi
rosdep update
rosdep install --from-paths src/carrier_description src/carrier_control --ignore-src --rosdistro humble -y
ros2 pkg prefix rviz2
ros2 pkg prefix ur_description
```

Rosdep installs the two packages' declared ROS, Xacro, TF, message and test dependencies. Use a desktop terminal with `DISPLAY` set. On Wayland/niri use `QT_QPA_PLATFORM=xcb` and `LIBGL_ALWAYS_SOFTWARE=1` (the demo wrapper sets these defaults). The Docker route includes the project's verified RViz shutdown patch.

</details>

### 4. Build, test and run one cycle

Run VS Code tasks 00, 01 and 02 or the commands below. Build uses `colcon build --base-paths src` because archived trials contain duplicate packages.

```bash
bash tools/workbench.sh doctor
bash tools/workbench.sh build
bash tools/workbench.sh test
```

Expect **two packages finished**, zero package test failures or errors, and `AY-13 DOC CHECK PASS`. Task 02 reports skipped tests separately. On the host, run `bash tools/workbench.sh offline-test` (task 11) to check the analysis tools and documentation using the Python environment from step 2.

Now [run the demo](#run-the-demo). If Launch reports a missing scenario JSON, rebuild this checkout. If the ROS domain is occupied, stop your previous Launch and Observe terminals. Use the same unused `ROS_DOMAIN_ID` everywhere if you change the default of 109.

For task 08, replace the container prefix `/workspace/CAM-BOT/` with your host checkout path. After stopping Launch and Observe, check for an empty node list, stop the Docker container and revoke display access.

```bash
docker exec -e ROS_DOMAIN_ID="${ROS_DOMAIN_ID:-109}" cambot-vscode /cambot_entrypoint.sh ros2 node list --no-daemon
docker stop cambot-vscode
xhost "-SI:localuser:$(id -un)"
```
