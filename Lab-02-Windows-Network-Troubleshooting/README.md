# Lab 02 - Windows & Network Troubleshooting

## Overview

This lab focuses on diagnosing and resolving common Windows and network issues in a simulated business environment.

The objective was to develop a structured troubleshooting approach by identifying symptoms, investigating potential causes, implementing corrective actions and verifying the results.

The lab covers TCP/IP connectivity, default gateway configuration, DHCP, DNS resolution, SMB file sharing, Local Group Policy and Windows system diagnostics.

This lab builds on the Windows workstation and local administration environment established in Lab 00 and Lab 01.

## Lab Environment

| Component               | Configuration                   |
| ----------------------- | ------------------------------- |
| Host Operating System   | macOS                           |
| Virtualisation Platform | VMware Fusion                   |
| Guest Operating System  | Windows 11 Pro (ARM64)          |
| Computer Name           | IT-LAB-W11                      |
| Network Adapter         | VMware vmxnet3 Ethernet Adapter |
| Network Type            | VMware NAT                      |
| IPv4 Address            | 172.16.38.128                   |
| Subnet Mask             | 255.255.255.0                   |
| Default Gateway         | 172.16.38.2                     |
| DHCP Server             | 172.16.38.254                   |
| DNS Server              | 172.16.38.2                     |
| Shared Folder           | C:\Lab02\Finance                |
| SMB Share               | \\localhost\Finance             |

## Troubleshooting Methodology

A structured troubleshooting process was followed throughout the lab:

1. Identify the reported issue and observed symptoms.
2. Collect relevant system and network information.
3. Investigate potential causes.
4. Test the suspected cause.
5. Implement corrective actions.
6. Verify functionality after the change.
7. Restore the intended configuration where required.

## Implementation

### 1. Network Baseline Verification

Established a working network baseline before introducing simulated faults.

The following commands were used to inspect the network configuration and verify connectivity:

```cmd
ipconfig /all
ping 1.1.1.1
nslookup www.microsoft.com
```

The initial checks confirmed that:

- The workstation had a valid IPv4 configuration.
- DHCP was enabled.
- A default gateway and DNS server were assigned.
- External IP connectivity was available.
- DNS name resolution was functioning.

This baseline provided a reference for subsequent troubleshooting and recovery verification.

### 2. Default Gateway and DHCP Troubleshooting

#### Problem

Simulated a network connectivity issue involving the default gateway configuration.

External connectivity tests returned destination host unreachable messages and request timeouts.

#### Investigation

Reviewed the workstation's IPv4 configuration, subnet mask, default gateway and DHCP settings.

Used the following commands to inspect the configuration and test connectivity:

```cmd
ipconfig /all
ping 1.1.1.1
```

#### Resolution

Restored the correct default gateway configuration:

- IPv4 Address: 172.16.38.128
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.38.2

Returned the workstation to automatic IP configuration through DHCP.

#### Verification

- External connectivity was restored.
- All four ICMP echo requests received successful replies.
- Packet loss was reduced to 0%.
- DHCP configuration was verified.

### 3. DNS Resolution Troubleshooting

#### Problem

Simulated a DNS configuration issue by manually assigning an incorrect DNS server address.

The workstation could reach an external IP address but was unable to resolve domain names successfully.

#### Investigation

Compared IP connectivity with DNS name resolution using:

```cmd
ping 1.1.1.1
nslookup www.microsoft.com
```

The results showed:

- External IP connectivity remained available with 0% packet loss.
- DNS queries repeatedly timed out.
- The configured DNS server was 192.0.2.53.

These results isolated the issue to DNS resolution rather than a general loss of network connectivity.

#### Resolution

Restored automatic DNS server assignment through DHCP.

The workstation returned to using 172.16.38.2 as its DNS server.

#### Verification

- DNS queries returned valid IP address results.
- External IP connectivity remained functional.
- The Microsoft website was successfully accessed through Microsoft Edge.

### 4. SMB Share and NTFS Permission Troubleshooting

#### Problem

A simulated Sales user, Bob, was unable to create files through the Finance SMB share.

The shared folder was accessed using:

```text
\\localhost\Finance
```

Windows displayed a destination folder access denied message.

#### Investigation

Compared local folder access with access through the SMB share.

The local folder was located at:

```text
C:\Lab02\Finance
```

Bob was able to create a file locally but was unable to create a file through the network share.

Reviewed both NTFS permissions and SMB share permissions to identify the access restriction.

The investigation demonstrated that local file access is governed by NTFS permissions, while SMB access is subject to both share and NTFS permissions.

#### Resolution and Controlled Testing

Temporarily changed the SMB share permissions for Everyone from Read to Change.

| Permission   | Initial Configuration | Temporary Configuration |
| ------------ | --------------------- | ----------------------- |
| Full Control | Not Allowed           | Not Allowed             |
| Change       | Not Allowed           | Allowed                 |
| Read         | Allowed               | Allowed                 |

After the temporary change, Bob successfully created a file through the SMB share.

This confirmed that the share-level restriction was preventing write access.

#### Permission Rollback

Restored the original Read-only share permissions after completing the controlled test.

Verified that write access through the SMB share was restricted again.

This ensured that the intended access restrictions remained in place.

### 5. Local Group Policy Troubleshooting

Investigated a simulated user issue involving restricted access to Windows Settings.

Reviewed the user-specific Local Group Policy previously configured for Bob.

The relevant policy was:

```text
User Configuration
  Administrative Templates
    Control Panel
      Prohibit access to Control Panel and PC settings
```

Used Group Policy Result information to investigate the applied policy configuration.

```cmd
gpresult /r /scope user
```

The investigation identified that the restriction was associated with the configured user-specific policy rather than an unexpected Windows application failure.

The intended policy restriction was retained.

### 6. Windows Event Log Investigation

Used Windows Event Viewer to investigate system errors and review diagnostic information.

Reviewed the System event log, including the following event:

| Property | Details          |
| -------- | ---------------- |
| Log Name | System           |
| Source   | BitLocker-Driver |
| Event ID | 24641            |
| Level    | Error            |
| Computer | IT-LAB-W11       |

The event indicated an unexpected error while attempting to retrieve the BitLocker volume master key during restart.

The event was investigated alongside the current BitLocker configuration to assess the system state.

### 7. BitLocker Status Verification

Used an elevated Command Prompt to inspect the encryption and protection status of the operating system volume.

```cmd
manage-bde -status C:
```

The results were:

| Property             | Observed Status           |
| -------------------- | ------------------------- |
| Volume               | C:                        |
| Volume Size          | 98.92 GB                  |
| BitLocker Version    | 2.0                       |
| Conversion Status    | Used Space Only Encrypted |
| Percentage Encrypted | 100%                      |
| Encryption Method    | XTS-AES 128               |
| Protection Status    | Protection Off            |
| Lock Status          | Unlocked                  |
| Key Protectors       | None Found                |

The results demonstrated that encryption status and active BitLocker protection are separate considerations.

Although the used disk space was encrypted, active BitLocker protection was disabled and no key protectors were present.

This condition was identified during the diagnostic process. BitLocker remediation was outside the scope of this lab.

### 8. Windows System File Integrity Verification

Used System File Checker to investigate potential Windows system file corruption.

```cmd
sfc /scannow
```

The scan completed successfully and returned:

```text
Windows Resource Protection did not find any integrity violations.
```

No protected Windows system file integrity violations were identified.

### 9. Final Network Verification

Performed final network checks after completing the troubleshooting activities.

```cmd
ipconfig /all
ping 1.1.1.1
nslookup www.microsoft.com
```

The final verification confirmed:

- Valid network configuration.
- Successful external IP connectivity.
- Four successful ICMP echo replies with 0% packet loss.
- Successful DNS name resolution.

## Validation Results

| Test                              | Observed Result                            | Status              |
| --------------------------------- | ------------------------------------------ | ------------------- |
| Initial IPv4 Configuration        | Valid configuration                        | Pass                |
| Initial Internet Connectivity     | Successful                                 | Pass                |
| Initial DNS Resolution            | Successful                                 | Pass                |
| Gateway Connectivity Failure      | Failure reproduced                         | Pass                |
| Network Connectivity Recovery     | 0% packet loss                             | Pass                |
| DHCP Configuration                | Automatic configuration verified           | Pass                |
| DNS Failure Simulation            | DNS request timed out                      | Pass                |
| DNS Fault Isolation               | IP connectivity available while DNS failed | Pass                |
| DNS Recovery                      | Name resolution restored                   | Pass                |
| Browser Connectivity              | Website successfully accessed              | Pass                |
| Initial SMB Write Test            | Access denied                              | Pass                |
| Local File Creation               | Successful                                 | Pass                |
| Temporary Share Permission Change | Change permission allowed                  | Pass                |
| SMB Write Test After Change       | Successful                                 | Pass                |
| Share Permission Rollback         | Read-only permissions restored             | Pass                |
| SMB Rollback Verification         | Write access denied                        | Pass                |
| Local Group Policy Investigation  | Intended restriction identified            | Pass                |
| Event Log Investigation           | BitLocker Event ID 24641 identified        | Pass                |
| BitLocker Status Check            | Protection Off identified                  | Diagnostic Complete |
| System File Integrity Check       | No integrity violations                    | Pass                |
| Final Network Connectivity        | 0% packet loss                             | Pass                |
| Final DNS Resolution              | Successful                                 | Pass                |

## Evidence

The screenshots document the initial system configuration, simulated faults, troubleshooting activities, corrective actions and final verification results.

### Network Baseline

**01 - Initial Network Configuration**

Reviewed the workstation's IPv4 address, subnet mask, default gateway, DHCP server and DNS configuration.

<img src="./screenshots/01-network-ipconfig.png" alt="Initial network configuration" width="700">

**02 - Internet Connectivity Test**

Verified external IP connectivity using ICMP echo requests.

<img src="./screenshots/02-internet-ping.png" alt="Initial internet connectivity test" width="700">

**03 - Initial DNS Resolution**

Verified DNS name resolution before introducing simulated network faults.

<img src="./screenshots/03-dns-lookup.png" alt="Initial DNS resolution test" width="700">

### Gateway and DHCP Troubleshooting

**04 - Gateway Connectivity Failure**

Observed destination host unreachable messages and request timeouts during the simulated connectivity issue.

<img src="./screenshots/04-gateway-connectivity-failure.png" alt="Network connectivity failure" width="700">

**05 - Corrected Gateway Configuration**

Reviewed and configured the correct IPv4 address, subnet mask, default gateway and DNS settings.

<img src="./screenshots/05-gateway-configuration.png" alt="Corrected gateway configuration" width="700">

**06 - Network Connectivity Restored**

Verified successful external IP connectivity with four successful replies and 0% packet loss.

<img src="./screenshots/06-connectivity-restored.png" alt="Restored network connectivity" width="700">

**07 - DHCP Configuration Verification**

Confirmed that automatic IP configuration through DHCP was enabled.

<img src="./screenshots/07-dhcp-verification.png" alt="DHCP configuration verification" width="700">

### DNS Troubleshooting

**08 - Incorrect DNS Configuration**

Simulated a DNS resolution issue by manually configuring the DNS server address as 192.0.2.53.

<img src="./screenshots/08-incorrect-dns-configuration.png" alt="Incorrect DNS server configuration" width="700">

**09 - DNS Resolution Failure**

Confirmed that external IP connectivity remained available while DNS queries repeatedly timed out.

<img src="./screenshots/09-dns-resolution-failure.png" alt="Successful IP connectivity with failed DNS resolution" width="700">

**10 - DNS Settings Restored**

Restored automatic DNS server assignment through DHCP.

<img src="./screenshots/10-dns-settings-restored.png" alt="Automatic DNS configuration restored" width="700">

**11 - Successful DNS Resolution**

Verified that DNS queries returned IP address results after restoring the correct DNS configuration.

<img src="./screenshots/11-dns-resolution-success.png" alt="Successful DNS resolution after recovery" width="700">

**12 - Browser Connectivity Verification**

Confirmed successful access to the Microsoft website using Microsoft Edge.

<img src="./screenshots/12-browser-connectivity-verification.png" alt="Successful website access after DNS recovery" width="700">

### SMB Permission Troubleshooting

**13 - Initial SMB Write Access Denied**

Reproduced the access denied error when attempting to create a file through the Finance SMB share.

<img src="./screenshots/13-smb-write-denied.png" alt="SMB write access denied" width="700">

**14 - Successful Local File Creation**

Verified that Bob could create a file directly within the local Finance folder.

<img src="./screenshots/14-bob-local-write-success.png" alt="Successful local file creation by Bob" width="700">

**15 - Temporary Share Permission Change**

Temporarily enabled Change permission for Everyone to investigate the share-level access restriction.

<img src="./screenshots/15-share-change-permission.png" alt="Temporary SMB share permission change" width="700">

**16 - Successful SMB File Creation**

Verified that Bob could create a file through the SMB share after the temporary permission change.

<img src="./screenshots/16-smb-write-success.png" alt="Successful SMB file creation after permission change" width="700">

**17 - Share Permission Rollback**

Restored the original Read-only share permissions after completing the controlled test.

<img src="./screenshots/17-share-permission-rollback.png" alt="SMB share permissions restored to read-only" width="700">

**18 - SMB Rollback Verification**

Confirmed that write access through the SMB share was restricted again following the permission rollback.

<img src="./screenshots/18-smb-rollback-verification.png" alt="SMB write access denied after permission rollback" width="700">

### Windows System Troubleshooting

**19 - Windows Event Viewer Investigation**

Reviewed BitLocker-Driver Event ID 24641 in the Windows System event log.

<img src="./screenshots/19-event-viewer-error.png" alt="BitLocker Event ID 24641 investigation" width="700">

**20 - BitLocker Status Verification**

Identified that the used disk space was encrypted but active BitLocker protection was disabled and no key protectors were present.

<img src="./screenshots/20-bitlocker-status.png" alt="BitLocker encryption and protection status" width="700">

**21 - System File Integrity Verification**

Completed a System File Checker scan and confirmed that no protected Windows system file integrity violations were found.

<img src="./screenshots/21-sfc-scan-result.png" alt="System File Checker scan results" width="700">

**22 - Final Network Verification**

Verified successful external IP connectivity with 0% packet loss and successful DNS name resolution.

<img src="./screenshots/22-final-network-verification.png" alt="Final network connectivity and DNS verification" width="700">

## Skills Demonstrated

- Windows 11 troubleshooting
- Structured fault isolation and diagnosis
- TCP/IP configuration and troubleshooting
- Default gateway and DHCP troubleshooting
- DNS configuration and name resolution
- Command-line network diagnostics
- SMB file sharing and permission troubleshooting
- NTFS and share permission analysis
- Local Group Policy troubleshooting
- Group Policy Result analysis
- Windows Event Viewer investigation
- BitLocker encryption and protection status assessment
- Windows system file integrity verification
- Configuration rollback and post-change validation
- Technical documentation

## Outcome

Successfully diagnosed and resolved simulated network connectivity and DNS issues, investigated SMB access restrictions, and verified the intended Windows configuration following controlled troubleshooting activities.

The lab also developed practical experience in investigating Group Policy restrictions, reviewing Windows system events, assessing BitLocker protection status and verifying system file integrity.

These activities strengthened troubleshooting, problem-solving and technical documentation skills relevant to IT Support, Service Desk and junior system administration roles.

All activities were performed in a self-directed home lab environment.
