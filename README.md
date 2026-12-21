# MPRC-SAV — MPRC-Set Auto Volume v0.14.23
MPRC-Set Auto Volume for Dune-HD
==========================================

# PLUGIN SETTINGS
----------------
**Automatic volume:**
- ON — automatic volume control is enabled.
- OFF — the service continues monitoring Dune but does not send volume commands.

**Service log:**
- ON — diagnostic logging is enabled.
- OFF — logging is disabled. Default value: OFF.

**Restart service:**
Restarts the background service without changing any settings.

# LOG STORAGE
----------------
The log is written to the selected local Dune storage device in the following directory:

`/MPRC-SAV/MPRC-SAV.log`

By default, the Dune main storage (`/D`) is listed first and displayed as `DuneHDD — Main Storage`. Other available local drives can also be selected. Network SMB/NFS resources are not used.

Service log is OFF by default.

**Log rotation:**
- Maximum size of the current file: 256 KiB.
- Two backup files: `.1` and `.2`.
- Total log size: approximately 768 KiB.

The `sync` command is executed after writing.

# SERVICE OPERATION
----------------
The background service is started through Dune Global Plugin Actions:

`install, update, early_gui_start, boot_end`

The standard `/firmware_ext/php/php-cgi` is used via `bin/start.sh`.

A `flock` lock prevents multiple instances from running simultaneously.

The service polls `ui_state` every 2 seconds.

# ALGORITHM
--------
- When the currently open folder changes, its `dune_folder.txt` file is read.
- If `playback_state == playing`, volume is not adjusted when changing folders.
- When a new track starts playing, `dune_folder.txt` is read from the folder containing the media file.
- The `dune_volume` parameter is used, with a valid range of 0–100.
- If `dune_volume` is missing or invalid, the volume is not changed.
- Settings are not inherited from parent folders.
- Before sending a command, `ui_state` is read again.
- If `playback_volume` already matches the target value, the command is skipped.
- Only the following command is sent: `cmd=set_playback_state&volume=N`.
- `playback_mute` is neither read nor modified.

# STATUS AND UNINSTALLATION
-----------------
The worker updates `/tmp/mprc_dune_auto_volume.status` to display the service status on the settings screen.

This is a heartbeat file, not an event log.

During uninstallation, `bin/stop.sh` is executed.

Setting Automatic volume to OFF does not stop the service.

# VERSION AND ICONS
---------------
Application name in the plugin list: `MPRC-SAV`.

Screen title: `MPRC-Set Auto Volume`; version `0.14.23` is displayed on the right.

Manifest version: `0.14.17` (`version_index=154`).

Icons:
- `icons/mprc_sav.png`
- `icons/mprc_sav_small.png`

---

# VERSION HISTORY

## 0.14.17
Service log is stored on the first writable local Dune storage mount found under `/tmp/mnt/storage`, in `MPRC-SAV/MPRC-SAV.log`. SMB/NFS mounts are excluded. The settings screen displays the detected destination and performs a write test.

### Changes in v0.14.17
- Log storage detection uses `/proc/mounts`; SMB and `/D` are not used for automatic detection.
- The first writable local mount under `/tmp/mnt/storage` is selected.
- Log directory: `MPRC-SAV/MPRC-SAV.log`.
- The settings screen displays the selected path and other available local mount candidates, allowing verification of which drive was detected.
- Fixed a PHP error when handling escaped spaces in `/proc/mounts`.

### Changes in v0.14.17
- Added a list of available local drives below Service log in the settings screen.
- The selected drive is saved in `flashdata/plugins_data/mprc_dune_volume/log_disk`.
- The background service writes logs only to the selected drive. It does not automatically switch to another drive if the selected one is unavailable.
- If no drive has been selected yet, the first available local drive is used until a selection is made.
- Removed the informational drive diagnostic line.

### Changes in v0.14.17
- The main drive is identified through Dune's standard `/D` alias using `realpath('/D')`.
- The `/D` target is displayed first as `DuneHDD — Main Storage`.
- Other available local storage devices are listed after it.
- For additional drives, `storage_name` from the root `dune_folder.txt` is used when available; otherwise, the mount directory name is displayed.
- The selected path is saved and rechecked by the background service.
- Network SMB/NFS resources are excluded from the list.

### Changes in v0.14.17
- A separate `bin/install.sh` script forces Service log to OFF during a fresh installation.
- Normal service startup and system reboots preserve the user's setting.
- When Service log is enabled, the settings screen first tests write access to the selected drive, creates `MPRC-SAV/MPRC-SAV.log`, and appends a `SERVICE_LOG_ENABLED` entry.
- If writing is not possible, the ON setting is not saved.
- The selected drive is saved before the write test.

### Changes in v0.14.17
- The log directory on the selected drive was renamed to `/log`.
- The log filename remains `MPRC-SAV.log`.
- Full path: `<drive>/log/MPRC-SAV.log`.
- The Log disk list displays short drive names without filesystem type, free space, or Linux mount paths. The main storage is displayed as `DuneHDD`.

## 0.14.18
- Added a separate `FOLDER_CHANGE` log entry whenever a change to another folder is detected.
- The event is logged during playback and when Automatic volume is OFF. Volume control continues to follow the existing rules.

## 0.14.19
- Added background service monitoring to the settings screen: Service status, UI state, Playback, Folder ID, and Last event.
- The worker updates the diagnostic status file during every polling cycle. Status display does not depend on whether Service log is enabled.
- Automatic volume control logic remains unchanged.

## 0.14.20
- Added a `Log writer` line to the settings screen with the following states: `OK`, `NO_WRITABLE_DISK`, `OPEN_FAILED`, or `WRITE_FAILED`.
- The worker writes a `SERVICE_HEARTBEAT` entry approximately once per minute to verify actual log writing, even when no navigation events occur.
- Added `UI_SCREEN_CHANGE` logging when the structure of the current Dune screen changes.
- Automatic volume control logic remains unchanged.

## 0.14.21
- Moved the version number to the right-hand column of the title row.
- Only Service status remains on the settings screen; its value is displayed in the right-hand column.
- Removed UI state, Playback, Folder ID, Last event, and Log writer from the screen.
- The values of these five diagnostic parameters are written to the log in a single `STATUS_SNAPSHOT` entry every five minutes.
- Removed the periodic `SERVICE_HEARTBEAT` entry written once per minute. Event-based logging and `ui_state` polling every two seconds remain unchanged.

## 0.14.22
- Removed the `ver:` prefix; only the version number is displayed on the right side of the screen title.
- Service restart now waits for the worker startup result.
- After pressing Restart service, the status temporarily displays `RESTART OK` or `RESTART ERROR`, including the reason for an error.
- After displaying the restart result, the status returns to the current service state (for example, `RUNNING` or `NOT RUNNING`).

## 0.14.23
- Only files whose names begin with `mprc_sav` remain in the `icons` directory.
- Updated plugin version to `0.14.23` (`version_index=163`).
