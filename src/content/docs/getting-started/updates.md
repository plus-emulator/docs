---
title: Update PlusEMU
description: Update PlusEMU, Volt and the hotel files with plusemu-update on Linux and Windows, or by hand.
sidebar:
  order: 3
---

To see what changed in each release, read the [changelog](/changelog/).

On a hotel set up with the installer, use the `plusemu-update` command on Linux and on Windows. For a manual installation, [update by hand](#update-by-hand).

Running the normal installer command again does not update the emulator or the client. It does install a newer hotel files pack when one exists, and rewrites the web server configuration. Atom CMS stays at its version.

## Update with plusemu-update

The first time, install the command. On Linux:

```bash
curl -fsSL https://raw.githubusercontent.com/plus-emulator/plusemu-installer/main/install.sh | sudo bash -s -- update
```

On Windows, in an Administrator PowerShell:

```powershell
& ([scriptblock]::Create((irm https://raw.githubusercontent.com/plus-emulator/plusemu-installer/main/install.ps1))) -Update
```

This also runs the first update. After that, run `sudo plusemu-update` on Linux or `plusemu-update` on Windows. On a [local install](/getting-started/local-install/), the command works the same way and keeps the hotel at `http://localhost`.

The command:

1. Shows the installed and newest versions of PlusEMU, Volt, and the hotel files, then asks before it changes anything.
2. Downloads and checks the new releases and the hotel files pack.
3. Backs up the database, the emulator, the client, and the hotel files to `/var/backups/plusemu/` on Linux or `C:\ProgramData\PlusEMU\backups\` on Windows. It keeps the 3 newest backups. When the update changes the database, the website and Plus Manager stop too, so nothing written during the update is lost. An update of only the client backs up only the client, and players stay in the hotel.
4. Installs the new versions and applies the database migrations.
5. Installs the newest hotel files pack when it changed: furniture, clothing, effects, badges, texts, icons, and sounds (about 720 MB). Stock files are replaced. Files you added stay. The emulator's `Config/figuredata.xml` is replaced by the release copy that matches the pack.
6. Keeps your `Config/` and `configuration/` files and files you added. It adds new settings and keeps the values you changed.
7. Puts back what it changed if a step fails before the new emulator runs. After that, the new version stays, because players can have played.

When the emulator is updated, players are disconnected for about a minute. Players get the new client when they reload the hotel page.

If the update was killed, for example because the server restarted, run `plusemu-update` again. It puts the old files back, keeps the new version, or tells you which command to run.

The command does not update Atom CMS by itself, because many owners change its files. It says when a new release is out.

| Linux | Windows | What it does |
| --- | --- | --- |
| `--check` | `-Check` | Shows the available updates and changes nothing. |
| `--yes` | `-Yes` | Skips the "Update now?" question. |
| `--assets` | `-Assets` | Updates the hotel files only, without stopping the emulator. See below. |
| `--rollback` | `-Rollback` | Restores the newest backup. |
| `--update-cms` | `-UpdateCms` | Updates [Atom CMS](#update-atom-cms) too. |
| `--update-manager` | `-UpdateManager` | Updates Plus Manager only. The hotel keeps running. |
| `--website-theme <theme>` | `-WebsiteTheme <theme>` | Changes the [website theme](#change-the-website-theme) to `atom`, `dusk` or `official`. Updates nothing else. |
| `--install-camera` | `-InstallCamera` | Sets up the [camera](/features/camera/) on a hotel that already runs the newest PlusEMU. |
| `--with-air` | `-WithAir` | Sets up the [AIR client](/getting-started/air-client/#set-up-with-the-installer). Later updates keep it on and install the matching patched client. |
| `--language <code>` | `-Language <code>` | Sets the [hotel language](/getting-started/hotel-language/), for example `de`. Later updates keep it and install the newest language pack. |

`--with-assets` from older guides is still accepted and does nothing. The hotel files are part of every update.

`--rollback` also restores the database. Game progress since that backup is lost. When the newest backup holds only the client, only the client goes back. Before it restores, the command backs up the current state, so you can run `--rollback` again to undo it.

The update log is `/var/log/plusemu-update.log` on Linux or `C:\ProgramData\PlusEMU\update.log` on Windows. Remove passwords before you share it.

### Update Atom CMS

Look first at what changes, then update:

```bash
sudo plusemu-update --check
sudo plusemu-update --update-cms
```

On Windows: `plusemu-update -Check`, then `plusemu-update -UpdateCms`.

The new website is built while the old one keeps running. Your `.env`, uploads and generated logos stay. **Your changes to Atom CMS's own files are replaced**, for example an edited theme file. The backup keeps them.

### Change the website theme

```bash
sudo plusemu-update --website-theme official
```

On Windows: `plusemu-update -WebsiteTheme official`.

The themes are `atom`, `dusk` and `official`. The `official` theme looks like Habbo. It works for the PHP and the Rust website, players stay in the hotel, and later updates keep the theme. A PHP website needs Atom CMS 1.9.1 or later. On a Rust website, pages that you built yourself are replaced.

### File rights on Windows

Since installer 2.27.1, only administrators, the services of the hotel and Plus Manager can change files in `C:\Hotel` and `C:\PHP`. Other Windows accounts can read them, except the files with passwords. The next `plusemu-update` sets this on an existing hotel once, which can take a few minutes.

### Add missing hotel files only

To get new stock content without any downtime, run:

```bash
sudo plusemu-update --assets
```

On Windows: `plusemu-update -Assets`.

When the published pack changed, the command downloads it and adds every stock file your hotel does not have. Files you already have stay as they are, including stock files you edited. Only the `gamedata` folder (the index of clothing, effects, products, and texts) is replaced by the pack's copy. Your previous `gamedata` folder is kept in the backups folder as `gamedata-<version>`, so you can copy edited texts back by hand.

The emulator keeps running. New clothing also needs the emulator's `Config/figuredata.xml` from the matching release. Run the full `plusemu-update` when new clothing does not show.

### The hotel files pack

Both installers download `hotel-files.tar.gz` from the [hotel-files release](https://github.com/plus-emulator/plusemu-installer/releases/tag/hotel-files). It is rebuilt from the asset bucket, so new assets reach every hotel with the next update. The first 12 characters of the pack's SHA-256 are the version the installer records in `versions.env` or `versions.json`.

## Update by hand

Update the emulator from a [PlusEMU release](https://github.com/plus-emulator/PlusEMU/releases).

### Prepare the update

1. Read the release notes for client, website, and configuration requirements.
2. Download the archive for your system: `plusemu-linux-x64.tar.gz`, `plusemu-linux-arm64.tar.gz`, or `plusemu-win-x64.zip`.
3. Check the archive against the release's `SHA256SUMS` file. On Linux, run `sha256sum --check --ignore-missing SHA256SUMS` in the download directory.
4. Back up the database, emulator configuration, website configuration, and camera photos.
5. Stop the emulator before replacing its executable.

On Linux:

```bash
sudo systemctl stop plusemu
```

On Windows:

```powershell
Stop-Service PlusEMU
```

Extract the release into a separate directory. Compare its `Config/config.json` with your installed settings and add any required new keys. Keep your database password, the camera token (`Camera.Bearer`), and your custom settings.

Replace the installed executable and the `snowstorm/` directory with the new ones. Compare `Config/figuredata.xml` with the release copy. Keep the previous files with your backup. On Linux, preserve executable permissions and allow the `plusemu` service account to read the new file.

### Start the new version

On Linux:

```bash
sudo systemctl start plusemu
sudo journalctl -u plusemu -f
```

On Windows:

```powershell
Start-Service PlusEMU
Get-Content C:\Hotel\emulator\service\shawl_for_PlusEMU_rCURRENT.log -Tail 50 -Wait
```

PlusEMU applies pending database migrations before loading the hotel. With the default settings, it writes a full database backup first and stops if that backup fails. Read [database migrations](/getting-started/migrations/) for details.

After startup, sign in, enter a room, and open the catalogue. Check the log for migration or configuration errors.

If you also update Volt, preserve its hotel configuration and restart the camera renderer so it loads the new `camera.html` build.

For migration status, applying migrations by hand, and recovering from a failed migration, see [database migrations](/getting-started/migrations/).
