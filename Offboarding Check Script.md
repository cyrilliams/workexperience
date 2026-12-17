# PowerShell Offboarding Audit Script

## 1. Overview

**Objective:** Automate the detection of incomplete user offboarding tasks across Active Directory and Microsoft Entra ID.

As help desk workloads increased, certain offboarding steps were occasionally missed. I developed a PowerShell script to identify these issues, reduce potential security risks, and recover unused Microsoft 365 licenses.

### What the Script Checks

| Check | Purpose |
|---|---|
| Disabled Users Outside Disabled OU | Identifies disabled accounts that were not moved to the designated OU |
| Disabled Users with Security Groups | Finds disabled accounts that still have group memberships |
| Disabled Users with Active Licenses | Identifies disabled Entra ID accounts with assigned licenses, such as E5 or Copilot |

The script compiles its findings into an automated email report for IT review.

---

## 2. Script Configuration

The script begins by configuring the Active Directory environment.

**Initial configuration includes:**
- Importing the Active Directory PowerShell module.
- Specifying the on-premises Domain Controller.
- Defining excluded Organizational Units (OUs) and user accounts.
- Configuring Microsoft Graph authentication.

![Script Configuration](https://github.com/user-attachments/assets/7055c2aa-c3b6-4ddf-9625-71c02a160c8e)

---

## 3. Active Directory Auditing

### Check 1: Disabled Users Outside the Disabled OU

The script uses `Get-ADUser` to retrieve disabled accounts and stores them in `$DisabledUsers`.

It then filters out excluded users and OUs to identify accounts that have not been moved to the designated Disabled OU.

**Results are stored in:** `$DisabledOutsideOU`

![Disabled User Check](https://github.com/user-attachments/assets/fe4fa800-2288-45e3-a5eb-c73c26c67d20)

### Check 2: Disabled Users with Group Memberships

The script searches the Disabled OU for accounts that still belong to security groups.

It excludes:
- Specified user accounts.
- The default `Domain Users` group.

Any remaining group memberships are recorded for review.

**Results are stored in:** `$DisabledWithGroups`

![Group Membership Check](https://github.com/user-attachments/assets/00c513c8-aab0-45bc-b610-d7b63baf3712)

---

## 4. Microsoft Entra ID License Auditing

The script uses the **Microsoft Graph PowerShell SDK** to identify disabled Entra ID accounts that still have assigned Microsoft 365 licenses.

Using `Get-MgUser`, it checks for:
- Disabled accounts.
- Active license assignments.

**Results are stored in:** `$DisabledEntraUsers`

![Entra License Check](https://github.com/user-attachments/assets/3442bd89-ab5e-4aae-91a5-a1d839dff4e9)

**Purpose:** Identify unused licenses that can potentially be reclaimed, reducing unnecessary licensing costs.

---

## 5. Microsoft Graph Authentication

To access Entra ID and send automated reports, the script uses **certificate-based application authentication**.

### Configuration Steps

1. Navigate to **Entra ID > App registrations > New registration**.
2. Register an application and record its **Application (Client) ID** and **Tenant ID**.
3. Generate a certificate and upload its public certificate to the app registration.
4. Configure the required Microsoft Graph application permissions.
5. Grant administrator consent.
6. Configure `Connect-MgGraph` using the application ID, tenant ID, and certificate.

### Required Microsoft Graph Permissions

| Permission | Purpose |
|---|---|
| `User.Read.All` | Read Entra ID user accounts |
| `Directory.Read.All` | Read directory information and license assignments |
| `Mail.Send` | Send automated audit reports |

Use application permissions and restrict the app's mail-sending access to the intended reporting mailbox where possible.

![Microsoft Graph Permissions](https://github.com/user-attachments/assets/a6c1b926-1169-4053-9d8a-2575ebe907ff)

---

## 6. Automated Email Reporting

Once all checks are completed, the script generates an email containing:

1. Disabled users outside the Disabled OU.
2. Disabled users with remaining group memberships.
3. Disabled Entra ID users with assigned licenses.

The results are formatted into a readable report and sent to the designated IT mailbox.

The script then disconnects from Microsoft Graph.

![Email Report Configuration](https://github.com/user-attachments/assets/88888a28-818f-4b60-a961-7fad7271000b)

---

## 7. Results and Verification

After running the script, we successfully generated an email report identifying incomplete offboarding tasks.

### Email Report

![Email Results](https://github.com/user-attachments/assets/5702957a-1379-4ddf-8557-aa3fc8ee6164)

We verified the findings against Active Directory and Microsoft Entra ID.

**Verification included:**
- Confirming disabled accounts
