# FileShareToolkit

FileShareToolkit is a Windows file share migration and permission-audit tool.
It provides a local desktop app, CLI, Windows service queue, Robocopy-backed copy
engine, permission findings, and local HTML/CSV/JSON reports.

## Download

Download the latest MSI from the GitHub Releases page:

- `FileShareToolkit-0.9.0-win-x64.msi`
- `SHA256SUMS.txt`

Verify the MSI checksum before installing:

```powershell
Get-FileHash .\FileShareToolkit-0.9.0-win-x64.msi -Algorithm SHA256
```

Compare the hash with `SHA256SUMS.txt` from the same release.

## Requirements

- Windows Server or Windows workstation.
- Local administrator rights for installation.
- Access to the source and target file shares.
- No external database or server role is required.

## What It Installs

- `FileShareToolkit.App.exe`
- `FileShareToolkit.Cli.exe`
- `FileShareToolkit.Service.exe`
- Windows service: `FileShareToolkit`
- ProgramData folders for queue, status, results, and logs.

Default operational folders:

- `C:\ProgramData\FileShareToolkit\Queue`
- `C:\ProgramData\FileShareToolkit\Queue\Completed`
- `C:\ProgramData\FileShareToolkit\Queue\Failed`
- `C:\ProgramData\FileShareToolkit\Status`
- `C:\ProgramData\FileShareToolkit\Results`
- `C:\ProgramData\FileShareToolkit\Logs`

## Security Model

FileShareToolkit uses Robocopy for copy operations and reads Windows ACLs for
permission audit results. ProgramData folders are intended to be restricted to
Administrators and SYSTEM because queued jobs can trigger privileged copy and
permission-audit work.

Risky copy modes require explicit confirmation:

- `Mirror`
- `DataSecurityOwner`
- `FullMetadata`
- `SecurityFixOnly`

## Basic Usage

Start the desktop app from the Start menu, enter a source and target path, choose
audit/copy options, then start the job. The app writes local result artifacts:

- `result.json`
- `permission-findings.csv`
- `robocopy-summary.txt`
- `report.html`

CLI example:

```powershell
FileShareToolkit.Cli.exe run `
  --source \\SOURCE\Share `
  --target \\TARGET\Share `
  --depth 2 `
  --copy-mode DataWithSecurity `
  --output-folder C:\Temp\FileShareToolkit\run-001
```

## Support

For support, installation questions, or security reports, contact:

```text
TODO: add support contact
```
