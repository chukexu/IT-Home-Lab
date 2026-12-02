# Lab 04 – Microsoft Entra ID & Microsoft 365 Administration

## Overview

This hands-on lab simulates common identity management and Microsoft 365 administration tasks in a small business environment.

The lab focuses on user lifecycle management, role-based access control (RBAC), licence management, Exchange Online administration, email troubleshooting and employee offboarding.

All activities were performed in a dedicated Microsoft cloud home lab using simulated employee accounts.

## Lab Environment

| Component             | Configuration        |
| --------------------- | -------------------- |
| Host OS               | macOS                |
| Virtualisation        | VMware Fusion        |
| Client OS             | Windows 11 Pro ARM64 |
| Identity Platform     | Microsoft Entra ID   |
| Microsoft 365 Licence | Business Premium     |
| Email Platform        | Exchange Online      |
| Email Client          | Outlook on the web   |

### Simulated Users

| User               | Department / Role     |
| ------------------ | --------------------- |
| Alice Finance      | Finance               |
| Bob Sales          | Sales                 |
| Charlie IT Support | IT Support            |
| Lab Administrator  | Tenant Administration |

### Administration Tools

- Microsoft Entra admin center
- Microsoft 365 admin center
- Exchange admin center
- Outlook on the web

## Implementation

### 1. User and Security Group Management

- Created cloud-based user accounts and configured department information.
- Created departmental security groups, including SG_Finance and SG_Sales.
- Assigned users to the appropriate security groups.
- Verified user properties and group membership.

**User Department Configuration**

<img src="screenshots/01-user-department-configuration.png" alt="User department configuration" width="700">

**Security Group Creation**

<img src="screenshots/02-security-group-created.png" alt="Finance security group creation" width="700">

**Security Group Membership Verification**

<img src="screenshots/03-security-group-membership.png" alt="Security group membership verification" width="700">

### 2. Role-Based Access Control (RBAC)

- Assigned the Helpdesk Administrator role to Charlie IT Support.
- Tested delegated password reset permissions.
- Verified that no matching Global Administrator role assignment was found for Charlie.
- Applied the principle of least privilege by assigning a role appropriate to helpdesk responsibilities.

**Helpdesk Administrator Role Assignment**

<img src="screenshots/04-helpdesk-admin-role-assigned.png" alt="Helpdesk Administrator role assignment" width="700">

**Delegated Password Reset Permission**

<img src="screenshots/05-helpdesk-password-reset.png" alt="Helpdesk password reset permission" width="700">

**Least Privilege Verification**

<img src="screenshots/06-least-privilege-verification.png" alt="Global Administrator role assignment check" width="700">

### 3. Authentication and Sign-in Monitoring

- Performed a password reset for a simulated employee.
- Verified successful user authentication.
- Reviewed Microsoft Entra sign-in logs.
- Tested account disabling, sign-in restriction and account re-enablement.
- Investigated failed authentication using sign-in error codes.

**Successful Microsoft 365 User Sign-in**

<img src="screenshots/07-user-signin-success.png" alt="Successful Microsoft 365 user sign-in" width="700">

**Microsoft Entra Sign-in Log Verification**

<img src="screenshots/08-signin-log-verification.png" alt="Microsoft Entra sign-in log verification" width="700">

### 4. Microsoft 365 Licence Management

- Assigned Microsoft 365 Business Premium licences to test users.
- Verified licence assignments.
- Confirmed Exchange Online mailbox availability.
- Removed a Microsoft 365 licence during employee offboarding.

**Microsoft 365 Business Premium Licence Assignment**

<img src="screenshots/09-m365-license-assigned.png" alt="Microsoft 365 Business Premium licence assignment" width="700">

### 5. Exchange Online Administration

- Accessed user mailboxes through Outlook on the web.
- Tested internal email communication between Bob Sales and Alice Finance.
- Verified successful email delivery.
- Reviewed mailbox configuration and inbox rules.

**Internal Email Delivery Verification**

<img src="screenshots/10-internal-mail-flow.png" alt="Successful internal email delivery" width="700">

### 6. Shared Mailbox and Delegation

Created an IT Support shared mailbox to simulate a centralised support inbox.

- Assigned Full Access permission to Charlie IT Support.
- Verified shared mailbox access and incoming email receipt.
- Assigned Send As permission.
- Verified email sending using the shared mailbox identity.
- Reviewed shared mailbox Sent Items settings.

Full Access and Send As permissions were managed separately to demonstrate the distinction between mailbox access and sending permissions.

**Shared Mailbox Full Access Permission**

<img src="screenshots/11-shared-mailbox-full-access.png" alt="Shared mailbox Full Access permission" width="700">

**Shared Mailbox Email Receipt**

<img src="screenshots/12-shared-mailbox-email-received.png" alt="Shared mailbox incoming email verification" width="700">

**Send As Permission Assignment**

<img src="screenshots/13-shared-mailbox-send-as-permission.png" alt="Shared mailbox Send As permission assignment" width="700">

**Send As Verification**

<img src="screenshots/14-shared-mailbox-send-as-verification.png" alt="Shared mailbox Send As verification" width="700">

**Shared Mailbox Sent Items Configuration**

<img src="screenshots/15-shared-mailbox-sent-items.png" alt="Shared mailbox Sent Items configuration" width="700">

### 7. Distribution List Management

- Created a Finance Team distribution list.
- Configured group membership.
- Tested internal email delivery to the distribution list.
- Verified successful email receipt by Alice Finance.

**Finance Team Distribution List Creation**

<img src="screenshots/16-distribution-list-created.png" alt="Finance Team distribution list creation" width="700">

**Distribution List Email Delivery**

<img src="screenshots/17-distribution-list-mail-delivery.png" alt="Distribution list email delivery verification" width="700">

### 8. Message Trace and Email Troubleshooting

Used Exchange Online Message Trace to investigate and verify email delivery.

- Searched for internal email transactions.
- Reviewed sender and recipient information.
- Examined distribution list delivery records.
- Verified detailed message delivery status.

**Delivery stages:** Received → Processed → Delivered

The message trace confirmed successful email delivery.

**Message Trace Delivery Status**

<img src="screenshots/18-message-trace-delivery-status.png" alt="Exchange Online Message Trace delivery status" width="700">

### 9. Employee Offboarding

Simulated the departure of Bob Sales and performed the following administrative actions:

| Action                       | Purpose                                      |
| ---------------------------- | -------------------------------------------- |
| Block sign-in                | Prevent future user authentication           |
| Revoke sessions              | Invalidate refresh tokens                    |
| Remove group membership      | Remove group-based access                    |
| Remove Microsoft 365 licence | Recover the assigned licence                 |
| Review sign-in logs          | Verify the reason for authentication failure |

The sign-in attempt after blocking the account failed, with Microsoft Entra recording:

- **Status:** Failure
- **Error Code:** 50057
- **Failure Reason:** The user account is disabled.

**Blocked User Sign-in Verification**

<img src="screenshots/19-offboarding-signin-blocked.png" alt="Disabled user sign-in failure and error code 50057" width="700">

**Session Revocation**

<img src="screenshots/20-offboarding-sessions-revoked.png" alt="Successful user session revocation" width="700">

**Security Group Membership Removal**

<img src="screenshots/21-offboarding-group-membership-removed.png" alt="Security group membership removal notification" width="700">

**Microsoft 365 Licence Removal**

<img src="screenshots/22-offboarding-license-removed.png" alt="Microsoft 365 licence removal verification" width="700">

## Troubleshooting Summary

| Issue                                  | Troubleshooting Action                                             | Result                        |
| -------------------------------------- | ------------------------------------------------------------------ | ----------------------------- |
| Password reset access denied           | Reviewed permissions and used the user management interface        | Password reset completed      |
| Sign-in logs initially unavailable     | Checked system time and time zone settings and reviewed logs again | Sign-in records located       |
| Shared mailbox permission verification | Checked Full Access and Send As separately                         | Access and sending verified   |
| Email delivery investigation           | Reviewed Exchange Online Message Trace                             | Delivery confirmed            |
| Disabled account authentication        | Examined sign-in error code 50057                                  | Account restriction confirmed |

## Validation Results

| Validation Item                            | Result                        |
| ------------------------------------------ | ----------------------------- |
| User and security group management         | Pass                          |
| Helpdesk Administrator role assignment     | Pass                          |
| Delegated password reset                   | Pass                          |
| Global Administrator assignment check      | Pass                          |
| User authentication and sign-in monitoring | Pass                          |
| Microsoft 365 licence assignment           | Pass                          |
| Internal email delivery                    | Pass                          |
| Shared mailbox Full Access                 | Pass                          |
| Shared mailbox Send As                     | Pass                          |
| Shared mailbox Sent Items configuration    | Reviewed                      |
| Distribution list email delivery           | Pass                          |
| Message Trace delivery verification        | Pass                          |
| Employee sign-in restriction               | Pass                          |
| Session revocation                         | Successful                    |
| Group membership removal                   | Success notification received |
| Microsoft 365 licence removal              | Pass                          |

## Technical Notes

- All activities were performed in a home lab rather than a production environment.
- Session revocation does not necessarily invalidate all existing access tokens immediately.
- Group membership removal was confirmed by an administrative success notification.
- Screenshots were reviewed for sensitive account and tenant information before publication.

## Skills Demonstrated

- Microsoft Entra ID Administration
- Identity and Access Management (IAM)
- User and Security Group Management
- Role-Based Access Control (RBAC)
- Least Privilege Administration
- Password Reset and Authentication Troubleshooting
- Microsoft 365 Licence Management
- Exchange Online Administration
- Shared Mailbox and Mailbox Delegation
- Distribution List Management
- Message Trace and Email Troubleshooting
- Employee Onboarding and Offboarding
- Sign-in Log Analysis

## Outcome

Completed a practical Microsoft Entra ID and Microsoft 365 administration lab covering identity lifecycle management, delegated administrative permissions, cloud email services and common IT support scenarios.

This project demonstrates foundational hands-on skills relevant to IT Support, Service Desk and Junior System Administrator roles.
