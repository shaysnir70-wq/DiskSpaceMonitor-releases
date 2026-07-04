# Disk Space Monitor

A Windows application that monitors free disk space on your servers and emails you before a drive
fills up. It reads your server list from Active Directory, or you add servers manually, and you
choose which servers and drives to watch.

## Install

1. Download the latest `DiskSpaceMonitor-Setup-x.y.z.exe` from the Releases page.
2. Run it (administrator rights are required) and follow the setup wizard.
3. Launch Disk Space Monitor from the Start menu.

No separate .NET installation is needed. The installer is self-contained.

Because the installer is not digitally signed, Windows SmartScreen may show a "Windows protected your
PC" message the first time you run the downloaded file. Click "More info" and then "Run anyway" to
continue.

## What it does

- Reads Windows servers from Active Directory, and lets you add non-domain servers by host or IP with
  an optional display name.
- Per-drive alert thresholds, by percentage or free GB.
- Email alerts through your mail server, routed to recipient groups, with an admin copy. You choose
  which notification types each audience receives (disk alerts, all clear, volume health, unassigned).
- Scheduled daily or weekly scans, and automatic scheduled backups that keep the newest copies.
- Trends screen with a days-until-full forecast per drive.
- Cluster Shared Volume (CSV) monitoring for failover clusters, and Windows volume health.
- Backup and restore of all settings and history.
- Passwords are encrypted on the machine (DPAPI) and never stored in plain text.

## Requirements

- Windows 10/11 or Windows Server, 64-bit.
- Administrator rights to install.
- For live scans: network access to the target servers (WinRM/CIM) and an account with read
  permission.

## Where your data is stored

- Settings: `%ProgramData%\DiskMonitor\config.json`
- Trend history: `%ProgramData%\DiskMonitor\history.json`
- Encrypted secrets: `%ProgramData%\DiskMonitor\secrets`
- Logs: `%ProgramData%\DiskMonitor\Logs`

See `CHANGELOG.md` for what changed in each version.
