# Lab 03 - PowerShell Administration

## Overview

This lab focuses on Windows administration, system diagnostics and basic automation using Windows PowerShell.

The objective was to develop practical PowerShell skills for common IT support and system administration tasks, including system information collection, Windows service monitoring, event log analysis, error handling and automated reporting.

This lab builds on the Windows administration and troubleshooting skills developed in Lab 01 and Lab 02, with a greater focus on command-line administration and repeatable administrative tasks.

## Lab Environment

| Component               | Configuration                                                |
| ----------------------- | ------------------------------------------------------------ |
| Host Operating System   | macOS                                                        |
| Virtualisation Platform | VMware Fusion                                                |
| Guest Operating System  | Windows 11 Pro (ARM64)                                       |
| Computer Name           | IT-LAB-W11                                                   |
| PowerShell Version      | Windows PowerShell 5.1                                       |
| User Account            | Charlie-admin                                                |
| Virtual CPU             | 4 cores                                                      |
| Allocated Memory        | 8 GB                                                         |
| Script Directory        | `C:\IT-Lab\Scripts`                                          |
| Report Directory        | `C:\IT-Lab\Reports`                                          |
| Tools                   | Windows PowerShell, Windows Terminal, Notepad, File Explorer |

## Implementation

### 1. PowerShell Environment and User Identity

Verified the installed PowerShell version, current user identity and local security group membership before performing administrative tasks.

Commands used:

```powershell
$PSVersionTable
whoami
whoami /groups
```

The environment was confirmed to be running Windows PowerShell 5.1 under the Charlie-admin local account.

Group membership and security token information were reviewed to understand the difference between administrator group membership and an elevated PowerShell session.

The Administrators group was marked as deny-only, and the session was running at Medium Mandatory Level, indicating a non-elevated security token.

### 2. Windows Service Discovery and Filtering

Used PowerShell to retrieve Windows services and filter the results based on their current status.

```powershell
Get-Service

Get-Service | Where-Object {$_.Status -eq "Running"}
```

This demonstrated the use of the PowerShell pipeline, object properties and conditional filtering.

These commands are useful for identifying active services and investigating service-related issues during IT support activities.

### 3. System Information Collection

Collected hardware and operating system information using `Get-ComputerInfo` and selected relevant properties for system inventory purposes.

```powershell
Get-ComputerInfo | Select-Object CsName, WindowsProductName, WindowsVersion, OsArchitecture, CsProcessors, CsTotalPhysicalMemory
```

The collected information included:

- Computer name
- Windows product name
- Windows version property
- Processor architecture
- Processor information
- Total physical memory

The system reported an ARM 64-bit processor architecture and approximately 7.99 GB of physical memory.

A Windows product name reporting discrepancy was identified and is documented in the Known Issues and Limitations section.

### 4. Windows Service Status and Startup Configuration

Investigated the Windows Search service using both standard PowerShell service commands and CIM queries.

```powershell
Get-Service -Name WSearch

Get-CimInstance Win32_Service -Filter "Name='WSearch'" |
    Select-Object Name, State, StartMode
```

Verification results:

| Property      | Result         |
| ------------- | -------------- |
| Service Name  | WSearch        |
| Display Name  | Windows Search |
| Service State | Running        |
| Startup Mode  | Auto           |

This demonstrated the difference between a service's current operational state and its configured startup mode.

### 5. Windows Event Log Analysis

Retrieved recent Windows System events using `Get-WinEvent`.

```powershell
Get-WinEvent -LogName System -MaxEvents 10 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName
```

Reviewed event timestamps, event IDs, severity levels and event providers.

The retrieved events included records from:

- Microsoft-Windows-Kernel-Power
- Microsoft-Windows-Kernel-General
- Microsoft-Windows-WindowsUpdateClient
- Service Control Manager

Filtered the System event log to identify error-level events.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Level = 2
} -MaxEvents 10
```

DistributedCOM error events with Event ID 10010 were identified in the collected results.

The events were reviewed as part of diagnostic information collection. Their presence alone was not treated as confirmation of a critical system fault.

### 6. Event Log Export and Verification

Exported recent System error events to a CSV file for further investigation and reporting.

Report location:

```text
C:\IT-Lab\Reports\Systemerrors.csv
```

Commands used:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Level = 2
} -MaxEvents 10 |
    Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message |
    Export-Csv -Path "C:\IT-Lab\Reports\Systemerrors.csv" -NoTypeInformation -Encoding UTF8
```

Verified the exported file and reviewed its contents.

```powershell
Test-Path "C:\IT-Lab\Reports\Systemerrors.csv"

Import-Csv "C:\IT-Lab\Reports\Systemerrors.csv" |
    Select-Object -First 5 TimeCreated, Id, LevelDisplayName, ProviderName
```

The file existence check returned `True`, and the imported CSV displayed the expected System error records.

### 7. PowerShell Execution Policy Troubleshooting

Encountered a PowerShell security exception when attempting to execute a locally created script.

Reviewed the execution policy configuration across all available scopes.

```powershell
Get-ExecutionPolicy -List
```

Configured the execution policy at the current-user scope.

```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```

Verified the updated configuration.

```powershell
Get-ExecutionPolicy -List
```

Final configuration:

| Scope         | Execution Policy |
| ------------- | ---------------- |
| MachinePolicy | Undefined        |
| UserPolicy    | Undefined        |
| Process       | Undefined        |
| CurrentUser   | RemoteSigned     |
| LocalMachine  | Undefined        |

The locally created PowerShell script was subsequently executed successfully.

The configuration change was limited to the current user rather than applying a machine-wide execution policy change.

### 8. PowerShell Script Development

Created four PowerShell scripts to practise repeatable administrative tasks.

| Script                   | Purpose                                                   |
| ------------------------ | --------------------------------------------------------- |
| SystemInventory.ps1      | Collect and display system inventory information          |
| ServiceHealthCheck.ps1   | Check the operational status of selected Windows services |
| ServiceErrorHandling.ps1 | Check service status and handle service lookup errors     |
| SystemReport.ps1         | Generate a system information report in a text file       |

All four script files were stored in:

```text
C:\IT-Lab\Scripts
```

#### System Inventory Script

Developed a script to collect and display system information in a structured console report.

The output included:

- Computer name
- Windows product name
- Processor architecture
- Total RAM
- Report generation date and time

The script was executed successfully after resolving the execution policy issue.

#### Service Health Check Script

Developed a script using an array, a `foreach` loop and conditional statements to check selected Windows services.

The monitored services were:

| Service Name | Display Name                       |
| ------------ | ---------------------------------- |
| WSearch      | Windows Search                     |
| Spooler      | Print Spooler                      |
| Winmgmt      | Windows Management Instrumentation |

The script demonstrated the use of arrays, loops and conditional statements for basic service monitoring.

#### Service Error Handling Script

Developed a separate script to improve service status reporting and practise error handling.

Included a deliberately non-existent service named `FakeService123` to test how the script responded to a failed service lookup.

Final execution results:

| Service        | Result  |
| -------------- | ------- |
| WSearch        | RUNNING |
| Spooler        | RUNNING |
| Winmgmt        | RUNNING |
| FakeService123 | ERROR   |

The script successfully displayed the service names, reported the operational status of the three existing services and returned a readable error message for the non-existent service.

This demonstrated basic exception handling and diagnostic output without terminating the entire script because of an individual service lookup failure.

### 9. Automated System Reporting

Developed `SystemReport.ps1` to collect system information and generate a formatted text report.

The script used:

- `Get-ComputerInfo` for system information collection
- Variables for storing retrieved information
- A PowerShell here-string for report formatting
- Mathematical rounding for memory information
- `Get-Date` for report timestamps
- `Out-File` for writing the report to disk

Generated report location:

```text
C:\IT-Lab\Reports\SystemReport.txt
```

Executed the script and verified the generated report.

```powershell
Set-Location "C:\IT-Lab\Scripts"

.\SystemReport.ps1

Test-Path "C:\IT-Lab\Reports\SystemReport.txt"

Get-Content "C:\IT-Lab\Reports\SystemReport.txt"
```

The generated report was successfully retrieved and its contents were verified.

Re-executing the script updated the existing text report without modifying the previously exported CSV event log report.

### 10. Final Script and Report Verification

Performed final checks to confirm the presence of all four PowerShell scripts and both generated report files.

Verified the script directory:

```powershell
Get-ChildItem "C:\IT-Lab\Scripts" -Filter "*.ps1"
```

Verified the report directory:

```powershell
Get-ChildItem "C:\IT-Lab\Reports"
```

Confirmed that the generated report files existed:

```powershell
Test-Path "C:\IT-Lab\Reports\Systemerrors.csv"

Test-Path "C:\IT-Lab\Reports\SystemReport.txt"
```

Both file existence checks returned `True`.

The scripts were executed again to review their final behaviour and identify any remaining limitations.

Final report files:

| File             | Purpose                              |
| ---------------- | ------------------------------------ |
| Systemerrors.csv | Exported Windows System error events |
| SystemReport.txt | Generated system inventory report    |

## Troubleshooting Summary

| Scenario                            | Resolution                                                                                                             |
| ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| PowerShell script execution blocked | Reviewed execution policy scopes and configured RemoteSigned at the CurrentUser scope.                                 |
| Invalid service lookup              | Implemented error handling to return meaningful diagnostic messages without interrupting the remaining service checks. |

These exercises demonstrated practical troubleshooting, configuration review and basic exception handling using PowerShell.

## Validation Results

| Validation Item                           | Result                                     |
| ----------------------------------------- | ------------------------------------------ |
| PowerShell environment and user identity  | Pass                                       |
| Security group membership and UAC context | Pass                                       |
| Windows service discovery and filtering   | Pass                                       |
| System information collection             | Pass                                       |
| Service status and startup configuration  | Pass                                       |
| Windows Event Log analysis                | Pass                                       |
| CSV export and content verification       | Pass                                       |
| PowerShell execution policy configuration | Pass                                       |
| System inventory script                   | Pass                                       |
| Service health check script               | Executed with output formatting limitation |
| Service error handling script             | Pass                                       |
| Automated system report generation        | Pass                                       |
| Script and report file verification       | Pass                                       |

## Technical Notes

- The lab was performed on Windows 11 Pro (ARM64). The WindowsProductName property returned by Get-ComputerInfo displayed Windows 10 Pro due to legacy product information.
- This project includes technical documentation and screenshot evidence. The original PowerShell scripts and generated report files are not included in the repository.

## Evidence

The following screenshots document the PowerShell environment, administrative commands, script development, troubleshooting activities and final validation results.

### PowerShell Environment

**01 - PowerShell Version and User Identity**

Verified the Windows PowerShell version and current user identity.

<img src="./screenshots/01-powershell-version-user-identity.png" alt="PowerShell version and user identity verification" width="700">

**02 - Group Membership and UAC**

Reviewed local security group membership and the current user security token.

<img src="./screenshots/02-group-membership-uac.png" alt="Local group membership and UAC security context" width="700">

### System and Service Administration

**03 - Running Services**

Retrieved and filtered running Windows services using the PowerShell pipeline and Where-Object.

<img src="./screenshots/03-running-services.png" alt="Windows service filtering using PowerShell" width="700">

**04 - System Information**

Collected operating system and hardware information using Get-ComputerInfo.

<img src="./screenshots/04-system-information.png" alt="System information collection using Get-ComputerInfo" width="700">

**05 - Windows Search Service Status and Startup Mode**

Verified the Windows Search service state and startup configuration using PowerShell and CIM queries.

<img src="./screenshots/05-wsearch-status-startmode.png" alt="Windows Search service status and startup mode verification" width="700">

### Event Log Analysis and Reporting

**06 - System Event Logs**

Retrieved recent Windows System events and selected relevant event properties.

<img src="./screenshots/06-system-event-logs.png" alt="Windows System event log retrieval" width="700">

**07 - System Error Filtering**

Filtered error-level System events and identified DistributedCOM events with Event ID 10010.

<img src="./screenshots/07-system-error-filter.png" alt="System error event filtering using Get-WinEvent" width="700">

**08 - Event Log CSV Export**

Exported System error events to a CSV file and verified the exported data.

<img src="./screenshots/08-eventlog-csv-export.png" alt="Event log CSV export and content verification" width="700">

### PowerShell Scripting and Error Handling

**09 - System Inventory Script Output**

Configured the current-user execution policy and successfully executed the system inventory script.

<img src="./screenshots/09-system-inventory-output.png" alt="PowerShell execution policy configuration and system inventory output" width="700">

**10 - Service Error Handling**

Checked selected Windows services and verified error handling using a deliberately non-existent service.

<img src="./screenshots/10-service-error-handling.png" alt="Windows service status checks and error handling" width="700">

**11 - Automated System Report Code**

Developed a PowerShell script to collect system information and generate a formatted text report.

<img src="./screenshots/11-system-report-code.png" alt="PowerShell automated system reporting script code" width="700">

**12 - Automated System Report Output**

Executed the system reporting script and verified the generated report contents.

<img src="./screenshots/12-system-report-output.png" alt="Automated system report execution and output verification" width="700">

### Final Verification

**13 - Report File Verification**

Verified the existence of the exported CSV event log report and the generated system information report.

<img src="./screenshots/13-report-verification.png" alt="Generated CSV and text report file verification" width="700">

**14 - Final Script Execution**

Reviewed the execution results of the four PowerShell scripts, including service monitoring, error handling, system inventory and automated reporting.

<img src="./screenshots/14-scripts-execution.png" alt="Final PowerShell script execution results" width="700">

**15 - PowerShell Script File Verification**

Verified the presence of all four PowerShell script files in the lab environment.

<img src="./screenshots/15-scripts-verification.png" alt="PowerShell script file inventory verification" width="700">

## Skills Demonstrated

- Windows PowerShell administration
- Pipeline operations and object filtering
- Windows service monitoring and management
- CIM queries and system inventory
- Windows Event Log analysis
- CSV export and diagnostic reporting
- PowerShell execution policy management
- Scripting with variables, arrays, loops and conditional statements
- Exception handling and script troubleshooting
- Automated system reporting and result verification

## Outcome

Developed practical PowerShell skills through Windows administration, system inventory, service monitoring, event log analysis and basic automation exercises.

Created four PowerShell scripts and generated two report files within the lab environment, with execution results and file verification documented through screenshot evidence.

This lab strengthened practical troubleshooting, command-line administration and automation skills relevant to IT Support and Junior System Administrator roles.

All activities were performed in a self-directed home lab environment.
