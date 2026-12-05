# Ticket #6

## Summary

Created a new GPO called `Account Lockout Policy`, linked it to the domain and moved it above the Default Domain Policy, so accounts lock after 5 wrong password attempts and stay locked until IT unlocks them. (Spiceworks ticket #15: "Set an account lockout policy")

### Ticket in Spiceworks

![Ticket in Spiceworks](/Images/T6-01_Ticket_Image.PNG)

Vikram Malhotra (IT Manager) asked for an account lockout policy for all users in the company. An account should lock after 5 wrong password attempts and stay locked until someone from IT unlocks it.

Details given in the ticket:
- Name: Vikram Malhotra
- Organization: Kernel Technologies
- Priority: Medium

Steps taken in the ticket:
- Assigned the ticket to myself and set the category to `Other`
- Created four tasks:
    - `Check the current account lockout settings`
    - `Create a new GPO with the lockout settings`
    - `Link the GPO to the domain and move it to link order 1`
    - `Check that the policy applies`

### Checking the current lockout settings

![Default Domain Policy settings](/Images/T6-02_Default_Domain_Policy.PNG)

- Opened `Group Policy Management` and clicked `Default Domain Policy`, which is already linked to the domain
- Opened the `Settings` tab and scrolled down to `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy`
- The `Account lockout threshold` is `0 invalid logon attempts`, which means accounts never lock, no matter how many wrong passwords are entered

### Creating the new GPO

![Creating the new GPO](/Images/T6-03_GPO_Creation.PNG)

- In `Group Policy Management`, right-clicked `Group Policy Objects` and chose `New`
- Typed the name `Account Lockout Policy`, left `Source Starter GPO` as `(none)` and clicked **OK**

### Editing the lockout settings

![Opening the GPO editor](/Images/T6-04_GPO_EDIT.PNG)

- Right-clicked the new `Account Lockout Policy` GPO and chose `Edit`
- Opened `Computer Configuration > Policies > Windows Settings > Security Settings > Account Policies > Account Lockout Policy`
- All three settings were `Not Defined`, because the GPO is new

![Setting the lockout values](/Images/T6-05_GPO_Edit_2.PNG)

- Opened `Account lockout duration > Properties`
    - Ticked `Define this policy setting` and set it to `0` (`Account is locked out until administrator unlocks it`)
    - Clicked **Apply** and **OK**
- Windows showed a `Suggested Value Changes` box with a threshold of `5 invalid logon attempts` and a reset counter of `30 minutes`. Clicked **OK**
- The suggested threshold of `5` matches the request, so I kept it
- Opened `Reset account lockout counter after > Properties`, changed `30` to `15` minutes, then clicked **Apply** and **OK**

![Final lockout settings](/Images/T6-06_GPO_view.PNG)

- Final settings in the GPO:
    - `Account lockout duration`: `0`
    - `Account lockout threshold`: `5 invalid logon attempts`
    - `Reset account lockout counter after`: `15 minutes`
- What the three settings mean:
    - `Account lockout threshold` is how many wrong password attempts are allowed before the account locks
    - `Account lockout duration` is how long the account stays locked. `0` means until an administrator unlocks it
    - `Reset account lockout counter after` is how long wrong attempts are counted. If there are no more mistakes for that time, the count starts again from zero

### Linking the GPO to the domain

![Linking the GPO to the domain](/Images/T6-07_GPO_Linking.PNG)

- The request is for all users in the company, and account lockout settings only apply to domain users when the GPO is linked at the domain level
- Dragged `Account Lockout Policy` onto `kerneltech.internal` and clicked **OK** on the question `Do you want to link the GPOs that you have selected to this domain?`

### Setting the link order

![Changing the link order](/Images/T6-08_GPO_Precedence.PNG)

- Clicked `kerneltech.internal` in `Group Policy Management` and opened the `Linked Group Policy Objects` tab
- `Default Domain Policy` had link order `1` and `Account Lockout Policy` had link order `2`
- When two GPOs set the same setting, the one with the lower link order number wins. The `Default Domain Policy` sets the threshold to `0`, so it would have overridden the new policy
- Selected `Account Lockout Policy` and clicked the double up arrow (move to top)
- `Account Lockout Policy` is now link order `1` and `Default Domain Policy` is `2`. The `Default Domain Policy` itself was not changed

### Updating group policy

![Running gpupdate](/Images/T6-09_GPO_Update_PS.PNG)

- Opened `PowerShell` on `DC-01` and ran `gpupdate /force` to apply the policy straight away
- Both `Computer Policy update has completed successfully` and `User Policy update has completed successfully` appeared

### Verification

![Locked out sign-in screen](/Images/T6-10_GP_Verification.PNG)

- On `WKSTN-002`, intentionally entered a wrong password for my regular domain account `akash.yadav@kerneltech.internal` (not an admin account)
- After the 5th wrong attempt, the sign-in screen showed `The referenced account is currently locked out and may not be logged on to`, which confirms the policy works

### Closing the ticket

![Closing the ticket](/Images/T6-11_Closing_Ticket.png)

- Marked all four tasks as done (4 of 4)
- Logged the time spent (30m)
- Wrote the closing note: the lockout policy is set up for all users, what the three settings mean for the company, and an invitation to reply if there is any problem
- Clicked `Send and close ticket`

> Result: The `Account Lockout Policy` GPO is linked to `kerneltech.internal` at link order 1. Accounts now lock after 5 wrong password attempts and stay locked until IT unlocks them, and this was tested on `WKSTN-002`.

**What I learned:** When two GPOs set the same setting, the one with the lower link order number wins, so a new GPO has to be moved above the `Default Domain Policy`. Account lockout settings only apply to domain users when the GPO is linked at the domain level.