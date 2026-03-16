**Windows gecko** is a desired state configuration tool for Windows 10/11 devices, targeting [Windows Autopilot](https://learn.microsoft.com/autopilot/overview/ "Overview of Windows Autopilot") and [Microsoft Intune](https://learn.microsoft.com/mem/intune/ "Microsoft Intune") deployments. A single PowerShell script reads a JSON configuration file and applies modular settings - apps, features, registry, services, files, executables, branding, and regional settings.

For a full overview of the project, see the [README](https://github.com/dotjesper/windows-gecko "Windows gecko repository").

> [!IMPORTANT]
> Windows gecko is a **desired state configuration** tool - not a policy enforcement solution. The purpose is to set sensible defaults and baselines for end users, not to restrict or prevent users from changing settings.

## Getting started

Get up and running in four steps.

1. Download the [latest release](https://github.com/dotjesper/windows-gecko/releases/latest "Windows gecko latest release") or clone the [repository](https://github.com/dotjesper/windows-gecko "Windows gecko repository")
2. Review the provided JSON configuration files, create your own, or use the [samples](https://github.com/dotjesper/windows-gecko/tree/main/samples "Sample configurations") for inspiration
3. Run the script:
    ```shell
    REM Apply the computer baseline configuration
    powershell.exe -NoLogo -ExecutionPolicy "Bypass" -File ".\gecko.ps1" -configFile ".\configC.json" -Verbose

    REM Apply the user baseline configuration
    powershell.exe -NoLogo -ExecutionPolicy "Bypass" -File ".\gecko.ps1" -configFile ".\configU.json" -Verbose
    ```
    > [!TIP]
    > Run `Get-Help .\gecko.ps1 -Full` to see all available parameters and examples.
4. Review the log file for results

For the full parameter reference and usage examples, see the [README](https://github.com/dotjesper/windows-gecko#usage "Windows gecko README").

## Feature modules

The following modules are available for configuring Windows devices.

> [!IMPORTANT]
> Before configuring any feature modules, review the [[Configuring Core configuration]] page - it covers the required metadata, run conditions, and install behavior that control how the script operates.

Each feature is implemented as a module, controlled through the JSON configuration file. Modules set to `enabled: false` or not present are skipped and logged accordingly.

| Module | Description | Status |
| --- | --- | --- |
| [[Configuring Windows Apps]] | Remove Windows In-box Apps and Store Apps | Available |
| [[Configuring Windows branding]] | Configure OEM information and Registration | Available |
| [[Configuring Windows Config]] | Configure Windows using WinGet Configuration | In development |
| [[Configuring Windows Features]] | Enable and/or disable Windows features and optional features | Available |
| [[Configuring Windows Files]] | Copy file(s) to device from payload package | Available |
| [[Configuring Windows Groups]] | Add accounts to local groups | In review |
| [[Configuring Windows Registry]] | Modify Windows registry entries (add, change, and remove) | Available |
| [[Configuring Windows Run]] | Run local executables and/or download and run executables | Available |
| [[Configuring Windows Scheduled Tasks]] | Configure/reconfigure Windows Scheduled Tasks | In development |
| [[Configuring Windows Services]] | Configure/reconfigure Windows Services | Available |
| [[Configuring Windows TCR]] | Windows Time zone, culture, and regional settings manager | Preview |

> [!NOTE]
> The script executes modules alphabetically by name - this is by design. Module naming follows a deliberate convention to ensure correct sequencing. For example, windowsFiles runs before windowsRun, ensuring files are available before execution.

Have an idea for a new module? Share it via [Issues](https://github.com/dotjesper/windows-gecko/issues "Report an issue") or [Discussions](https://github.com/dotjesper/windows-gecko/discussions "Join the discussion").

## Requirements

The script has minimal dependencies and is designed to run in restricted environments.

- PowerShell 5.1
- SYSTEM context requires local administrative rights
- In environments enforcing [Windows Defender Application Control](https://learn.microsoft.com/windows/security/application-security/application-control/windows-defender-application-control/wdac "WDAC") (WDAC) or [AppLocker](https://learn.microsoft.com/windows/security/application-security/application-control/windows-defender-application-control/applocker/applocker-overview "AppLocker overview"), the script must be code-signed with a trusted certificate

The script is verified with [PSScriptAnalyzer](https://learn.microsoft.com/powershell/module/psscriptanalyzer/ "PowerShell Script Analyzer") and is compatible with [PowerShell Constrained Language Mode](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_language_modes "PowerShell Language Modes") (CLM).

> [!TIP]
> The script is tested on Windows 11 24H2 Pro and Enterprise 64-bit and ARM64 but is expected to work on other Windows 10/11 editions.

> [!NOTE]
> Windows gecko should be configured to run in either SYSTEM or USER context - not both. Combining contexts in a single configuration is not supported and may cause undesired results.

## Quick links

Key resources for getting the most out of Windows gecko.

- [[Configuring Core configuration]] - JSON configuration structure and schema reference
- [[Change Log]] - Full version history
- [README](https://github.com/dotjesper/windows-gecko "Windows gecko repository") - Project overview, parameters, and deployment examples
- [Issues](https://github.com/dotjesper/windows-gecko/issues "Report an issue") - Report bugs or request features
- [Discussions](https://github.com/dotjesper/windows-gecko/discussions "Join the discussion") - Questions, ideas, and conversations

---

*Page revised: March 15, 2026*
