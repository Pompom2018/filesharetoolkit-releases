# FileShareToolkit v0.9

Version 0.9 is the first installable application version of FileShareToolkit.
It keeps the original portable script available while adding a Windows desktop
app, CLI, background service queue, Robocopy-backed copy engine, permission
audit reporting, and MSI packaging workflow.

## Scope

- WPF desktop app for local job configuration and progress visibility.
- CLI commands for audit, copy, run, discover, queue, status, and results.
- Windows service for queued long-running jobs.
- Shared engine for pre-scan, permission audit, Robocopy command generation,
  progress aggregation, and result artifact writing.
- Multi-share jobs through `pathPairs`.
- Bounded permission workers and parallel copy orchestration.
- Local result artifacts:
  - `result.json`
  - `permission-findings.csv`
  - `robocopy-summary.txt`
  - `report.html`
- WiX MSI source and Windows CI workflow.

## Build

Run on Windows:

```powershell
.\scripts\build-v0.9.ps1 -PackageMsi -PreparePublicRelease
```

The build publishes self-contained `win-x64` app, CLI, and service executables,
packages the MSI, and prepares public release files with checksums.

## Verification Gate

This version must be verified on Windows before publishing the MSI:

```powershell
dotnet restore .\FileShareToolkit.sln
dotnet build .\FileShareToolkit.sln -c Release --no-restore
dotnet run --project .\tests\FileShareToolkit.Engine.Tests\FileShareToolkit.Engine.Tests.csproj -c Release --no-build
.\scripts\build-v0.9.ps1 -PackageMsi -PreparePublicRelease
```

## Repository Model

The source belongs in:

```text
https://github.com/Pompom2018/filesharetoolkit-private
```

Public release assets belong in:

```text
https://github.com/Pompom2018/filesharetoolkit-releases
```
