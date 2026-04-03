# Export-AzureAD-Users-and-Licenses

A PowerShell script that exports all Azure Active Directory users and their assigned Microsoft 365 licenses to a CSV file. **No privileged (admin) access required.**

## What It Does

- Connects to Azure AD using your standard user credentials
- Retrieves all user accounts in the organization
- Resolves license SKUs to human-readable names
- Exports a CSV with user details and license assignments
- Generates error and info log files alongside the CSV

## Usage

```powershell
# From a PowerShell prompt
Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process
.\Export-AzureAD-Users-and-Licenses.ps1

# Or from cmd.exe / Run dialog
powershell -ExecutionPolicy Bypass -File ".\Export-AzureAD-Users-and-Licenses.ps1"
```

## Parameters

| Parameter | Description | Default |
|---|---|---|
| `-ExportPath` | Path for the output CSV file | Current directory |
| `-InfoLog` | Write informational messages to log file | `$true` |
| `-Disconnect` | Disconnect from Azure AD after completion | `$true` |

## Requirements

- Azure AD PowerShell module (`AzureAD`)
- PowerShell 5.1+ (Windows)
- Tested on: Windows 10.0.22000, PowerShell 5.1.22000.653

## Warning

This script loads nearly all of your organization's user accounts into memory. It is recommended to **reboot or at minimum close PowerShell** after the script completes.

## Legal

You the executor, runner, user accept all liability. This code comes with ABSOLUTELY NO WARRANTY. Redistributable under GPL v3.
