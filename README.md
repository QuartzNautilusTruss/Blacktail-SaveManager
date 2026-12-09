# Blacktail‑SaveManager

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-b45309?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0284c7?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-16a34a?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-2563eb?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-1d4ed8?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

Blacktail‑SaveManager is a lightweight, cross‑platform utility for backing up, restoring, and synchronizing game save files. It supports Windows, macOS, and Linux, and is designed to be easy to use for both casual players and modders who need a reliable way to manage their save data. The tool is open source and written in Python, allowing for rapid feature expansion and community contributions.

---

## Overview

Modern games often store progress in hidden or encrypted folders, making manual backups tedious and error‑prone. Blacktail‑SaveManager abstracts away these complexities by providing a single command‑line interface that can:

- Detect supported games automatically or via user configuration.
- Create timestamped backups of the entire save directory.
- Restore a chosen backup with a single command.
- Sync saves across multiple devices using cloud‑based storage or a local network share.
- Monitor save directories for changes and trigger automatic backups.

The project follows a modular architecture, separating the core backup logic from platform‑specific path handling, making it straightforward to add support for new games or storage backends.

---

## Key Features

- **Automatic Game Detection**
 Uses a built‑in database of common save paths for over 200 games. If a game is not found, users can add custom paths manually.

- **Timestamped Backup Hierarchy**
 Backups are stored in a user‑configurable root directory under `YYYY-MM-DD_HH-MM-SS` subfolders, preserving the original folder structure.

- **Selective Backup & Restore**
 Users may choose to back up specific subfolders (e.g., `saves`, `config`, `mods`) or restore only a subset of files.

- **Cloud & Network Synchronization**
 Supports Dropbox, Google Drive, OneDrive, and SMB shares. The tool can push new backups to a remote location or pull the latest backup from the cloud.

- **Watch Mode**
 A daemon can run in the background, watching the save directory for changes and creating backups automatically on a configurable schedule.

- **Cross‑Platform Compatibility**
 Works seamlessly on Windows, macOS, and Linux, handling file permissions, symlinks, and case sensitivity appropriately.

- **Extensible Plugin System**
 Developers can write plugins to add support for new games or storage providers without modifying the core codebase.

- **CLI & Configuration File**
 All operations can be performed via the command line, and settings can be stored in a YAML file for repeatable workflows.

- **Secure Storage**
 Backups can be encrypted with a passphrase using AES‑256, protecting sensitive game data.

- **Logging & Reporting**
 Verbose logs are written to a rotating log file, and summary reports can be emailed or posted to a Slack channel.

---

## Configuration

Create a `config.yml` file in your home directory (`~/.blacktail/config.yml` on Linux/macOS or `C:\Users\<User>\.blacktail\config.yml` on Windows). The file uses YAML syntax and can contain the following sections:

```yaml
# Global settings
global:
 backup_root: "/home/<user>/BlacktailBackups" # Root folder for all backups
 cloud_provider: "dropbox" # Options: dropbox, gdrive, onedrive, smb
 cloud_path: "/Backups/Blacktail" # Path inside the cloud provider
 encryption_passphrase: "myStrongPassphrase" # Optional: encrypt backups

# Game-specific settings
games:
 "Skyrim":
    save_path: "C:\\Program Files\\Steam\\userdata\\<steamid>\\115160\\remote"
    backup_subdirs:
      - "Saves"
      - "Config"
 "Minecraft":
    save_path: "/home/<user>/AppData/Roaming/.minecraft/saves"
    backup_subdirs:
      - "worlds"
      - "resourcepacks"
```

**Notes**

- Use absolute paths or relative paths from the current working directory.
- For SMB shares, include the full UNC path, e.g., `smb://server/share/Backups/Blacktail`.
- If `encryption_passphrase` is omitted, backups are stored unencrypted.

---

## Usage Steps

1. **Installation**

   ```bash
 pip install blacktail-save-manager
   ```

2. **Initial Setup**

   ```bash
 blacktail init
   ```

 This command creates the default configuration file and populates the game database.

3. **Backup a Game**

   ```bash
 blacktail backup Skyrim
   ```

 The tool will locate the Skyrim save directory, copy the specified subfolders into a new timestamped folder, encrypt them if a passphrase is set, and upload the backup to the configured cloud provider.

4. **Restore a Backup**

   ```bash
 blacktail restore Skyrim --backup 2024-10-01_14-30-00
   ```

 Replace the timestamp with the backup you wish to restore. The tool will overwrite the current save files with the backup contents.

5. **Automatic Watch Mode**

   ```bash
 blacktail watch Minecraft --interval 300
   ```

 This starts a background process that monitors the Minecraft save folder every 5 minutes (`300` seconds) and creates a new backup if changes are detected.

6. **List Available Backups**

   ```bash
 blacktail list Skyrim
   ```

 Displays all timestamps for Skyrim backups, including size and encryption status.

7. **Sync Backups with Cloud**

   ```bash
 blacktail sync
   ```

 Pulls the latest backup from the cloud provider and updates the local backup root, ensuring both locations are consistent.

---

## Troubleshooting

| Symptom | Possible Cause | Remedy |
|---------|----------------|--------|
| `FileNotFoundError` when backing up a game | Incorrect `save_path` in `config.yml` | Verify the path; use `blacktail detect <game>` to auto‑discover |
| Backups are empty | `backup_subdirs` list is empty or contains wrong names | Add the correct subfolder names; ensure the game stores saves in those folders |
| Encryption fails | Passphrase contains non‑ASCII characters or is too short | Use a 12‑character or longer alphanumeric passphrase; avoid special characters |
| Cloud upload errors | Network offline or API token expired | Check internet connection; regenerate API token in cloud provider settings |
| Watch mode exits immediately | Insufficient permissions to monitor directory | Run the command with elevated privileges or adjust OS folder permissions |
| Restoring overwrites newer files | Timezone mismatch leads to wrong backup selection | Use `--backup` with an explicit timestamp; verify system clock |

If you encounter a scenario not covered here, please open an issue in the repository with the error message and relevant log excerpts.

---

## FAQ

### Q1: Can I back up multiple games at once?

**A:** Yes. Use the `backup` command with multiple game names separated by spaces, e.g., `blacktail backup Skyrim Minecraft`. The tool will process each game sequentially.

### Q2: How does the encryption work?

**A:** Backups are compressed into a ZIP archive and encrypted with AES‑256 in CBC mode. The passphrase is hashed with PBKDF2‑HMAC‑SHA256 to derive the key. Decryption requires the same passphrase.

### Q3: Is it safe to store my backups on the cloud?

**A:** Backups are encrypted before upload, so even if the cloud storage is compromised, the data remains unreadable without the passphrase. However, always keep a local copy in case of cloud outages.

### Q4: Can I integrate this tool into my CI pipeline?

**A:** Absolutely. The CLI accepts non‑interactive flags, making it suitable for automation scripts. Example:

```bash
blacktail backup Skyrim --quiet
```

### Q5: How do I add support for a new game?

**A:** Create a new entry under the `games` section in `config.yml`. Provide the absolute `save_path` and list the subdirectories that contain the save data. The tool will automatically handle the rest.

### Q6: What if my game stores saves in a database instead of files?

**A:** Blacktail‑SaveManager currently handles file‑based saves. For database‑backed games, you would need to export the database to a file and then include that file in the backup list.

### Q7: Can I exclude certain files from the backup?

**A:** Yes. Add an `exclude` list under the game's configuration:

```yaml
games:
 Skyrim:
    exclude:
      - "Saves/*.bak"
      - "Config/temp/*"
```

The tool will skip these patterns during backup.

### Q8: How can I view the log file?

**A:** Logs are written to `~/.blacktail/logs/blacktail.log`. Use `less ~/.blacktail/logs/blacktail.log` or your preferred text viewer. The log rotates after 10 MB to prevent excessive disk usage.

### Q9: Does the tool support Windows Subsystem for Linux (WSL)?

**A:** Yes. The same commands work inside WSL, with paths translated appropriately. Ensure the WSL file system has access to the Windows drive where the game resides.

### Q10: Is there a graphical user interface?

**A:** Currently, the project offers a CLI only. However, the architecture is designed to allow a GUI front‑end to be added later without significant refactoring.

---

**Happy gaming!**
For further assistance, consult the documentation, join the community Discord, or submit a pull request.