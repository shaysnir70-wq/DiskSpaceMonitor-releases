# Disk Space Monitor

Disk Space Monitor is a Windows application that watches free disk space across your
Windows servers and emails you before a drive fills up. It reads your server list from
Active Directory, lets you choose which servers and drives to watch, and runs automatically
on a schedule.

## Download and install

1. Download the latest `DiskSpaceMonitor-Setup-x.y.z.exe` from the **Releases** page.
2. Run it (administrator rights are required) and follow the setup wizard.
3. Launch **Disk Space Monitor** from the Start menu.

No separate .NET installation is needed. The installer is self-contained.

## What it does

- Reads Windows servers from Active Directory and lets you pick which ones to monitor.
- Per-drive alert thresholds, by percentage or by free GB.
- Email alerts through your SMTP relay, routed to recipient groups, with an admin copy.
- Separate notifications for all clear, volume health warnings, and unassigned servers,
  each of which can be turned on or off per audience (admin and groups).
- Scheduled daily or weekly scans through Windows Task Scheduler, with an email to the
  admin if a scheduled scan fails.
- Trends screen with a days-until-full forecast per drive.
- Cluster Shared Volume (CSV) monitoring for failover clusters.
- Backup and restore of all settings.
- Account and SMTP passwords are encrypted on the machine with the Windows Data Protection
  API (DPAPI) and are never stored in plain text.

## Requirements

- Windows 10/11 or Windows Server, 64-bit.
- Administrator rights to install.
- For live scans: network access to the target servers (WinRM/CIM) and an account with
  read permission. A mock mode is available to try the app without real servers.

## License

This software is distributed under its End User License Agreement (see `LICENSE`).
By installing or using it you accept that agreement.
