# Lab 01 - Windows Local Administration

## Overview

This lab focuses on Windows local administration in a simulated business environment, covering local user and group management, NTFS permissions, access control and user-specific Local Group Policy.

The objective was to configure different levels of access for Finance and Sales users, restrict selected system settings for a specific user, and verify that the configured permissions and policies behaved as expected.

This lab builds on the Windows 11 virtual machine established in Lab 00.

## Lab Environment

| Component               | Configuration                                                    |
| ----------------------- | ---------------------------------------------------------------- |
| Host Operating System   | macOS                                                            |
| Virtualisation Platform | VMware Fusion                                                    |
| Guest Operating System  | Windows 11 Pro (ARM64)                                           |
| Computer Name           | IT-LAB-W11                                                       |
| Environment Type        | Standalone Windows workstation                                   |
| Test Directory          | C:\IT-Lab\Finance                                                |
| Administration Tools    | Computer Management, Local Users and Groups, MMC, Command Prompt |

## Implementation

### 1. Local User Management

Configured local user accounts to simulate different departmental and administrative roles.

| Username      | Role          |
| ------------- | ------------- |
| Alice         | Finance User  |
| Bob           | Sales User    |
| Charlie-admin | IT Support    |
| chari         | Administrator |

Used Local Users and Groups to manage user accounts and verify the final account configuration.

### 2. Local Group Management

Created two custom local security groups to manage departmental file permissions.

| Security Group    | Member | Intended Access |
| ----------------- | ------ | --------------- |
| SG_Finance_Modify | Alice  | Modify          |
| SG_Sales_Read     | Bob    | Read & Execute  |

Assigned users to their corresponding security groups and verified group membership.

Group-based permission management was used to simplify access administration rather than assigning NTFS permissions directly to individual departmental users.

### 3. NTFS Permission Configuration

Configured NTFS permissions on the following directory:

`C:\IT-Lab\Finance`

Reviewed the existing inherited permissions and identified that Authenticated Users had Modify access.

Disabled permission inheritance and removed the broad Modify permission assigned to Authenticated Users.

Configured the final Access Control List (ACL) as follows:

| Security Principal | Permission     |
| ------------------ | -------------- |
| Administrators     | Full Control   |
| SYSTEM             | Full Control   |
| Users              | Read & Execute |
| SG_Finance_Modify  | Modify         |
| SG_Sales_Read      | Read & Execute |

The configured permissions applied to the folder, subfolders and files.

This configuration allowed Finance users to modify files while retaining read-only access for standard users without additional write permissions.

### 4. Access Control Testing

Tested the configured NTFS permissions using separate user accounts.

#### Finance User - Alice

- Accessed the Finance directory.
- Created a test file.
- Modified the existing Finance report.
- Verified that the updated content was saved successfully.

#### Sales User - Bob

- Successfully accessed and read the Finance report.
- Attempted to create a new file.
- Attempted to delete an existing file.
- Confirmed that unauthorised file creation and deletion were denied.

Used Command Prompt to validate file access independently of the graphical interface.

Commands used during testing:

```cmd
type "C:\IT-Lab\Finance\Finance-Report.txt"

del /p "C:\IT-Lab\Finance\Alice-test.txt"

echo Bob test > "C:\IT-Lab\Finance\Bob-test.txt"
```

The Access Denied responses confirmed that the configured NTFS restrictions prevented unauthorised file creation and deletion.

### 5. User-Specific Local Group Policy

Used Microsoft Management Console (MMC) to configure a user-specific Local Group Policy for Bob.

Enabled the following policy:

`User Configuration > Administrative Templates > Control Panel > Prohibit access to Control Panel and PC settings`

The policy was configured specifically for Bob rather than all users on the workstation.

### 6. Group Policy Verification

Verified the applied user policy using:

```cmd
gpresult /r /scope user
```

Confirmed that the following Group Policy Object was applied:

`Local Group Policy\Bob`

Tested Windows Settings access using separate user accounts.

- Bob was unable to open Windows Settings.
- Alice retained normal access to Windows Settings.
- The administrator account retained access to Windows Settings.

This demonstrated targeted user restrictions without unnecessarily affecting other users on the workstation.

### 7. Final Verification and Snapshot

Reviewed the final local user accounts, security groups and access control configuration.

Created a VMware Fusion snapshot named:

`Lab01-Completed`

The snapshot provides a recovery point for subsequent home lab activities.

## Validation Results

| Validation Test               | Expected Result    | Actual Result         | Status |
| ----------------------------- | ------------------ | --------------------- | ------ |
| Local user configuration      | Accounts available | Accounts verified     | Pass   |
| Finance group membership      | Alice assigned     | Membership confirmed  | Pass   |
| Sales group membership        | Bob assigned       | Membership confirmed  | Pass   |
| NTFS permission inheritance   | Disabled           | Disabled              | Pass   |
| Alice file creation           | Allowed            | Successful            | Pass   |
| Alice file modification       | Allowed            | Successful            | Pass   |
| Bob file reading              | Allowed            | Successful            | Pass   |
| Bob file creation             | Denied             | Access denied         | Pass   |
| Bob file deletion             | Denied             | Access denied         | Pass   |
| Bob-specific Group Policy     | Applied            | Confirmed by gpresult | Pass   |
| Bob Windows Settings access   | Restricted         | Access blocked        | Pass   |
| Alice Windows Settings access | Allowed            | Successful            | Pass   |
| Administrator Settings access | Allowed            | Successful            | Pass   |
| VMware snapshot               | Created            | Lab01-Completed       | Pass   |

## Evidence

The following screenshots document the key configuration stages, permission tests, Group Policy verification and final system state.

### 1. Local User and Group Management

#### Finance Security Group

Created the SG_Finance_Modify local security group to manage Finance users' file modification permissions.

<img src="./screenshots/01-finance-security-group.png" alt="Finance local security group configuration" width="700">

#### Alice's Group Membership

Verified that Alice was a member of both SG_Finance_Modify and the built-in Users group.

<img src="./screenshots/02-alice-group-membership.png" alt="Alice's local security group membership" width="700">

#### Sales Security Group

Configured SG_Sales_Read and verified Bob's membership in the group.

<img src="./screenshots/03-sales-group.png" alt="Sales security group with Bob as a member" width="700">

---

### 2. NTFS Permissions

#### Original Inherited Permissions

Reviewed the original NTFS permissions and identified the inherited Modify permission assigned to Authenticated Users.

<img src="./screenshots/04-finance-advanced-security.png" alt="Original inherited NTFS permissions on the Finance directory" width="700">

#### Final Access Control List (ACL)

Disabled permission inheritance, removed the broad Modify permission and configured group-based access permissions while retaining Full Control for Administrators and SYSTEM.

<img src="./screenshots/05-finance-final-acl.png" alt="Final NTFS access control list with inheritance disabled" width="700">

---

### 3. Access Control Testing

#### Alice - Modify Access

Verified Finance user access by creating a test file and modifying the existing Finance report.

<img src="./screenshots/06-alice-modify-test.png" alt="Finance report modified by Alice" width="700">

#### Bob - Read-Only Access

Used Command Prompt to verify that Bob could read the Finance report but could not create or delete files. Both unauthorised file operations returned Access Denied.

<img src="./screenshots/07-bob-read-only-test.png" alt="Bob's successful file reading and denied creation and deletion attempts" width="700">

---

### 4. User-Specific Local Group Policy

#### Bob-Specific Policy Configuration

Enabled the Prohibit access to Control Panel and PC settings policy specifically for Bob using Microsoft Management Console (MMC).

<img src="./screenshots/08-bob-control-panel-policy.png" alt="User-specific Local Group Policy enabled for Bob" width="700">

#### Group Policy Verification

Verified the application of Local Group Policy\Bob using gpresult. The output also confirmed Bob's membership in SG_Sales_Read.

<img src="./screenshots/09-bob-gpresult.png" alt="Group Policy result confirming Bob's applied user policy" width="700">

#### Alice - Unrestricted Settings Access

Confirmed that Alice retained normal access to Windows Settings after the Bob-specific policy was applied.

<img src="./screenshots/10-alice-settings-access.png" alt="Alice successfully accessing Windows Settings" width="700">

---

### 5. Final Verification and Snapshot

#### Final Local User Accounts

Reviewed the final local user accounts using Computer Management.

<img src="./screenshots/11-final-users.png" alt="Final local user account configuration" width="700">

#### Final Local Security Groups

Verified the presence of both custom departmental security groups.

<img src="./screenshots/12-final-groups.png" alt="Final local security group configuration" width="700">

#### Completed VMware Snapshot

Created the Lab01-Completed snapshot to preserve the completed configuration and provide a recovery point for subsequent lab activities.

<img src="./screenshots/13-completed-snapshot.png" alt="Completed Lab 01 VMware Fusion snapshot" width="700">

### Local User and Group Management

- Finance security group configuration
- Alice's group membership
- Sales security group and Bob's membership

### NTFS Permissions

- Original inherited permissions
- Final Access Control List (ACL)

### Access Control Testing

- Successful file modification by Alice
- Read-only access and denied file operations for Bob

### Local Group Policy

- User-specific policy configuration for Bob
- Group Policy application verified using gpresult
- Successful Windows Settings access for Alice

### Final Verification

- Final local user accounts
- Final local security groups
- Completed VMware snapshot

## Skills Demonstrated

- Windows 11 local administration
- Local user account and security group management
- Group-based access control
- NTFS permission and inheritance management
- Access Control List (ACL) configuration
- Permission testing and troubleshooting
- Microsoft Management Console (MMC)
- User-specific Local Group Policy configuration
- Group Policy verification using gpresult
- Command-line troubleshooting
- Virtual machine snapshot management
- Technical documentation

## Outcome

Successfully configured and validated a standalone Windows workstation with departmental user accounts, group-based NTFS permissions and targeted user restrictions.

This lab provided hands-on experience in common IT support and system administration tasks, including user account management, access permission configuration, policy enforcement and troubleshooting.

All activities were performed in a self-directed home lab environment.
