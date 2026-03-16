**Enable and/or disable Windows features and optional features.** Manage Windows Optional Features and Windows Capabilities to match your organization's baseline.

> [!IMPORTANT]
> This module requires `installBehavior` to be set to `SYSTEM`. Enabling and disabling Windows features requires elevated SYSTEM context. If the configuration uses `USER` install behavior, the module logs an error and is skipped.

## Overview

The **windowsFeatures** module manages Windows optional features enabling and disabling based on configuration. It processes two types of Windows features:

- **Windows Optional Features** - features shown in Control Panel > "Turn Windows features on or off" (e.g., Hyper-V, SMB 1.0, PowerShell 2.0). These are managed using the `features` array.
- **Windows Capabilities** - features shown in Settings > "Optional features" (e.g., Quick Assist, Windows Media Player, WordPad). These are managed using the `optionalFeatures` array.

For each configured feature, the module performs the following steps:

1. Checks the current state using `Get-WindowsOptionalFeature` or `Get-WindowsCapability`
2. Compares the current state with the desired state from configuration
3. If the states differ, applies the desired configuration:
   - **Enabled** - enables the feature with all dependencies (`-All` flag)
   - **Disabled** / **NotPresent** - disables or removes the feature
   - **LeaveAsIs** - skips any changes to the feature
4. Tracks if a system restart is required after feature changes
5. Updates the `requireReboot` flag if any feature modification needs a restart

All operations use the `-NoRestart` flag to prevent immediate reboots, allowing the script to complete all tasks before a system restart. Features configured as `LeaveAsIs` are skipped without making any API calls, avoiding unnecessary overhead from slow DISM queries.

## Configuration

The following shows the **windowsFeatures** configuration structure with examples of both Windows Optional Features and Windows Capabilities.

```json
{
  "windowsFeatures": {
    "enabled": true,
    "features": [
      {
        "FeatureName": "MicrosoftWindowsPowerShellV2Root",
        "DisplayName": "Windows PowerShell 2.0",
        "Description": "Adds or Removes Windows PowerShell 2.0.",
        "State": "Disabled",
        "RestartNeeded": false
      },
      {
        "FeatureName": "SMB1Protocol",
        "DisplayName": "SMB 1.0/CIFS File Sharing Support",
        "Description": "Support for the SMB 1.0/CIFS file sharing protocol, and the Computer Browser protocol.",
        "State": "Disabled",
        "RestartNeeded": false
      }
    ],
    "optionalFeatures": [
      {
        "Name": "App.Support.QuickAssist~~~~0.0.1.0",
        "DisplayName": "Quick Assists",
        "Description": "Help family and friends with their PC or get help from them using Quick Assist.",
        "State": "NotPresent",
        "RestartNeeded": false
      },
      {
        "Name": "Microsoft.Windows.WordPad~~~~0.0.1.0",
        "DisplayName": "WordPad",
        "Description": "Create, open, and edit .rtf, .docx, and .txt files instantly",
        "State": "NotPresent",
        "RestartNeeded": false
      }
    ]
  }
}
```

## Dataset properties

The following properties are supported in the **windowsFeatures** section.

| Property | Description | Type | Required |
| -------- | ----------- | :--: | :------: |
| **windowsFeatures** | | | |
| enabled | Enable or disable the module | Boolean | No |
| **features** (array) | | | |
| FeatureName | Windows Optional Feature name as returned by `Get-WindowsOptionalFeature` | String | Yes |
| DisplayName | Friendly name of the feature - used for logging and readability | String | No |
| Description | Description of the feature - used for documentation purposes | String | No |
| State | Desired state - `Enabled`, `Disabled`, or `LeaveAsIs` | String | Yes |
| RestartNeeded | Whether a restart is needed after the state change | Boolean | No |
| **optionalFeatures** (array) | | | |
| Name | Windows Capability name including version suffix as returned by `Get-WindowsCapability` (e.g., `App.Support.QuickAssist~~~~0.0.1.0`) | String | Yes |
| DisplayName | Friendly name of the capability - used for logging and readability | String | No |
| Description | Description of the capability - used for documentation purposes | String | No |
| State | Desired state - `Installed`, `NotPresent`, or `LeaveAsIs` | String | Yes |
| RestartNeeded | Whether a restart is needed after the state change | Boolean | No |

## Reference

The commands below must be run from an elevated PowerShell prompt (Run as Administrator).

### Windows Optional Features

List all Windows Optional Features and their current state.

```powershell
Get-WindowsOptionalFeature -Online | Sort-Object "FeatureName" | Select-Object "FeatureName", "State" | Format-Table -AutoSize
```

Search for a specific feature by name using a wildcard pattern.

```powershell
Get-WindowsOptionalFeature -Online -FeatureName "*SMB*" | Select-Object "FeatureName", "DisplayName", "State"
```

### Windows Capabilities

List all Windows Capabilities and their current state.

```powershell
Get-WindowsCapability -Online | Sort-Object "Name" | Select-Object "Name", "State" | Format-Table -AutoSize
```

Search for a specific capability by name using a wildcard pattern.

```powershell
Get-WindowsCapability -Online | Where-Object { $_.Name -like "*WordPad*" } | Select-Object "Name", "DisplayName", "State"
```

## Related resources

For more information, see the following resources.

- [Get-WindowsOptionalFeature](https://learn.microsoft.com/powershell/module/dism/get-windowsoptionalfeature) - PowerShell reference for listing and managing Windows Optional Features
- [Get-WindowsCapability](https://learn.microsoft.com/powershell/module/dism/get-windowscapability) - PowerShell reference for listing and managing Windows Capabilities

---

*Page revised: March 4, 2026*
