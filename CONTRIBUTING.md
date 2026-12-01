# Contributing to CAM-BOT

Start with the [repository map](README.md#repository-map) to find the package,
study or evidence record that owns your change.

## Before your first commit

```bash
git config --local user.name  "Your Name"
git config --local user.email "you@example.com"
git lfs install --local
git lfs pull
```

Git identity is needed to **commit**. GitHub credentials are needed to **push**.
They are separate — an unset identity will block a commit even when GitHub auth
is fine.

## Branches

Use a short-lived branch for one reviewable change. For new work, check your
working tree and branch from the team's current `origin/main`. If your change
depends on an unmerged feature, record that base in the review. For example,
from a clean checkout:

```bash
git status --short --branch
git fetch origin
git switch -c docs/demo-notes origin/main
```

- Never push experimental or broken code directly to `main`.
- Create a feature branch for any substantial work.
- Review before merging to `main`.

## Commit messages

```text
feat:     add inverse kinematics solver
fix:      correct transformation matrix
docs:     update system architecture
test:     add workspace validation
refactor: reorganize ROS packages
chore:    update gitignore
```

Keep commits small and meaningful. Avoid "Add files via upload" — commit from
the command line so history stays reviewable.

## What not to commit

Covered by `.gitignore`:

```text
__pycache__/  *.pyc  build/  install/  log/  .venv/  .cambot-runs/
```

Keep rehearsal logs and bags in your local run directory. For evidence that
will support a result, use a new dated capture with the source revision, inputs
and observed outcome. Keep published raw data, snapshots, checksums and plots
at their original paths. The [LFS rules](.gitattributes) cover new CSVs, bag
databases and selected media, with [explicit exceptions for legacy blobs](docs/GIT_LFS.md).

## Filenames

- Lowercase with hyphens for directories: `exp01-upper-arm-10pct/`
- **No spaces.** No colons — files like
  `Screencast from 08-28-2026 02:16:43 AM.webm` cannot be checked out on Windows.
- No trailing space before an extension (`task1_chat .md`).

## Documentation

- **Status goes in `docs/STATUS.md` only.** Do not duplicate progress tables
  into other files — they will contradict each other, and they already have.
- Write documentation for a reader, not as a chat transcript. No "Absolutely,
  here is…", no "in the next chat", no prompts addressed to an assistant.
- Record design decisions in `docs/DECISIONS.md` with the reasoning, not just
  the outcome.
- If a document describes code, that code must be committed. Prose describing
  uncommitted work is how Phase 4 ended up unreproducible.

## Portability

No absolute paths. Use ROS package discovery (`ament_index`, `$(find pkg)`) and
relative paths. Anyone with Ubuntu 22.04 + ROS 2 Humble should reproduce the
work from a fresh clone.

Verify with:

```bash
rg -n '/home/' -g '*.py' -g '*.yaml' -g '*.xacro' src tools
```

## Before opening a PR

Use the [workbench setup](docs/demo/VSCODE.md) for the host Python dependencies and
Humble environment. From the root, run the checks relevant to your change:

```bash
bash tools/workbench.sh offline-test
bash tools/workbench.sh build
bash tools/workbench.sh test
```

For a robot or scenario change, also [run the affected scene](README.md#run-the-demo)
and record the terminal result and run path. In the review, identify the files
changed, commands run and any failures or skips. If a task's disposition
changes, update [status](docs/STATUS.md) and its [evidence ledger](docs/ayush/ledger.json).

The [documentation checker](tools/check_ay13_docs.py) compares every tracked
`src/` file with the [maintained source inventory](artifacts/verification/source_inventory.json).
When changing package files, include the corresponding paths and SHA-256 updates
in your diff. The older inventory under `docs/evidence/AY-13/cross_validation/`
belongs to the recorded checkout.
