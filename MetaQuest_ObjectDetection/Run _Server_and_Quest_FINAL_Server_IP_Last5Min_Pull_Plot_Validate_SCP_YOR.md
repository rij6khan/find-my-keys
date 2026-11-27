# 0. Start the object-memory server and update the Quest/YOR IP

The Windows object-memory server runs on port `8000`.

Current tested server address:

```text
http://10.78.2.200:8000
```

## 0.1 Start the memory server

Open a separate Windows PowerShell window and run:

```powershell
Set-Location "C:\Users\Adhwa\Documents\QuestObjectMemory"

uvicorn server.memory_server:app --host 0.0.0.0 --port 8000
```

Keep this PowerShell window open while running the Quest/YOR experiment.

## 0.2 Verify the server

From another Windows PowerShell window:

```powershell
curl http://10.78.2.200:8000/health
```

You can also verify the local process directly:

```powershell
curl http://127.0.0.1:8000/health
```

## 0.3 Update the Quest/YOR server IP whenever the network changes

The IP-update utility is:

```text
D:\Robotics design\MetaQuest_ObjectDetection\Update-MemoryServerIp.ps1
```

Run once whenever the network changes:

```powershell
powershell.exe -ExecutionPolicy Bypass -File "D:\Robotics design\MetaQuest_ObjectDetection\Update-MemoryServerIp.ps1"
```

## 0.4 Continuously watch for IP changes

```powershell
powershell.exe -ExecutionPolicy Bypass -File "D:\Robotics design\MetaQuest_ObjectDetection\Update-MemoryServerIp.ps1" -Watch
```

Keep this running in a separate PowerShell window if the network may change during testing.

## 0.5 Update the IP and automatically deploy the YOR client

```powershell
powershell.exe -ExecutionPolicy Bypass -File "D:\Robotics design\MetaQuest_ObjectDetection\Update-MemoryServerIp.ps1" -DeployToYor
```

The utility updates the Unity components, scene overrides, and the YOR Python client.

The current tested IP is:

```text
10.78.2.200
```

After an IP change, verify the new server address:

```powershell
curl http://<NEW_IP>:8000/health
```

Only continue with the Quest capture workflow after the server responds successfully.

---

# Final Quest Workflow: Last 5 Minutes → Same Session Check → Pull → Plot → PASS Gate → SCP to YOR

Run everything in this document from **Windows PowerShell** unless a section explicitly says YOR Bash.

This workflow:

1. Searches only the **last 5 minutes** on the Quest.
2. Pulls JSON metadata first.
3. Finds the **newest session containing both tag and object records**.
4. Keeps only records with the same `session_id`.
5. Verifies the required order: **PRE tags → objects → POST tags**.
6. Creates a clean final session folder.
7. Pulls only the matching tag PNGs and object JPGs.
8. Copies the plotting tools.
9. Runs both PRE/POST plots.
10. Reads the numerical PASS/FAIL metrics.
11. Transfers the session to YOR **only when the world-stability check passes**.

---

## 1. Pull metadata from only the last 5 minutes and select one valid session

```powershell
Set-Location "D:\Robotics design\MetaQuest_ObjectDetection"

$Device = "2G97C5ZJ3503Z1"

$NavRoot = "D:\Robotics design\MetaQuest_ObjectDetection\YOR_find-my-keys\nav"

$TagRemote   = "/sdcard/Android/data/com.samples.passthroughcamera/files/QuestAprilTagCaptures"
$JsonRemote  = "/sdcard/Android/data/com.samples.passthroughcamera/files/QuestObjectMemory/Json"
$ImageRemote = "/sdcard/Android/data/com.samples.passthroughcamera/files/QuestObjectMemory/Images"

$PlotTools = "$NavRoot\PlotTools"

$YorUser  = "cv_lab"
$YorHost  = "172.25.254.29"
$YorInput = "/home/cv_lab/Documents/find-my-keys/nav/v2/input"

# Check Quest connection
npx -y @meta-quest/hzdb -d $Device shell "echo QUEST_CONNECTED"

# Create temporary staging folder
$Stamp = Get-Date -Format "yyyyMMdd_HHmmss"

$StageRoot = "$NavRoot\QuestStage_$Stamp"

New-Item -ItemType Directory -Force `
    "$StageRoot\TagJson", `
    "$StageRoot\ObjectJson" | Out-Null

Write-Host "`n===== STAGING FOLDER ====="
Write-Host $StageRoot

# Find files created ONLY during the last 5 minutes
$Recent = npx -y @meta-quest/hzdb --format plain -d $Device shell `
"find $TagRemote $JsonRemote $ImageRemote -type f -mmin -5 -print"

$Recent = @(
    $Recent |
    Where-Object { $_ -match "^/sdcard/" }
)

Write-Host "`n===== QUEST FILES FROM LAST 5 MINUTES ====="
$Recent

if ($Recent.Count -eq 0) {
    throw "No Quest files were found during the last 5 minutes."
}

# Pull tag JSON metadata
$RecentTagJson = $Recent |
Where-Object {
    $_ -like "*QuestAprilTagCaptures*" -and
    $_ -like "*.json"
}

foreach ($Remote in $RecentTagJson) {

    $Name = [System.IO.Path]::GetFileName($Remote)

    Write-Host "Pulling TAG JSON:" $Name

    npx -y @meta-quest/hzdb -d $Device files pull `
        "$Remote" `
        "$StageRoot\TagJson\$Name"
}

# Pull object JSON metadata
$RecentObjectJson = $Recent |
Where-Object {
    $_ -like "*QuestObjectMemory/Json*" -and
    $_ -like "*.json"
}

foreach ($Remote in $RecentObjectJson) {

    $Name = [System.IO.Path]::GetFileName($Remote)

    Write-Host "Pulling OBJECT JSON:" $Name

    npx -y @meta-quest/hzdb -d $Device files pull `
        "$Remote" `
        "$StageRoot\ObjectJson\$Name"
}

# Build metadata records
$Records = @()

Get-ChildItem "$StageRoot\TagJson" -Filter "quest_tag_*.json" |
ForEach-Object {

    $j = Get-Content $_.FullName -Raw | ConvertFrom-Json

    if ($j.session_id -and $j.timestamp) {

        $Records += [PSCustomObject]@{
            Type      = "TAG"
            Name      = $_.BaseName
            Label     = ""
            Session   = $j.session_id
            Timestamp = [datetime]$j.timestamp
            LocalJson = $_.FullName
        }
    }
}

Get-ChildItem "$StageRoot\ObjectJson" -Filter "*.json" |
ForEach-Object {

    $j = Get-Content $_.FullName -Raw | ConvertFrom-Json

    if ($j.session_id -and $j.timestamp) {

        $Records += [PSCustomObject]@{
            Type      = "OBJECT"
            Name      = $_.BaseName
            Label     = $j.label
            Session   = $j.session_id
            Timestamp = [datetime]$j.timestamp
            LocalJson = $_.FullName
        }
    }
}

if ($Records.Count -eq 0) {
    throw "No valid tag/object metadata records were found."
}

# Show sessions found in the last 5 minutes
Write-Host "`n===== SESSIONS FOUND IN LAST 5 MINUTES ====="

$Candidates = $Records |
Group-Object Session |
ForEach-Object {

    $g = $_.Group

    [PSCustomObject]@{
        Session     = $_.Name
        TagCount    = @($g | Where-Object Type -eq "TAG").Count
        ObjectCount = @($g | Where-Object Type -eq "OBJECT").Count
        FirstTime   = ($g | Sort-Object Timestamp | Select-Object -First 1).Timestamp
        LastTime    = ($g | Sort-Object Timestamp | Select-Object -Last 1).Timestamp
    }
} |
Sort-Object LastTime -Descending

$Candidates | Format-Table -AutoSize

# Select the newest session that contains BOTH tags and objects
$Selected = $Candidates |
Where-Object {
    $_.TagCount -gt 0 -and
    $_.ObjectCount -gt 0
} |
Sort-Object LastTime -Descending |
Select-Object -First 1

if (-not $Selected) {
    throw "No recent session contains both tag and object records."
}

$SelectedSession = $Selected.Session

Write-Host "`n===== SELECTED NEWEST COMMON SESSION ====="
Write-Host $SelectedSession

$SessionRecords = @(
    $Records |
    Where-Object Session -eq $SelectedSession |
    Sort-Object Timestamp
)

Write-Host "`n===== SELECTED SESSION TIMELINE ====="

$SessionRecords |
Format-Table Type, Name, Label, Session, Timestamp -AutoSize

# Verify PRE -> OBJECTS -> POST structure
$ObjectRecords = @(
    $SessionRecords |
    Where-Object Type -eq "OBJECT" |
    Sort-Object Timestamp
)

if ($ObjectRecords.Count -eq 0) {
    throw "Selected session contains no objects."
}

$FirstObject = $ObjectRecords[0].Timestamp
$LastObject  = $ObjectRecords[-1].Timestamp

$PreTags = @(
    $SessionRecords |
    Where-Object {
        $_.Type -eq "TAG" -and
        $_.Timestamp -lt $FirstObject
    } |
    Sort-Object Timestamp
)

$PostTags = @(
    $SessionRecords |
    Where-Object {
        $_.Type -eq "TAG" -and
        $_.Timestamp -gt $LastObject
    } |
    Sort-Object Timestamp
)

Write-Host "`n===== PRE TAGS ====="
$PreTags |
Format-Table Name, Timestamp -AutoSize

Write-Host "`n===== OBJECTS ====="
$ObjectRecords |
Format-Table Label, Name, Timestamp -AutoSize

Write-Host "`n===== POST TAGS ====="
$PostTags |
Format-Table Name, Timestamp -AutoSize

if ($PreTags.Count -eq 0) {
    throw "FAIL: no PRE tag capture exists before the first object."
}

if ($PostTags.Count -eq 0) {
    throw "FAIL: no POST tag capture exists after the last object."
}

Write-Host "`nTIMELINE CHECK: PASS"
Write-Host "All selected records belong to:"
Write-Host $SelectedSession
Write-Host "Order is PRE tags -> objects -> POST tags"

# Create clean final session folder
$SessionRoot = "$NavRoot\NewestQuest_$Stamp"

New-Item -ItemType Directory -Force `
    "$SessionRoot\tags", `
    "$SessionRoot\objects\Json", `
    "$SessionRoot\objects\Images", `
    "$SessionRoot\Analysis" | Out-Null

Write-Host "`n===== FINAL SESSION FOLDER ====="
Write-Host $SessionRoot

# Copy only selected session JSON files
$SelectedTagRecords = @(
    $SessionRecords |
    Where-Object Type -eq "TAG"
)

foreach ($Record in $SelectedTagRecords) {

    Copy-Item `
        $Record.LocalJson `
        "$SessionRoot\tags\$($Record.Name).json" `
        -Force
}

foreach ($Record in $ObjectRecords) {

    Copy-Item `
        $Record.LocalJson `
        "$SessionRoot\objects\Json\$($Record.Name).json" `
        -Force
}

# Pull matching PNG for each selected tag
foreach ($Record in $SelectedTagRecords) {

    $Png = "$($Record.Name).png"

    Write-Host "Pulling TAG IMAGE:" $Png

    npx -y @meta-quest/hzdb -d $Device files pull `
        "$TagRemote/$Png" `
        "$SessionRoot\tags\$Png"
}

# Pull the exact JPG referenced by each selected object JSON
Get-ChildItem "$SessionRoot\objects\Json" -Filter "*.json" |
ForEach-Object {

    $j = Get-Content $_.FullName -Raw | ConvertFrom-Json

    if ($j.image_filename) {

        Write-Host "Pulling OBJECT IMAGE:" $j.image_filename

        npx -y @meta-quest/hzdb -d $Device files pull `
            "$ImageRemote/$($j.image_filename)" `
            "$SessionRoot\objects\Images\$($j.image_filename)"
    }
    else {
        Write-Warning "No image_filename found in $($_.Name)"
    }
}

# Copy plotting tools
if (-not (Test-Path "$PlotTools")) {
    throw "PlotTools folder does not exist: $PlotTools"
}

Copy-Item "$PlotTools\*.py" "$SessionRoot\Analysis\" -Force

# Make this the active session
$session = $SessionRoot

Write-Host "`n===== PULL COMPLETE ====="
Write-Host "Selected session ID:" $SelectedSession
Write-Host "Local session folder:" $session
```

---

## 2. Verify the clean local session

```powershell
Write-Host "`n===== TAG FILES ====="
Get-ChildItem "$session\tags" |
Sort-Object Name

Write-Host "`n===== OBJECT JSON FILES ====="
Get-ChildItem "$session\objects\Json" |
Sort-Object Name

Write-Host "`n===== OBJECT IMAGE FILES ====="
Get-ChildItem "$session\objects\Images" |
Sort-Object Name

Write-Host "`n===== ANALYSIS TOOLS ====="
Get-ChildItem "$session\Analysis" -Filter "*.py" |
Sort-Object Name
```

---

## 3. Run the PRE/POST summary plot

```powershell
python "$session\Analysis\plot_pre_post_session.py"
```

---

## 4. Run the detailed coordinate-audit plot

```powershell
python "$session\Analysis\plot_pre_post_coordinate_audit.py"
```

---

## 5. Open the Analysis directory

```powershell
explorer "$session\Analysis"
```

---

## 6. Open all generated PNG plots

```powershell
Get-ChildItem "$session\Analysis" -Filter "*.png" |
ForEach-Object {
    Start-Process $_.FullName
}
```

---

## 7. Read the numerical validation result

```powershell
Get-Content "$session\Analysis\pre_post_metrics.json"
```

Load the metrics into PowerShell:

```powershell
$Metrics = Get-Content `
    "$session\Analysis\pre_post_metrics.json" `
    -Raw |
    ConvertFrom-Json

$Metrics
```

The current acceptance gate is:

```text
translation <= 3 cm
AND
rotation <= 3 degrees
```

Both must pass.

---

## 8. Automatic PASS gate before YOR transfer

```powershell
$Metrics = Get-Content `
    "$session\Analysis\pre_post_metrics.json" `
    -Raw |
    ConvertFrom-Json

Write-Host "`n===== FINAL QUEST VALIDATION ====="
Write-Host "Session:" $SelectedSession
Write-Host "Translation (cm):" $Metrics.pre_post_translation_cm
Write-Host "Rotation (deg):" $Metrics.pre_post_rotation_deg
Write-Host "Direct RMS (cm):" $Metrics.pre_post_direct_same_tag_rms_cm
Write-Host "World stability pass:" $Metrics.world_stability_pass

if (-not $Metrics.world_stability_pass) {

    Write-Host ""
    Write-Host "QUEST VALIDATION FAILED." -ForegroundColor Red
    Write-Host "The session WILL NOT be copied to YOR." -ForegroundColor Red

    throw "Stopping before SCP because world_stability_pass is false."
}

Write-Host ""
Write-Host "QUEST VALIDATION PASSED." -ForegroundColor Green
Write-Host "The session is eligible for transfer to YOR."
```

---

## 9. Confirm the exact local folder to transfer

```powershell
Write-Host "`n===== SESSION TO TRANSFER ====="
Write-Host "Quest session ID:" $SelectedSession
Write-Host "Local folder:" $session
Write-Host "Folder exists:" (Test-Path "$session")
```

---

## 10. Create the YOR input directory

Run from Windows PowerShell:

```powershell
ssh "$YorUser@$YorHost" `
"mkdir -p $YorInput"
```

---

## 11. SCP only the validated newest session to YOR

Run from Windows PowerShell:

```powershell
scp -r "$session" `
"$YorUser@$YorHost`:$YorInput/"
```

Enter the YOR password when requested.

---

## 12. Verify the transferred session on YOR

```powershell
$SessionName = Split-Path "$session" -Leaf

Write-Host "Transferred folder name:" $SessionName
```

Check the YOR input folder:

```powershell
ssh "$YorUser@$YorHost" `
"ls -lt $YorInput/"
```

List every file inside the transferred session:

```powershell
ssh "$YorUser@$YorHost" `
"find $YorInput/$SessionName -type f | sort"
```

---

## 13. Open the YOR server

From Windows PowerShell:

```powershell
ssh "$YorUser@$YorHost"
```

After login, when the prompt looks like:

```text
cv_lab@dana-orin:~$
```

use Linux/Bash commands:

```bash
cd /home/cv_lab/Documents/find-my-keys/nav/v2/input
ls -lt
```

Open the transferred session:

```bash
cd NewestQuest_YYYYMMDD_HHMMSS
```

Verify:

```bash
pwd
find . -type f | sort
```

Exit YOR:

```bash
exit
```

---

# Compact final sequence after the pull succeeds

```powershell
$session = $SessionRoot

python "$session\Analysis\plot_pre_post_session.py"

python "$session\Analysis\plot_pre_post_coordinate_audit.py"

explorer "$session\Analysis"

$Metrics = Get-Content `
    "$session\Analysis\pre_post_metrics.json" `
    -Raw |
    ConvertFrom-Json

$Metrics

if (-not $Metrics.world_stability_pass) {
    throw "FAIL: Do not transfer this session to YOR."
}

ssh "$YorUser@$YorHost" `
"mkdir -p $YorInput"

scp -r "$session" `
"$YorUser@$YorHost`:$YorInput/"

$SessionName = Split-Path "$session" -Leaf

ssh "$YorUser@$YorHost" `
"find $YorInput/$SessionName -type f | sort"
```

This is the final standard workflow for pulling only the newest Quest experiment from the **last 5 minutes**, ensuring all data belong to the same session and time sequence, validating PRE/POST stability, plotting the results, and sending only a passing session to YOR.
