# Lab 00 - Windows Virtual Machine Setup

## Overview

This lab establishes a Windows 11 virtual environment for hands-on IT administration, system configuration and troubleshooting.

The objective was to deploy a functional Windows virtual machine, verify system resources and network connectivity, and create a baseline recovery point for subsequent labs.

## Lab Environment

| Component               | Configuration          |
| ----------------------- | ---------------------- |
| Host OS                 | macOS                  |
| Virtualisation Platform | VMware Fusion          |
| Guest OS                | Windows 11 Pro (ARM64) |
| Computer Name           | IT-LAB-W11             |
| CPU                     | 4 Virtual CPU Cores    |
| Memory                  | 8 GB                   |
| Storage                 | 100 GB                 |
| Virtual TPM             | Enabled                |

## Implementation

### 1. Virtual Machine Deployment

- Created and configured a Windows 11 virtual machine.
- Allocated CPU, memory and virtual disk resources.
- Completed Windows installation and initial configuration.
- Verified successful access to the Windows desktop.

### 2. System Configuration

- Verified operating system and system architecture.
- Inspected hardware and memory configuration using System Information.
- Confirmed the virtual machine was ready for further administration tasks.

### 3. Network Connectivity Verification

Used Windows command-line utilities to inspect network configuration and verify connectivity.

| Command                  | Purpose                                         |
| ------------------------ | ----------------------------------------------- |
| `ipconfig /all`          | Inspect IP, DHCP, gateway and DNS configuration |
| `ping` (default gateway) | Verify local network connectivity               |
| `ping 1.1.1.1`           | Verify external IP connectivity                 |
| `nslookup`               | Verify DNS name resolution                      |

Successfully verified local network connectivity, external IP connectivity and DNS resolution.

### 4. Windows Update

- Verified access to Windows Update.
- Checked the operating system's update status.

### 5. Snapshot and Recovery

Created a VMware Fusion snapshot named `Lab00-Clean-Install` to establish a baseline recovery point before performing further system administration tasks.

## Validation Results

| Verification Item            | Result |
| ---------------------------- | ------ |
| Windows 11 Installation      | Passed |
| System Information           | Passed |
| Memory Configuration         | Passed |
| IP Configuration             | Passed |
| Default Gateway Connectivity | Passed |
| External IP Connectivity     | Passed |
| DNS Resolution               | Passed |
| Windows Update Accessibility | Passed |
| Snapshot Creation            | Passed |

## Evidence

### 1. Windows Desktop

Successfully deployed Windows 11 and completed the initial setup.

<img src="./screenshots/01-windows-desktop.png" alt="Windows Desktop" width="700">

### 2. System Information

Verified the operating system, system architecture and hardware configuration.

<img src="./screenshots/02-windows-system-information.png" alt="System Information" width="700">

### 3. Memory Configuration

Verified the allocated virtual machine memory.

<img src="./screenshots/03-windows-memory-information.png" alt="Memory Configuration" width="700">

### 4. IP Configuration

Inspected IP addressing, DHCP, default gateway and DNS settings using `ipconfig /all`.

<img src="./screenshots/04-network-ipconfig.png" alt="IP Configuration" width="700">

### 5. Default Gateway Connectivity

Verified connectivity between the virtual machine and its default gateway.

<img src="./screenshots/05-ping-default-gateway.png" alt="Default Gateway Connectivity" width="700">

### 6. External IP Connectivity

Verified external IP connectivity by pinging `1.1.1.1`.

<img src="./screenshots/06-ping-external-ip.png" alt="External IP Connectivity" width="700">

### 7. DNS Resolution

Verified DNS name resolution using `nslookup`.

<img src="./screenshots/07-dns-nslookup.png" alt="DNS Resolution" width="700">

### 8. Windows Update

Verified access to Windows Update and checked the update status.

<img src="./screenshots/08-windows-update.png" alt="Windows Update" width="700">

### 9. VMware Snapshot

Created a baseline snapshot named `Lab00-Clean-Install` for future recovery.

<img src="./screenshots/09-vmware-snapshot.png" alt="VMware Snapshot" width="700">

## Skills Demonstrated

- Virtual Machine Deployment and Configuration
- Windows 11 Installation and Administration
- System Configuration and Verification
- TCP/IP and Network Diagnostics
- DNS Resolution Testing
- Windows Command-Line Utilities
- Virtual Machine Snapshot Management

## Outcome

Successfully established a functional Windows 11 virtual lab environment with verified network connectivity and a baseline recovery point.

This environment provides the foundation for subsequent Windows administration, network troubleshooting, PowerShell, identity and endpoint management labs.
