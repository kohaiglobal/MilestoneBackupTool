# Milestone Backup Tool

A Windows desktop utility for safely backing up and restoring a Milestone/XProtect server.

Designed for and tested on **XProtect 2025 R2**.

## Important notes

* For best results, run backup/restore in a maintenance window.
* Milestone and XProtect are trademarks of Milestone Systems A/S. Copyright © 2026 Milestone Systems A/S. All rights reserved. This copyright/trademark notice applies only to Milestone marks/materials and does not apply to this independent application.
* This tool is an independent utility and was not designed, developed, endorsed, or supported by Milestone Systems.
* By using this tool, you accept full responsibility for the operation and outcome. The author accepts no responsibility for any loss, corruption, downtime, or damage resulting from use of this software.

## Version note

v2.0 is the first public release of this tool. The v1.x numbering reflects an earlier family of internal PowerShell-based utilities that preceded this application and were never distributed externally; the `2.0` version marks both the complete rewrite as a native Windows Forms application and the first public release.

## Features

* **Backup and restore** — stops relevant Milestone/XProtect services, backs up the four Milestone SQL databases via `sqlcmd`, mirrors `C:\ProgramData\Milestone` into a timestamped folder, and restarts services. One-click restore from any backup folder.
* **Installer** — distributed as an Inno Setup installer (`MilestoneBackupTool-2.0.0.0-setup.exe`). Upgrades in place over an existing install; preserves your settings and history cache on uninstall.
* **History tab** — browse every backup folder in your backup root with timestamp, size, and validity at a glance.
* **History cache** — backup-folder metadata is cached to disk so reopening the History tab is instant even with many large backups.
* **Schedule tab** — set up a daily or weekly backup via Windows Task Scheduler directly from the app, no `schtasks` wizardry required.
* **Automatic ISO exclusion** — `.iso` files under `C:\ProgramData\Milestone` (Mobile Server offline-map tiles and similar) are skipped during backup to save space.
* **Self-contained executable** — the installed app is a single `.exe` with the icon and About image embedded. No loose DLLs alongside it.
* **DPI-aware UI** — correct layout on 125% / 150% / 175% displays, with per-tab splitter sizing so every control is always visible.

## Requirements

* Windows 10 / 11 or Windows Server 2019 / 2022 / 2025 (x64).
* Administrator rights (the installer and the app both prompt for elevation).
* A SQL Server instance hosting the Milestone databases (`Surveillance`, `Surveillance_IDP`, `Surveillance_IM`, `SurveillanceLogServerV2`). `sqlcmd` is used for the SQL backup/restore step.

## Download

Latest installer: [MilestoneBackupTool-2.0.0.0-setup.exe](../../releases/latest)

**SHA-256:** `AB7C2E986D643CE7C6B8DC55C56887E1FD63B0C1A38D38F51690991196FDAC4B`

### Verify the download

After downloading, open PowerShell and run:

    Get-FileHash -Algorithm SHA256 .\MilestoneBackupTool-2.0.0.0-setup.exe

The hash it prints should match the value above exactly. If it doesn't, don't run the installer — the file has been tampered with or the download was corrupted.

### A note on SmartScreen / antivirus warnings

The installer is not currently code-signed, so Windows SmartScreen may show an "Unknown publisher" warning on first download, and some antivirus products may flag it as suspicious. This is a common false-positive pattern for unsigned Inno Setup installers that manipulate Windows services and the Task Scheduler. After verifying the SHA-256 above, click **More info** → **Run anyway**. Code signing is planned for a future release.

## Installation

1. Run `MilestoneBackupTool-2.0.0.0-setup.exe`. Accept the UAC prompt.
2. Choose the install location (default: `C:\Program Files\Milestone Backup Tool\`).
3. Optionally create a desktop shortcut.
4. Click Install. The installer detects any previous install and offers to upgrade in place.
5. When finished, the app launches automatically with the required elevation.

## What the application does

The tool provides two core workflows.

### Backup workflow

When you run a backup, the application will:

1. Detect and stop relevant Milestone/XProtect services.
2. Back up the following SQL databases to `.bak` files:
   * `Surveillance`
   * `Surveillance_IDP`
   * `Surveillance_IM`
   * `SurveillanceLogServerV2`
3. Copy `C:\ProgramData\Milestone` into a timestamped backup folder (excluding `.iso` files).
4. Start the previously running services again.

### Restore workflow

When you run a restore, the application will:

1. Stop relevant Milestone/XProtect services.
2. Restore the SQL databases from the selected backup folder.
3. Copy backup data back to `C:\ProgramData\Milestone`.
4. Optionally restart services, based on the restore checkbox.

## First-launch recommendation

On first launch, the default backup root may not be suitable for your production environment.

It is recommended that you open **File > Settings** and set the backup save location before taking your first production backup.

Settings are stored in:

* `C:\ProgramData\MilestoneBackupTool\config_v2.json`

This file persists your backup root, timeout, SQL settings, and authentication preference.

## How to run a backup

1. Start **Milestone Backup Tool** from the Start menu or desktop shortcut. The app elevates automatically.
2. (First time) Open **File > Settings** and set your preferred backup root location.
3. In the **Backup** section, confirm the **Saves to** path.
4. Click **Run Backup**.
5. Monitor progress and logs in the main window.
6. When complete, your backup will be in a timestamped folder under your configured backup root.

Example folder structure:

* `YourBackupRoot\yyyyMMdd_HHmmss\SQL\...`
* `YourBackupRoot\yyyyMMdd_HHmmss\ProgramData\Milestone\...`

## How to run a restore

1. Start **Milestone Backup Tool** as Administrator.
2. In the **Restore** section, click **Browse...** and select the backup folder (for example: `C:\Milestone Backup\20260219_150501`).
3. Choose whether **Start services after restore** should remain checked.
4. Click **Run Restore**.
5. Monitor progress and log output until restore completes.

## Browsing and managing history

Switch to the **History** tab to see every dated backup folder under your backup root, showing the timestamp, size, and whether the backup is complete (both `SQL\` and `ProgramData\Milestone\` present). From the toolbar you can refresh the list, open a backup folder in Explorer, restore from it, or delete it.

The first scan of a large backup root may take a few seconds — it walks every file to compute folder sizes. Subsequent opens are instant: results are cached to `C:\ProgramData\MilestoneBackupTool\history_cache.json`, keyed on each folder's last-write time, so only new or changed folders are re-walked. The cache survives app restarts and reboots, and is rebuilt automatically if it becomes unreadable.

## Scheduling automatic backups

Switch to the **Schedule** tab to create a Windows Task Scheduler job that runs the backup unattended:

1. Tick **Enable scheduled backup (Windows Task Scheduler)**.
2. Choose **Daily** or **Weekly**, the day (if weekly), and the start time.
3. Click **Apply**.

The Schedule tab's status line confirms the task is registered and shows the next run time. Click **Remove** to delete the scheduled task. The job runs unattended at the configured time and writes to the same log/backup-root locations as a manual run.

## Uninstalling

Use **Apps & features** in Windows Settings, or the **Uninstall Milestone Backup Tool** shortcut in the Start menu. Your `config_v2.json` and `history_cache.json` in `C:\ProgramData\MilestoneBackupTool\` are preserved so reinstalling keeps your settings and history. Delete that folder manually if you want a fully clean slate.

## File locations reference

* App install: `C:\Program Files\Milestone Backup Tool\`
* Configuration and cache: `C:\ProgramData\MilestoneBackupTool\`
  * `config_v2.json` — current settings
  * `history_cache.json` — History-tab metadata cache
* Backup folders: wherever you set the backup root (default: `C:\Milestone Backup\`)

## Support and feedback

This is an independent utility; there is no commercial support. Issues and feature requests can be raised on the project's releases page.
