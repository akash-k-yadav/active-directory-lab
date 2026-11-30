# Ticket #4

## Summary
Disabled the account of a leaving employee (Arjun Nair), removed him from his groups and moved the account to the Disabled Users OU. (Spiceworks ticket #13: "Employee leaving - disable account (Arjun Nair)")

### Ticket in Spiceworks

![Ticket in Spiceworks](/Images/T4-01_Ticket_Image.png)

Vikram Malhotra (IT Manager) asked IT to disable the account of Arjun Nair from his team, as today is his last working day.

Details given in the ticket:
- Name: Arjun Nair
- Employee ID: KT-1004
- Job title: Helpdesk Technician
- Desk extension: 1004
- Priority: Medium

Steps taken in the ticket:
- Assigned the ticket to myself and set the category to `Other`
- Created three tasks:
    - `Disable the account for Arjun Nair`
    - `Remove the user from groups`
    - `Move the user to the Disabled Users OU`

### Checking the user details in Active Directory (ADUC)

![Checking user details](/Images/T4-02_Checking_User_detail.png)

- Opened Active Directory Users and Computers (ADUC) and went to `KernelTech > IT > Users`
- Double-clicked `Arjun Nair` and compared the account with the ticket:
    - **General tab:** description `Helpdesk Technician` and telephone number `1004` match the ticket
    - **Attribute Editor tab:** `employeeID` is `KT-1004`, which matches the ticket. The `manager` attribute is Vikram Malhotra, so the requester is really his manager.
- Everything matched, so I went ahead with the request

### Disabling the account

![Disabling the account](/Images/T4-03_Disabling_User_Account.png)

- Right-clicked `Arjun Nair` and chose `Disable Account`
- Windows showed "Object Arjun Nair has been disabled", clicked **OK**
- His last working day is today, so I disabled it right away
- The account is only disabled, not deleted, so it can be restored later if needed

### Removing the user from groups

![Removing groups](/Images/T4-04_Removing_GRP_Permission.png)

- Opened `Properties` and went to the `Member Of` tab. He was a member of `Domain Users`, `GG_IT` and `GG_IT_HELPDESK`
- Selected `GG_IT`, clicked `Remove` and confirmed with **Yes**
- Did the same for `GG_IT_HELPDESK`
- `Domain Users` is his primary group, so I left it as it is

![Group membership after removal](/Images/T4-05_Grp_Membership.png)

- Checked the `Member Of` tab again, only `Domain Users` is left

### Moving the account to the Disabled Users OU

![Moving to the Disabled Users OU](/Images/T4-06_Moving_To_Disabled_OU.png)

- Right-clicked `Arjun Nair` and chose `Move...`
- Selected `Disabled Users` and clicked **OK**
- Opened the `Disabled Users` OU and confirmed the account is there

### Closing the ticket

- Marked all three tasks as done (3 of 3)
- Logged the time spent (15m)
- Wrote the closing note to Vikram: the account is disabled, his access is removed, the account is not deleted so it can be restored, and asked if he needs his files or any other access handled
- Clicked `Send and close ticket`

![Closing the ticket](/Images/T4-07_Closing_Ticket.png)

**Result:** Arjun Nair's account is disabled, removed from his groups and moved to the Disabled Users OU.