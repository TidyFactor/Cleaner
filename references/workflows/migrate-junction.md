# Workflow: migrate-junction

One outcome: transparently offload heavy AI, IDE, or desktop application data directories from a constrained system drive (e.g. `C:`) to a secondary NTFS volume via Directory Junctions (`mklink /J`) without breaking application paths.

---

## Steps

### Step 0: Volume & Destination Pre-Flight
1. Verify target drive uses **NTFS** and has sufficient free space:
   ```powershell
   Get-Volume -DriveLetter <TargetDrive> | Select-Object DriveLetter, FileSystemType, SizeRemaining
   ```
2. Check whether the destination path already exists to prevent colliding with existing project/source trees (e.g. if `A:\Lab\OpenBot` already holds a repo, use `A:\Lab\OpenBot-AppData` for `AppData\Roaming\OpenBot`).
3. Verify the source path is not already a junction (`($item.Attributes -band [IO.FileAttributes]::ReparsePoint) -ne 0`).

### Step 1: Process Coordination
1. Detect and stop all running processes for the target application before copying or deleting:
   ```powershell
   Get-Process | Where-Object { $_.ProcessName -match "<appPattern>" } | Stop-Process -Force -ErrorAction SilentlyContinue
   Start-Sleep -Seconds 2
   ```

### Step 2: Verified Copy & Junction Creation
1. Copy contents to the secondary NTFS volume using `robocopy` with `/XJ` (skip junctions) and `/COPY:DAT`:
   ```powershell
   New-Item -ItemType Directory -Path $dst -Force | Out-Null
   & robocopy $src $dst /E /COPY:DAT /XJ /R:2 /W:2 /NP /NFL /NDL /NJH /NJS | Out-Null
   if ($LASTEXITCODE -ge 8) { throw "Robocopy failed with code $LASTEXITCODE" }
   ```
2. Only after confirming `$LASTEXITCODE -lt 8`, remove the original source folder and create the junction:
   ```powershell
   Remove-Item -LiteralPath $src -Recurse -Force -ErrorAction Stop
   cmd /c "mklink /J `"$src`" `"$dst`"" | Out-Null
   ```
3. Verify the junction is active:
   ```powershell
   ((Get-Item -LiteralPath $src -Force).Attributes -band [IO.FileAttributes]::ReparsePoint) -ne 0
   ```

### Step 3: Post-Update Drift Awareness
- Electron/NSIS auto-updaters can replace an `AppData\Roaming\<App>` junction with a regular directory during major updates. Re-verify `ReparsePoint` status after major app updates.

---

## Validation Checklist

- [ ] Target drive confirmed `NTFS` with sufficient free space.
- [ ] Destination path checked for collision before copying.
- [ ] Running app processes terminated prior to copy.
- [ ] `robocopy` exit code `< 8` verified before removing original source.
- [ ] `ReparsePoint` attribute verified on source path after `mklink /J`.
