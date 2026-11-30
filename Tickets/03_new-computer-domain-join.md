# Ticket #3

## Summary
Set up a new workstation for the Sales department, joined it to the domain, moved its computer object into the Sales Computers OU, and confirmed a domain sign-in. (Spiceworks ticket #11: "New computer Setup")

### Ticket in Spiceworks

![Ticket in Spiceworks](/Images/T3-01_Ticket_Image.png)

Sanjay Bhatia (Sales Manager) asked for a new computer for the Sales department, joined to the company domain, so the team can sign in with their normal work accounts.

Details given in the ticket:
- Name: Sanjay Bhatia
- Department: Sales
- Desk extension: 3001
- Priority: Medium

Steps taken in the ticket:
- Assigned the ticket to myself and set the category to `Hardware`
- Created two tasks:
    - `Set up the workstation and join it to the domain`
    - `Move the computer object to KernelTech/Sales/Computers`

### Checking the network configuration

- Signed in to the new computer with the local account and ran `ipconfig`

![Network configuration](/Images/T3-02_IP_Address.png)

- IPv4 address: `172.18.0.22`, which falls within the scope configured on our DHCP server
- Default gateway: `172.18.0.10`, which is our domain controller (DC-01)
- The IP settings look correct for our network

### Joining the domain

- Opened `Settings > System > About > Rename this PC (advanced)`

![Opening the rename option](/Images/T3-03_Renaming_PC.png)

- On the `Computer Name` tab, the computer still had its default name (`DESKTOP-74K8FNP`)
- Clicked `Change`, entered `WKSTN-003` as the computer name, selected `Domain` and entered `kerneltech.internal`, then clicked **OK**
- Windows asked for credentials, so I entered my regular domain account (`akash.yadav`, not a Domain Admin account)
- The message "Welcome to the kerneltech.internal domain" confirmed the join, and Windows asked for a restart

![Joining the domain](/Images/T3-04_Domain_joining.png)

### Moving the computer to the correct OU

- Joining the domain created the computer object in the default `Computers` container, so it needs to be moved to the Sales OU

![Computer in the default container](/Images/T3-05_Default_Location_Workstation.png)

- Right-clicked `WKSTN-003`, chose `Move...` and selected `KernelTech > Sales > Computers`
- Opened `KernelTech > Sales > Computers` and confirmed the object is there

![Moving the computer to the Sales OU](/Images/T3-06_Moving_to_OU.png)

### Verification

- After restarting the computer, signed in with my regular domain account `akash.yadav` (not a Domain Admin account). The sign-in screen showed `Sign in to: KERNELTECH`, and the sign-in succeeded
- Opened `Settings > System > About`:
    - Device name: `WKSTN-003`
    - Full device name: `WKSTN-003.kerneltech.internal`, which shows the computer is part of the domain

![Verification on WKSTN-003](/Images/T3-07_Verification.png)

### Closing the ticket

- Marked both tasks as done (2 of 2)
- Logged the time spent (1h 30m)
- Wrote the closing note: the computer is set up and tested, with a question about where to deliver it and an invitation to reply if anything is wrong
- Clicked `Send and close ticket`

![Closing the ticket](/Images/T3-08_closing_ticket.png)

**Result:** `WKSTN-003` is joined to `kerneltech.internal`, sits in the Sales Computers OU, and a domain sign-in works.