# MPRC-SAV
**MPRC-Set Auto Volume for Dune HD [v0.14.xx]**
==========================================

A plugin for Dune HD designed to automatically load and save volume levels depending on the currently selected or playing media content.
MPRC-SAV allows you to assign an individual volume level to folders containing movies, TV series, and other media files. Volume settings are stored directly in the `dune_folder.txt` file in the corresponding folder.
Tested on Dune HD Pro Vision 4K Solo.

## MAIN FEATURES

### Auto load volume
Automatically loads the saved volume level from `dune_folder.txt` when entering a folder or starting playback.

### Auto save volume
Automatically saves the current playback volume to the folder containing the playing media file. Saving takes place 3 seconds after the last volume change.

### Manual Volume Saving
Supports saving an individual volume level for a media folder using the plugin's available controls.

## LOG STORAGE

The log is written to the selected local Dune storage device.

Log directory: `/log/`
Log filename: `MPRC-SAV.log`
Full path:`<drive>/log/MPRC-SAV.log`

Network SMB/NFS resources are not used for log storage.

## PLUGIN SETTINGS

### Auto load volume
- **ON** — automatically loads the saved volume level from `dune_folder.txt`.
- **OFF** — automatic volume loading is disabled. The background service continues monitoring Dune.

### Auto save volume
- **ON** — automatically saves the current playback volume after 3 seconds without further volume changes.
- **OFF** — automatic volume saving is disabled.

### Service log
- **ON** — diagnostic logging is enabled.
- **OFF** — diagnostic logging is disabled. Default value: OFF.

### Log disk
Selects the local Dune storage device used for log files.

### Restart service
Restarts the background service without changing the plugin settings.

## SETTINGS STORAGE

The volume level is stored in the `dune_folder.txt` file:

```ini
dune_volume = 45
```

If the file does not exist, the plugin creates it automatically.

When updating an existing file, all other parameters are preserved.

The valid volume range is 0–100.

## BACKGROUND SERVICE

MPRC-SAV runs in the background and does not require the plugin settings screen to remain open.

The background service is started through Dune Global Plugin Actions:

## INSTALLATION / UNINSTALLATION

### Installation
1. Copy the plugin ZIP package [MPRC_SAV](plugin) to a location accessible from your Dune HD player.
2. Install the plugin using the standard Dune HD plugin installation procedure.
3. After installation is complete, open the MPRC-SAV settings screen.
4. Configure **Auto load volume**, **Auto save volume**, and other settings as required.

### Updating an Existing Installation
1. Install the new plugin version over the existing MPRC-SAV installation using the standard Dune HD update procedure.
2. After the update is complete, **restart the MPRC-SAV service** using the `Restart service` button in the plugin settings.
3. Check that the service status shows `RUNNING`.

**Important:** Restarting the service after an update is recommended to ensure that the new version of the background worker is running.

Your existing plugin settings are preserved during the update.

### Uninstallation
1. Open the Dune HD plugin management screen.
2. Select MPRC-SAV.
3. Use the standard Dune HD uninstall procedure.
4. The plugin executes `bin/stop.sh` to stop the background service.

Uninstalling the plugin does not automatically remove `dune_volume` entries from media folders or their `dune_folder.txt` files.

Log files stored on local drives may need to be removed manually if no longer required.

## VERSION 

Application name in the plugin list: `MPRC-SAV`.
Screen title: `MPRC-Set Auto Volume`.
Current version: `0.14.xx`.

![MPRC_SAV](Img/screenshot61.png)
![MPRC_SAV](Img/screenshot62.png)


