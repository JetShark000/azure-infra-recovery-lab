# Azure Infrastructure & Recovery Lab

I built a small company network in Microsoft Azure: a Windows domain controller, security policies for staff and students, and a Linux server that people log in to with their Windows account.

**Status:** Day 1 complete. Next is Day 2, backing up and restoring the domain controller.

## At a glance

| | |
| --- | --- |
| **What it shows** | Setting up, securing, testing and troubleshooting a Windows and Linux environment |
| **Skills** | Active Directory, Group Policy, DNS, Azure networking, PowerShell, Linux |
| **Result** | One set of user accounts controls access to both Windows and Linux |

## How it fits together

```mermaid
flowchart LR
    Me[My PC] -->|RDP and SSH, my IP only| Net
    subgraph Net[Azure virtual network]
        DC[DC01<br/>Windows Server 2025<br/>Active Directory and DNS]
        LX[linux01<br/>Ubuntu 24.04]
        LX -->|Checks logins with| DC
    end
```

## What I built

- **Domain:** a new Active Directory domain (`corp.omarlab.internal`), set up with PowerShell
- **Users and groups:** separate areas for staff, students and servers, with test users created by a script
- **Security policies:** three Group Policy Objects (GPOs)

  | Policy | Applies to | What it does |
  | --- | --- | --- |
  | Password and Lockout | Everyone | 12-character minimum, locks after 5 wrong attempts |
  | Staff Drive Map | Staff | Connects the shared S: drive |
  | Student Restrictions | Students | Blocks Control Panel, Run and Command Prompt |

- **Linux login:** joined Ubuntu to the domain, so only the Linux admins group can log in and use `sudo`

## How I tested it

| Test | Expected | Result |
| --- | --- | --- |
| Policies for a student | Restrictions, no staff drive | Pass |
| Policies for a staff member | Staff drive, no restrictions | Pass |
| Linux admin logs in to Linux | Allowed, with `sudo` | Pass |
| Student logs in to Linux | Refused | Pass |

**The allowed user gets in and the student is refused:**

![A Linux admin logs in and a student is refused](screenshots/13-ad-login-on-linux.png)

**The student policy, checked before going live:**

![Group Policy Modeling result for a student](screenshots/09-gpo-modeling-chloe.png)

## Problems I solved

**A student restriction was missing.** Testing showed only two of the three settings. The Command Prompt block had never been added, so I set it with PowerShell and retested.

**My password policy was in the wrong order.** It sat below the default policy, so I moved it to the top and confirmed the new settings with `net accounts`.

## Technical details

| Item | Value |
| --- | --- |
| DC01 | Windows Server 2025 Datacenter Azure Edition, Standard B2as v2, static IP 172.16.1.4 |
| linux01 | Ubuntu Server 24.04 LTS, joined with realmd and SSSD |
| Network | One VNet with a separate servers subnet (172.16.1.0/24) |
| Access | RDP and SSH limited to my IP by network security group rules |

## Find your way around

- [`docs/ad-notes.md`](docs/ad-notes.md): what each policy does and why it's linked where it is
- [`docs/gpo-report.html`](docs/gpo-report.html): full export of every policy (download it to view)
- [`screenshots/`](screenshots): evidence for each step

All users and passwords in this lab were made up for testing.
