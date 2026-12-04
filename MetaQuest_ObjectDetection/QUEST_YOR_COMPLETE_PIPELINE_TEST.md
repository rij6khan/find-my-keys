# Quest → Database → YOR Complete Pipeline Test

This runbook tests the complete data path:

```text
Quest capture
    ↓
Windows FastAPI object-memory server
    ↓
Validated retrieval task
    ↓
YOR claims and downloads the task bundle
    ↓
YOR computes the Quest-to-SLAM transform
    ↓
Optional supervised navigation
```

The retrieval worker does not move the robot. `object_nav.py`, however, can
rotate YOR while searching for all three AprilTags even when final navigation
is disabled. Keep the emergency stop available and clear the test area before
running `object_nav.py`.

## Current experiment values

- Windows memory server: `http://172.25.224.137:8000`
- YOR SSH address: `cv_lab@172.25.254.29`
- Latest validated task: `1a2d0b78cad44b06b1702f8c8ee3c8f5`
- Latest selected observation: `fa10c5d4b1eb4d7e90283163a255d80f`
- Latest session: `quest_session_20261203_203242_561`

The Windows address can change on eduroam. Run `ipconfig` before the test and
replace `172.25.224.137` everywhere below if the `Wi-Fi 2` IPv4 address has
changed.

The server currently has two queued tasks. The worker claims tasks in FIFO
order, so an older task may download before the latest task. Running the worker
continuously, or running `--once` twice, will retrieve both.

## Phase 0 — Safety and prerequisites

Before starting:

- Quest, Windows, and YOR must be able to reach each other.
- The three-tag board must show IDs `0`, `1`, and `2` clearly.
- YOR's ZED publisher, pose publisher, calibration publisher, SLAM status
  publisher, and base-control service must be available before running
  `object_nav.py`.
- A human operator must supervise any robot motion.
- The YOR root filesystem must have free space.

Do not claim a task while YOR shows `0` available space. A claimed task can be
left in `accepted` state if its files cannot be written.

## Phase 1 — Start and verify the Windows server

Open Windows PowerShell:

```powershell
Set-Location "C:\Users\Adhwa\Documents\QuestObjectMemory"
.\.venv\Scripts\Activate.ps1

uvicorn server.memory_server:app --host 0.0.0.0 --port 8000
```

Leave that window open. In a second PowerShell window, verify the current IP:

```powershell
ipconfig
```

Then verify server health using the `Wi-Fi 2` IPv4 address:

```powershell
Invoke-RestMethod `
  -Uri "http://172.25.224.137:8000/automation/health" `
  -TimeoutSec 5 | ConvertTo-Json -Depth 10
```

Expected result:

```json
{
  "status": "ok"
}
```

## Phase 2 — Prepare YOR disk space

Log in from Windows PowerShell:

```powershell
ssh cv_lab@172.25.254.29
```

The prompt should become:

```text
cv_lab@dana-orin:~$
```

Check the filesystem:

```bash
df -h /
```

If `Avail` is `0`, do not start the worker. First try the following scoped
cache/log cleanup:

```bash
sudo apt-get clean
sudo journalctl --vacuum-size=200M
rm -rf -- "$HOME/.cache/pip"
sync
df -h /
```

Aim for at least several hundred MB of free space, preferably 1 GB. If it
still shows `0`, run these read-only diagnostics and review the output before
deleting anything else:

```bash
sudo du -xhd1 / 2>/dev/null | sort -h
du -xhd2 "$HOME" 2>/dev/null | sort -h | tail -50
sudo du -xhd2 /var 2>/dev/null | sort -h | tail -50
sudo lsof +L1 2>/dev/null | sort -k7 -n | tail -30
sudo journalctl --disk-usage
```

## Phase 3 — Install the retrieval workers on YOR

At the YOR prompt:

```bash
cd ~/Documents/find-my-keys/nav
ls -lh object_memory_client.py yor_task_worker.py
```

Both files are required. If either file is missing, exit YOR:

```bash
exit
```

Then copy both files from Windows PowerShell:

```powershell
Set-Location "D:\Robotics design\MetaQuest_ObjectDetection"

scp `
  ".\YOR_find-my-keys\nav\object_memory_client.py" `
  ".\YOR_find-my-keys\nav\yor_task_worker.py" `
  "cv_lab@172.25.254.29:/home/cv_lab/Documents/find-my-keys/nav/"
```

Verify the transfer and Python syntax:

```powershell
ssh cv_lab@172.25.254.29 `
  'cd /home/cv_lab/Documents/find-my-keys/nav && python3 -m py_compile object_memory_client.py yor_task_worker.py && ls -lh object_memory_client.py yor_task_worker.py && echo WORKERS_READY'
```

Do not continue unless `WORKERS_READY` is printed. If `scp` reaches `100%`
and then reports `write remote ... Failure`, the file was not copied
successfully; check YOR disk space again.

## Phase 4 — Test YOR-to-database connectivity

Log in again:

```powershell
ssh cv_lab@172.25.254.29
```

On YOR:

```bash
cd ~/Documents/find-my-keys/nav
export FMK_MEMORY_SERVER="http://172.25.224.137:8000"

python3 object_memory_client.py \
  --server "$FMK_MEMORY_SERVER" \
  health
```

Expected result:

```json
{
  "status": "ok"
}
```

If it times out:

1. Confirm FastAPI is still running on Windows.
2. Confirm the current Windows IPv4 address with `ipconfig`.
3. Confirm Windows Firewall permits TCP port `8000` on the active network.
4. Confirm YOR and Windows can communicate on the network.

## Phase 5A — Retrieve the already queued task

For a one-task retrieval test:

```bash
cd ~/Documents/find-my-keys/nav

python3 yor_task_worker.py \
  --server "$FMK_MEMORY_SERVER" \
  --worker-id "yor-dana-orin" \
  --inbox "$PWD/automation_tasks" \
  --once
```

A successful claim prints:

```text
DATABASE_TASK_READY task=<task_id> object=<observation_id> bundle=<directory>
```

Because an older task is also queued, run the same `--once` command a second
time if the first returned task is not
`1a2d0b78cad44b06b1702f8c8ee3c8f5`.

## Phase 5B — Run automatic continuous retrieval

For the normal experiment, start the worker before confirming the object on
Quest:

```bash
cd ~/Documents/find-my-keys/nav
export FMK_MEMORY_SERVER="http://172.25.224.137:8000"

python3 yor_task_worker.py \
  --server "$FMK_MEMORY_SERVER" \
  --worker-id "yor-dana-orin" \
  --inbox "$PWD/automation_tasks"
```

Leave this terminal running. It polls every two seconds and automatically
downloads each validated task.

Press `Ctrl+C` only when you want to stop the worker.

## Phase 6 — Create a fresh request on Quest

With the Windows server and YOR worker running:

1. Point Quest at the complete AprilTag board.
2. Capture the PRE/reference tag frame(s).
3. Capture/detect the target object.
4. Capture the POST tag frame.
5. Open the object-selection UI.
6. Select the desired object.
7. Confirm the object using the on-headset prompt.

The Windows server must print:

```text
SESSION VALIDATION PASSED
YOR task: CREATED AND QUEUED
Task ID: <new_task_id>
```

Within a few seconds, the YOR worker should print:

```text
DATABASE_TASK_READY task=<new_task_id> object=<observation_id> bundle=<task_directory>
```

This proves the following stages work:

- Quest tag upload
- Quest object/label/image upload
- Server-side AprilTag validation
- Quest object confirmation
- Task creation
- YOR task claiming
- Object/tag bundle download

## Phase 7 — Inspect the downloaded bundle

On YOR:

```bash
cd ~/Documents/find-my-keys/nav
find automation_tasks -name READY.json -printf '%T@ %p\n' | sort -n | tail
```

Set the task directory. For the current latest task:

```bash
export NAV_DIR="$HOME/Documents/find-my-keys/nav"
export TASK_ID="1a2d0b78cad44b06b1702f8c8ee3c8f5"
export TASK_DIR="$NAV_DIR/automation_tasks/$TASK_ID"

cd "$TASK_DIR"
ls -lh
python3 -m json.tool READY.json
```

Expected files:

```text
READY.json
task.json
object.json
object_image.jpg
reference_tag.json
reference_tag.png
post_tag.json
post_tag.png
```

The object-image extension may differ. Always read the exact paths from
`READY.json` instead of assuming the extension.

Check that the task IDs match:

```bash
python3 - <<'PY'
import json
from pathlib import Path

ready = json.loads(Path("READY.json").read_text())
task = json.loads(Path("task.json").read_text())
obj = json.loads(Path("object.json").read_text())

print("task_id:", ready["task_id"])
print("observation_id:", ready["observation_id"])
print("session_id:", ready["session_id"])
print("label:", obj.get("label"))
print("navigation_authorized:", ready["navigation_authorized"])

assert ready["task_id"] == task["task_id"]
assert ready["observation_id"] == obj["observation_id"]
assert ready["session_id"] == obj["session_id"]
print("BUNDLE_IDENTITY_OK")
PY
```

## Phase 8 — Verify YOR transformation dependencies

Use the same Python environment Adam normally uses for `object_nav.py`. For
example, if its configured environment is named `yor-nero`:

```bash
conda activate yor-nero
```

Verify the required modules:

```bash
cd ~/Documents/find-my-keys/nav

python3 - <<'PY'
import cv2
import numpy
import scipy
import commlink
print("OBJECT_NAV_DEPENDENCIES_OK")
PY
```

Also verify that YOR's live publishers/services are running using Adam's
normal launch commands. `object_nav.py` expects:

- `zed/image`
- `zed/pose`
- `zed/calibration`
- `fmk/status`
- YOR base RPC service on port `5557`

The relevant environment variables are:

```bash
export FMK_ZED_HOST="127.0.0.1"
export FMK_YOR_HOST="localhost"
export FMK_SLAM_HOST="127.0.0.1"
```

Change them only if those services run on other machines.

## Phase 9 — Compute the Quest-to-YOR transform

Warning: `object_nav.py` may rotate YOR while searching for all three tags,
even without `--allow-navigation`. Clear the area, supervise YOR, and keep the
emergency stop ready.

Run the transform with final navigation blocked:

```bash
export NAV_DIR="$HOME/Documents/find-my-keys/nav"
export TASK_ID="1a2d0b78cad44b06b1702f8c8ee3c8f5"
export TASK_DIR="$NAV_DIR/automation_tasks/$TASK_ID"

cd "$TASK_DIR"

python3 "$NAV_DIR/object_nav.py" \
  --tag-path "$TASK_DIR/reference_tag.png" \
  --int-json "$TASK_DIR/reference_tag.json" \
  --object-json "$TASK_DIR/object.json" \
  --result-json "$TASK_DIR/yor_result.json"
```

The successful dry run prints the object coordinates in the SLAM world frame
and then prints that final navigation is blocked. Inspect the result:

```bash
python3 -m json.tool "$TASK_DIR/yor_result.json"
```

Expected status:

```json
{
  "status": "ready_to_navigate"
}
```

Do not continue if:

- Any required tag is missing.
- PnP/RANSAC validation fails.
- Reprojection RMSE exceeds the configured threshold.
- The coordinates are non-finite or physically unreasonable.
- The result belongs to a different session or observation.

## Phase 10 — Report the transformed coordinates to the database

```bash
python3 "$NAV_DIR/object_memory_client.py" \
  --server "$FMK_MEMORY_SERVER" \
  report "$TASK_ID" \
  --status ready_to_navigate \
  --result-json "$TASK_DIR/yor_result.json"
```

The server stores the YOR-world coordinates and changes the task status to
`ready_to_navigate`.

## Phase 11 — Optional supervised navigation

Only perform this phase after the transformation result has been independently
checked and the robot area is safe. The lab operator must authorize motion.

```bash
cd "$TASK_DIR"

python3 "$NAV_DIR/object_nav.py" \
  --tag-path "$TASK_DIR/reference_tag.png" \
  --int-json "$TASK_DIR/reference_tag.json" \
  --object-json "$TASK_DIR/object.json" \
  --result-json "$TASK_DIR/yor_result.json" \
  --allow-navigation
```

After successful arrival, inspect and report the result:

```bash
python3 -m json.tool "$TASK_DIR/yor_result.json"

python3 "$NAV_DIR/object_memory_client.py" \
  --server "$FMK_MEMORY_SERVER" \
  report "$TASK_ID" \
  --status completed \
  --result-json "$TASK_DIR/yor_result.json"
```

## Phase 12 — Failure reporting

If transformation or navigation fails, report the failure so the task is not
left active indefinitely:

```bash
python3 "$NAV_DIR/object_memory_client.py" \
  --server "$FMK_MEMORY_SERVER" \
  report "$TASK_ID" \
  --status failed \
  --error "Replace this text with the actual failure reason"
```

## Success checklist

- [ ] Windows `/automation/health` returns `ok`.
- [ ] YOR has free disk space.
- [ ] Both retrieval scripts exist and compile on YOR.
- [ ] YOR health request reaches the Windows server.
- [ ] Quest uploads PRE tags, object records/images, and POST tags.
- [ ] Server validation passes.
- [ ] Server creates a queued task.
- [ ] YOR prints `DATABASE_TASK_READY`.
- [ ] `READY.json` and every referenced file exist.
- [ ] Bundle session and observation IDs match.
- [ ] YOR live ZED/pose/calibration publishers are running.
- [ ] Transform validation succeeds.
- [ ] YOR-world coordinates are reported to the database.
- [ ] Optional navigation is performed only with operator authorization.
- [ ] Final task status becomes `completed` or `failed`.

## Important limitation

The retrieval worker is automatic, but it deliberately does not launch
`object_nav.py`. This separation prevents a newly downloaded database task
from moving the robot without a safety check. To fully automate the final
handoff later, Adam's integration should watch for a new `READY.json`, verify
`navigation_authorized`, run the transformation, apply numerical safety gates,
and only then call the existing navigation stack.
