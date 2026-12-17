# ![CAM-BOT](media/readme/cam-bot.svg)

<p align="center">
  <strong>Carrier-assisted Adaptive Manipulation with Bimanual Operational Technology</strong>
</p>

<p align="center">
  <a href="#setup-and-requirements"><img src="media/readme/setup.svg" alt="Setup"></a>
  <a href="#run-the-demo"><img src="media/readme/demo.svg" alt="Run the demo"></a>
  <a href="#find-trial-results"><img src="media/readme/results.svg" alt="Trial results"></a>
  <a href="#repository-map"><img src="media/readme/map.svg" alt="Repository map"></a>
  <a href="#present-the-project"><img src="media/readme/slides.svg" alt="Presentation"></a>
</p>

CAM-BOT simulates CNC machine tending in **ROS 2 Humble**. A UR5 carries a four-joint bimanual placeholder through five stations in RViz. At each station, the coordinator reads live frame transforms (TF), decides whether to move the arms or reposition the carrier, and logs its decision.

<p align="center">
  <strong>Raw input → Staging → Machine → Output → Finished</strong>
</p>

## Project highlights

In the [October trials](experiments/machine_tending/README.md), CAM-BOT completed all five simulated cycles. Physical grasp, collision-free motion and controller-actuated tending remain unverified.

<table align="center">
  <tr>
    <th>Visual cycles completed</th>
    <th>Mean cycle time</th>
    <th>Total carrier repositions</th>
  </tr>
  <tr>
    <td align="center"><strong>5 / 5</strong></td>
    <td align="center"><strong>19.58 s</strong></td>
    <td align="center"><strong>25</strong></td>
  </tr>
</table>

### TOPS team and project files

Explore the project basics and proof of work in the shared folder. The screenshots below show the November 17 TOPS 2 final meeting and TOPS 3 orientation.

<p align="center">
  <a href="https://drive.google.com/drive/folders/13ifAY45tmMbjz3f3jcOhet5Ur64dqfr7?usp=sharing"><img src="media/readme/drive.svg" alt="Project files on Google Drive"></a>
</p>

| Process and learning outcomes | Team meeting |
|:---:|:---:|
| [![Slide outlining the TOP project process, monthly reviews and learning outcomes](media/tops-process-and-outcomes.jpeg)](media/tops-process-and-outcomes.jpeg) | [![CAM-BOT team members and other TOPS participants on Google Meet](media/tops-team-meeting.jpeg)](media/tops-team-meeting.jpeg) |

## Getting started

**First visit?** [Start with setup and requirements](#setup-and-requirements). On CachyOS, follow the [fish and niri setup](#cachyos-with-fish-and-niri).

<details>
<summary><strong>CachyOS quick path (fish + niri + Docker)</strong></summary>

A condensed checklist of the full flow, in order. Each step links to the section with the exact commands and expected output.

**One-time setup**

1. [Install the missing packages](#install-missing-packages), then [enable Docker and add yourself to the `docker` group](#start-docker-and-check-the-graphical-session).
2. **Log out of niri and back in.** Without this, `docker` still needs `sudo` and Xwayland is not initialized.
3. In a fresh graphical terminal, [verify Docker, `DISPLAY` and free disk space](#start-docker-and-check-the-graphical-session). Do not continue until `docker info` works without `sudo`.
4. [Clone the repository, pull Git LFS files and create `.venv`](#2-clone-cam-bot-and-prepare-host-python). Expect `Git LFS fsck OK` and `No broken requirements found`.
5. [Build the patched Humble image](#build-the-patched-humble-image), then [create the `cambot-vscode` container once](#create-the-container-once).
6. [Build and test the workspace](#4-build-and-test-the-workspace) with VS Code tasks 00, 01 and 02. The first launch needs this build.

**Every session**

1. [Start Docker, grant X11 access and start the container](#restart-a-later-session).
2. Run one launch task: **03** original cycle, **13** Scenario 1, **14** Scenario 2 or **15** Scenario 3. Leave it running.
3. Run **04 Observe** and **06 Inspect ROS graph**, then **05 Start one cycle**. Wait for `FINISHED_AT_S5` and the carrier's return HOME.
4. Run **07 Cancel cycle** only to stop a cycle early. A finished cycle does not need it.
5. [Shut down](#shut-down-cam-bot): press **Ctrl+C** in Observe and Launch, confirm the ROS node list is empty, stop the container and revoke X11 access.

</details>

## Run the demo

Open the repository root in VS Code and choose **Terminal → Run Task**. The terminal commands below work from fish or Bash. For a previously set up Docker container, follow [Restart a later session](#restart-a-later-session) first.

Choose one launch task for the scene you want and leave its terminal running.

| VS Code launch task | Terminal command |
|---|---|
| **03** Launch RViz (wait for Start) | `bash tools/workbench.sh launch` |
| **13** Scenario 1: compact shared workspace | `bash tools/workbench.sh launch compact` |
| **14** Scenario 2: stepped-height cell | `bash tools/workbench.sh launch tiered` |
| **15** Scenario 3: precision transfer cell | `bash tools/workbench.sh launch precision` |

Wait for RViz to open, then run the following tasks in order. Leave Observe running in a second terminal. Check that `machine_tending_coordinator` is the **only** publisher on `/joint_states` before starting the cycle from a third terminal.

| VS Code task | Terminal command |
|---|---|
| **04** Observe workflow | `bash tools/workbench.sh observe` |
| **06** Inspect ROS graph | `bash tools/workbench.sh graph` |
| **05** Start one cycle | `bash tools/workbench.sh start` |

Wait for `FINISHED_AT_S5` and the carrier's return HOME. To end a cycle early, run **07 Cancel cycle** and wait for the cancellation to finish. Then follow the same shutdown steps below before opening another scene.

### Switch scenarios

After the carrier returns HOME, press **Ctrl+C** in Observe and in Launch and wait for RViz to close. If you use Docker, keep `cambot-vscode` running and run the following check. It should print no ROS nodes. The command inherits domain `109` from the container. If you changed the launch domain, use `docker exec -e ROS_DOMAIN_ID=YOUR_DOMAIN` in place of `docker exec`.

```sh
docker exec cambot-vscode /cambot_entrypoint.sh ros2 node list --no-daemon
```

Choose the next launch task and repeat **04 Observe → 06 Inspect ROS graph → 05 Start one cycle**. [Scenario guide](docs/demo/DEMO_SCENARIOS.md) · [All task names](.vscode/tasks.json)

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

Show one live cycle and its trial plot. For an offline talk, complete setup steps 1–2. Task 12 (`bash tools/workbench.sh presentation`) generates the deck and serves it on your own machine. To generate just the files, run the commands below in Bash. Open the HTML locally to see recorded events alongside a static RViz image. [Presentation generator](tools/build_presentation.py)

```bash
deck_dir="$(mktemp -d)/slides"
.venv/bin/python tools/build_presentation.py --output "$deck_dir"
printf 'Open %s/CAM-BOT.html\n' "$deck_dir"
```

## Setup and requirements

For live RViz, use a Linux desktop with the patched Ubuntu 22.04 / ROS 2 Humble Docker image or native Ubuntu 22.04 / Humble. For analysis or slides alone, install the host tools in step 1 and complete step 2. VS Code is optional.

### 1. Install host prerequisites

You need internet access, a writable folder and permission to install system packages.

#### CachyOS with fish and niri

##### Install missing packages

Run this in fish to install the missing prerequisites using your existing Pacman package database. For offline work alone, use the package list through `ca-certificates` and skip the Docker and display steps.

```fish
set -l cambot_missing
for pkg in bash git git-lfs python python-pip ca-certificates docker docker-buildx xorg-xhost xorg-xwayland xwayland-satellite
    if not pacman -Q "$pkg" >/dev/null 2>&1
        set -a cambot_missing "$pkg"
    end
end

if set -q cambot_missing[1]
    sudo pacman -S --needed $cambot_missing
end
```

Check Pacman's proposed transaction, including dependencies. If you need to keep your core libraries at their current versions, decline any transaction that would upgrade or replace them. If downloads fail because the package database is stale, resolve that before continuing. Refreshing only the database with `pacman -Sy` and then installing selected packages can cause a partial upgrade.

##### Start Docker and check the graphical session

Enable Docker and add your account to the `docker` group. Membership grants root-level access. [Docker user setup](https://docs.docker.com/engine/install/linux-postinstall/)

```fish
sudo systemctl enable --now docker.service
and sudo usermod -aG docker (id -un)
```

Log out of the niri session and log back in so your terminals pick up the group membership and niri can initialize Xwayland. In a fresh graphical terminal, run:

```fish
docker info --format '{{.ServerVersion}}'
docker buildx version
echo "DISPLAY=$DISPLAY"
xhost
df -h / "$HOME" /var/lib
```

Docker should respond as your regular user. `DISPLAY` should show niri's assigned display, such as `:0` or `:1`, and `xhost` should connect. Check free space on both the checkout filesystem and the filesystem backing Docker's storage before building. [niri Xwayland setup](https://github.com/niri-wm/niri/blob/v26.04/docs/wiki/Xwayland.md) · [Docker storage paths](https://docs.docker.com/engine/daemon/#daemon-data-directory)

#### Ubuntu 22.04

```bash
sudo apt update && sudo apt install git git-lfs python3-venv python3-pip ca-certificates
```

For the Docker route, install Docker Engine with Buildx and `sudo apt install x11-xserver-utils`. On Wayland, install `xwayland` too. Start Docker with `sudo systemctl start docker.service` and confirm `docker info` works as the user who will run the demo. [Docker Engine installation](https://docs.docker.com/engine/install/ubuntu/) · [Docker user setup](https://docs.docker.com/engine/install/linux-postinstall/)

### 2. Clone CAM-BOT and prepare host Python

Run these commands from the folder where you keep projects. If you already have the checkout, open its root and start at `git status`.

```sh
git clone --branch main https://github.com/voidAyush-tsx/CAM-BOT.git
cd CAM-BOT
git status --short --branch
git rev-parse HEAD
git lfs install --local
git lfs pull
git lfs fsck

python3 -m venv .venv
.venv/bin/python -m pip install -r tools/workbench-requirements.txt
.venv/bin/python -m pip check
bash tools/workbench.sh analysis
```

Expect `Git LFS fsck OK`, `No broken requirements found`, and five recorded trials regenerated into a fresh `.cambot-runs/analysis.*` directory. The workbench uses `.venv` for analysis. Leave it deactivated in ROS terminals. [LFS storage notes](docs/GIT_LFS.md) · [Host Python requirements](tools/workbench-requirements.txt)

### 3. Prepare one ROS environment

#### Docker on Linux

##### Build the patched Humble image

Build the patched Humble image from the repository root. The first build needs a readable CA bundle and access to Docker Hub, GitHub, and the Ubuntu and ROS package mirrors. If `docker image inspect cambot-humble:ay13-reproducible` already finds the image you built for this checkout, continue to the container step. [Image recipe and pinned RViz patch](docs/CLOUD_HUMBLE.md)

```sh
docker buildx build --load --progress=plain \
  -f tools/cloud/Dockerfile.humble \
  --secret id=ca,src=/etc/ssl/certs/ca-certificates.crt \
  -t cambot-humble:ay13-reproducible .
```

If your system stores its CA bundle at `/etc/ssl/cert.pem`, use that path for `src`. On x86-64, if the Ubuntu archive times out, add `--build-arg UBUNTU_MIRROR=https://mirrors.mit.edu/ubuntu` or use a reachable mirror carrying Jammy updates and security packages. APT verifies the signed package indexes.

##### Create the container once

After the image build succeeds, run `docker ps -a --filter 'name=^/cambot-vscode$'`. If it lists `cambot-vscode`, follow [Restart a later session](#restart-a-later-session). If no container is listed, run the following block from the repository root in a graphical terminal with `DISPLAY` set. The mounts share the display and this checkout. The matching user ID keeps build outputs writable.

```sh
xhost "+SI:localuser:$(id -un)" &&
docker run -d --pull=never --name cambot-vscode \
  --user "$(id -u):$(id -g)" -w /workspace/CAM-BOT \
  --mount "type=bind,src=$(pwd -P),dst=/workspace/CAM-BOT" \
  --mount type=bind,src=/tmp/.X11-unix,dst=/tmp/.X11-unix,readonly \
  -e DISPLAY="$DISPLAY" -e HOME=/tmp/cambot-vscode-home \
  -e QT_QPA_PLATFORM=xcb -e QT_X11_NO_MITSHM=1 -e LIBGL_ALWAYS_SOFTWARE=1 \
  -e ROS_DOMAIN_ID=109 -e ROS_LOCALHOST_ONLY=1 \
  cambot-humble:ay13-reproducible bash -ec 'mkdir -p "$HOME" && exec sleep infinity'
```

On a host that also has native Humble, set `CAMBOT_CONTAINER=cambot-vscode` in the environment before calling the workbench or starting VS Code to select Docker. [Container setup and replacement](docs/demo/VSCODE.md#1-one-time-setup-on-your-cachyos-laptop)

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

### 4. Build and test the workspace

Run VS Code tasks 00, 01 and 02 or the commands below. Build uses `colcon build --base-paths src` because archived trials contain duplicate packages.

```sh
bash tools/workbench.sh doctor
bash tools/workbench.sh build
bash tools/workbench.sh test
```

Expect **two packages finished**, zero package test failures or errors, and `AY-13 DOC CHECK PASS`. Task 02 reports skipped tests separately. On the host, run `bash tools/workbench.sh offline-test` (task 11) to check the analysis tools and documentation using the Python environment from step 2.

Now [run the demo](#run-the-demo). If Launch reports a missing scenario JSON, rerun **01 Build visual demo** to install the scenario files. If the ROS domain is occupied, stop the previous Launch and Observe tasks. Use the same unused `ROS_DOMAIN_ID` in every terminal if you change the default of `109`.

## Restart and shut down the Docker session

### Restart a later session

Run this in your graphical terminal to start Docker, grant X11 access for your user, and reuse the existing container.

```sh
sudo systemctl start docker.service &&
xhost "+SI:localuser:$(id -un)" &&
docker start cambot-vscode
```

`docker ps --filter name=cambot-vscode` should show the container as `Up`. If `docker start` reports `No such container`, return to [Docker setup](#docker-on-linux) to create it. If the checkout path, image, or `DISPLAY` changed, check `docker inspect cambot-vscode` and follow the [container replacement instructions](docs/demo/VSCODE.md#1-one-time-setup-on-your-cachyos-laptop).

### Shut down CAM-BOT

After the final run, stop Observe and Launch and check for an empty ROS node list as described under [Switch scenarios](#switch-scenarios). Then stop the container, revoke X11 access for your user, and confirm that `docker inspect` prints `exited`. Your results stay in `.cambot-runs/` in the host checkout.

```sh
docker stop cambot-vscode
xhost "-SI:localuser:$(id -un)"
docker inspect --format '{{.State.Status}}' cambot-vscode
```

To stop Docker itself, first run `docker ps` to check for other running containers. If the list is empty, run:

```sh
sudo systemctl stop docker.service docker.socket
```
