**Copy file(s) to device from payload package.** Deploy configuration files, scripts, or other assets to specific locations on the target device.

## Overview

The **windowsFiles** module manages file deployment to Windows devices from local or remote asset packages. It copies files from a payload package (ZIP archive) to target locations on the device.

The asset file can be sourced locally or from a remote URL:

- **Local files** - expands the ZIP archive from the specified local path to the `%TEMP%` directory.
- **Remote files** - downloads the ZIP archive from an HTTPS URL to the `%TEMP%` directory, then expands it.

For each configured file item, the module performs the following steps:

1. Validates OS build requirements (`minOSbuild` and `maxOSbuild`)
2. Expands Windows environment variables in target paths (e.g., `%ProgramData%`, `%SystemDrive%`)
3. Creates the target directory structure if it does not exist
4. Copies the source file from the expanded archive to the target location
5. Verifies file deployment success

Items can be scoped to specific Windows builds using `minOSbuild` and `maxOSbuild`. This allows a single configuration to deploy different files depending on the OS version - for example, deploying different Start Menu layout files for Windows 10 and Windows 11.

> [!NOTE]
> The script executes modules alphabetically by name. Because `windowsFiles` runs before `windowsRun`, files are available on the device before executables are launched.

## Configuration

The following shows the **windowsFiles** configuration structure with two example file copy operations targeting different OS builds.

```json
{
  "windowsFiles": {
    "enabled": true,
    "assetFile": "assets.zip",
    "items": [
      {
        "name": "Windows 10 Start Menu Layout Modification",
        "description": "Windows Start Menu Layout Modification file copy",
        "minOSbuild": "",
        "maxOSbuild": "19045",
        "sourceFile": "LayoutModification-W10.xml",
        "targetFile": "%SystemDrive%\\Users\\Default\\AppData\\Local\\Microsoft\\Windows\\Shell\\LayoutModification.xml"
      },
      {
        "name": "Windows 11 Taskbar Layout Modification",
        "description": "Windows Start Menu Layout Modification file copy",
        "minOSbuild": "22000",
        "maxOSbuild": "",
        "sourceFile": "LayoutModification-W11.xml",
        "targetFile": "%SystemDrive%\\Users\\Default\\AppData\\Local\\Microsoft\\Windows\\Shell\\LayoutModification.xml"
      }
    ]
  }
}
```

## Dataset properties

The following properties are supported in the **windowsFiles** section.

| Property | Description | Type | Required |
| -------- | ----------- | :--: | :------: |
| **windowsFiles** | | | |
| enabled | Enable or disable the module | Boolean | No |
| assetFile | Path or URL to the ZIP archive containing source files. Supports local paths and HTTPS URLs | String | Yes |
| **items** (array) | | | |
| name | Operation name - used for logging and readability | String | Yes |
| description | Description of the file copy operation - used for documentation purposes | String | No |
| minOSbuild | Minimum Windows build number required for this operation. Empty string means no restriction | String | No |
| maxOSbuild | Maximum Windows build number allowed for this operation. Empty string means no restriction | String | No |
| sourceFile | Source filename within the expanded asset archive | String | Yes |
| targetFile | Target file path on the device. Supports Windows environment variables (e.g., `%SystemDrive%`, `%ProgramData%`) | String | Yes |

## Reference

The commands below can be used to inspect environment variables and verify file operations performed by this module.

### Environment variables

List common environment variables available for use in `targetFile` paths.

```powershell
Get-ChildItem Env: | Sort-Object "Name" | Select-Object "Name", "Value" | Format-Table -AutoSize
```

### Verify deployed files

Check whether a deployed file exists at the expected target path.

```powershell
Test-Path -Path "$env:SystemDrive\Users\Default\AppData\Local\Microsoft\Windows\Shell\LayoutModification.xml"
```

### OS build number

Retrieve the current Windows build number to verify `minOSbuild` and `maxOSbuild` filtering.

```powershell
[System.Environment]::OSVersion.Version.Build
```

## Related resources

For more information, see the following resources.

- [Expand-Archive](https://learn.microsoft.com/powershell/module/microsoft.powershell.archive/expand-archive) - PowerShell reference for expanding ZIP archives

---

*Page revised: March 4, 2026*
