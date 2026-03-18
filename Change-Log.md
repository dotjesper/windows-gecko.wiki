
**All notable changes to Windows gecko are documented on this page.** The format is based on [Keep a Changelog](https://keepachangelog.com/) and this project adheres to [Semantic Versioning](https://semver.org/).

> [!NOTE]
> Versions prior to 1.5.2 originally used 4-segment numbering. These have been retroactively mapped to Semantic Versioning (MAJOR.MINOR.PATCH) based on the nature of each release.

---

### Version 1.5.2 - 2026-03-05

> [!IMPORTANT]
> **Version 1.5.2 is a major overhaul of the solution and includes breaking changes.** The script and configuration schema have been thoroughly reviewed, restructured, and improved. As part of this effort, AI was used to assist with reviewing and refactoring parts of the codebase, including optimizing phrases, log entries, correcting spelling errors, and improving grammatical consistency. If you are upgrading from a previous version, please review your configuration files carefully and test thoroughly in a non-production environment before deploying.

#### Added

- JSON schema validation (`gecko-config.schema.json`) for configuration files
- `-showProgress` parameter for interactive testing and troubleshooting
- `-disableLogging` parameter to suppress log file creation for interactive testing and development
- `-CultureIdentifier` parameter (replaces `-CID`) with alias support
- Full [PowerShell Constrained Language Mode](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_language_modes "PowerShell Language Modes") (CLM) compatibility
- Early-out pattern for feature modules to skip no-op or unsupported items before expensive API calls
- `minOSbuild` / `maxOSbuild` gating with 5-digit Windows build numbers across feature modules
- `Set-StrictMode -Version Latest` enforced in the `begin` block for stricter runtime variable and property checking
- Explicit `Import-Module` calls for `Appx` and `Dism` modules before windowsApps and windowsFeatures processing, with `-ErrorAction SilentlyContinue` to handle environments where the modules are unavailable
- Network connectivity probe in environment logging - configurable via `runConditions.networkProbe` and `runConditions.networkProbeCount`. Uses the Windows NCSI endpoint to measure latency and report a connectivity rating (Fast, Moderate, Slow). Disabled by default

#### In development

> Placeholder regions have been added to the script for the following modules. These are not yet functional and are included for transparency on what is coming.

- **windowsConfig** module - configure Windows using WinGet Configuration
- **windowsGroups** module - configure local group memberships
- **windowsScheduledTasks** module - configure/reconfigure Windows Scheduled Tasks

#### Changed

- Complete script restructuring - functions renamed: `fLogContent` to `Write-Log`, `fRegistryItem` to `Set-RegistryItem`
- Target platform updated from Windows 10 22H2 to Windows 11 24H2
- **windowsBranding** module status changed from PREVIEW to fully available
- **windowsGroups** module status changed from "Coming soon" to "In review"
- Improved error handling with consistent `try/catch/finally` pattern and `Write-Log -Severity` levels
- Allman brace style adopted consistently throughout the script
- Region naming convention standardized to camelCase matching JSON config keys
- Script metadata updated: new copyright, tags, and project URI references

#### Removed

- **Set Time Zone Automatically** feature removed from windowsTCR module due to compliance and user acknowledgment concerns. Functionality in review and might be added in future builds.

#### Fixed

- NTP Server configuration in windowsTCR module
- NTP Server peer list trimming replaced `.trim()` method call with `-replace` operator for CLM compatibility

#### Breaking changes

- **windowsTCR** configuration structure has been significantly updated - review and update existing windowsTCR configuration files
- `-CID` parameter renamed to `-CultureIdentifier` (aliases preserved for backward compatibility)
- Function signatures changed - any scripts calling internal functions directly will need updating
- Configuration files should be validated against the new JSON schema

---

### Version 1.2.3 - 2024-06-14

#### Added

- **windowsBranding** module implemented - configure OEM Information and Windows Registration (PREVIEW)
- Cloud-hosted configuration file support - `configFile` now accepts HTTPS URLs
- Cloud-hosted asset file download support for the windowsFiles module
- NTP Server configuration added to windowsTCR (`setNTPServer`, `setNTPServerPeerlist`)
- Registry removal now supports wildcard (`*`) to delete entire registry paths
- Garbage collection (`[gc]::Collect()`) before Default User registry hive unload for improved reliability
- Cortana and Quick Assist added to sample configuration apps

#### Changed

- windowsBranding status changed from "Coming soon" to "PREVIEW"
- Improved error handling for configuration file loading with separate local/cloud paths
- Updated README prose and wording for clarity
- CID parameter example updated from `da-DK` to `DEN` format

#### Fixed

- Merged [PR #1](https://github.com/dotjesper/windows-gecko/pull/1) from heinekmadsen: successfully unload HKDU (Default User) registry hive
- Fixed windowsTCR `Set-TimeZone`, `Set-Culture`, `Set-WinHomeLocation` to use configuration values instead of uninitialized local variables

---

### Version 1.0.0 - 2023-12-18

#### Added

- Set Time Zone Automatically feature added to windowsTCR module

#### Changed

- Updated target platform from Windows 10 21H2 to Windows 10 22H2
- Updated script GUID
- Removed old release download reference from README

#### Fixed

- Fixed registry property type names in sample and configuration JSON files: `DWORD` corrected to `REG_DWORD`, `REG_SDWORD` corrected to `REG_DWORD`
- Various bug fixes

---

### Version 0.9.4 - 2023-12-04

#### Fixed

- Bug fixes

---

### Version 0.9.1 - 2023-10-08

#### Fixed

- Bug fixes

---

### Version 0.9.0 - 2023-03-28

#### Added

- Initial public release - transition from Windows rhythm script
- windowsApps module - remove Windows In-box Apps and Store Apps
- windowsFeatures module - enable and/or disable Windows features and optional features
- windowsFiles module - copy files to device from payload package
- windowsRegistry module - modify Windows registry entries (add, change, and remove)
- windowsRun module - run local executables and/or download and run executables
- windowsServices module - configure/reconfigure Windows Services
- windowsTCR module - Windows Time zone, Culture, and Regional settings manager (PREVIEW)
- Sample configuration files

---

*Page revised: March 18, 2026*
