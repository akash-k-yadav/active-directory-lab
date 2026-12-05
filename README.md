# Active Directory Administration and Ticketing

Hands-on practice of Active Directory administration and ticket handling in a home lab, using simulated support tickets.

## About

Fictional employees submit tickets in Spiceworks, and I work each one the way an IT support person would: ask questions if the request is unclear, make the change in Active Directory, check that it worked, and close the ticket. Tickets cover everyday tasks such as accounts, groups, permissions, lockouts, and domain joins. Each one is written up in this repo.

All changes are made through the GUI (Active Directory Users and Computers and other Windows Server tools).

The users and requests are fictional and I write the tickets myself, so steps like phoning a manager to confirm someone's identity are scripted.

## Home lab at a glance

Built in VirtualBox. Domain: `kerneltech.internal`

| Machine | Role | OS |
|---|---|---|
| DC-01 | Domain controller (AD DS), DNS server, DHCP server, RAS/NAT | Windows Server 2022 |
| WKSTN-001 | Domain-joined client | Windows 10 |
| WKSTN-002 | Domain-joined client | Windows 11 |

## Contents

- [environment.md](environment.md): lab diagram, how the domain was built, proof it works, OU and group layout, fictional users, tools

## How Each Ticket Is Written

Every ticket in this repo follows the same structure, so it reads like a real help desk record and is easy to scan.

| Section | Purpose |
|---|---|
| **Summary** | One or two lines on what was requested and what was done |
| **Ticket in Spiceworks** | The original request as a screenshot, the key details given, and the setup steps (assignee, category, tasks) |
| **Work steps** (for example, creating the account, checking details) | The actions taken in the lab, in order, each with an annotated screenshot |
| **Closing the ticket** | The note sent to the user, with tasks marked done and time logged |
| **Verification (lab only)** | Proof that the fix works. It is only for the lab and is not part of a real ticket workflow |
| **Result** | A one-line outcome |



## Ticket Index

| # | Ticket | Spiceworks ID | Summary |
|---|---|---|---|
| 1 | [New user account](/Tickets/01_new-hire-account.md) | #9 | Created an AD account for a new HR hire, set the password to change at first sign-in, filled in the user details, and added the user to `GG_HR` for shared folder access |
| 2 | [Password Reset](/Tickets/02_password-reset-verfication.md) | #10 | Verified the requester's identity, reset the password , and forced a password change at next sign-in |
| 3 | [New computer domain join](/Tickets/03_new-computer-domain-join.md) | #11 | Set up a new workstation, joined it to the domain, moved its computer object into the Sales Computers OU, and verified a domain sign-in |
| 4 | [Disabling account](./Tickets/04_disabling-account.md) | #13 | Checked the request, disabled a leaving employee's account, removed him from his groups and moved the account to the Disabled Users OU |
| 5 | [Shared folder access](/Tickets/05-shared-folder-group-access.md) | #14 | Created a shared folder for Sales quotations, gave the Sales manager modify access and the rest of Sales read access through global and domain local groups, set the share and NTFS permissions, and checked them in Effective Access |
| 6 | [Account lockout policy](/Tickets/06_account-lockout-policy.md) | #15 | Created a new GPO that locks accounts after 5 wrong password attempts until IT unlocks them, linked it to the domain, moved it above the Default Domain Policy using link order, and tested it with a sign-in |