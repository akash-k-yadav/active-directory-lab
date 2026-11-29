# Ticket #2

## Summary
Reset the password for the user account `karan.bhatia` after verifying the requester's identity, and set the password to be changed at next sign-in. (Spiceworks ticket #10: "Forgot password - unable to sign in")

Password resets are a common social engineering target, so identity must be confirmed before anything is changed.

### Ticket in Spiceworks

![Ticket](/Images/T2-01_Ticket_image.png)

Karan Bhatia (HR) forgot the password for the account `karan.bhatia` and asked IT to reset it.

Details given in the ticket:
- Name: Karan Bhatia
- Employee ID: KT-2003
- Department: HR
- Desk extension: 2003
- Priority: Medium

Steps taken in the ticket:
- Assigned the ticket to myself and set the category to `Other`
- Created two tasks:
    - `Verify the identity of the user`
    - `If verified correctly, reset the password`

### Replying to the user

![Reply to user](/Images/T2-02_Reply_to_user.png)

The employee ID, extension and department in the ticket could be copied by anyone, so asking for them again would prove nothing. Instead, I replied that I would call the user back on the desk extension stored in Active Directory.


### Checking the user's details in Active Directory (ADUC)

![Checking User Details](/Images/T2-03_Checking_Details.png)

- Opened Active Directory Users and Computers (ADUC) and went to the department OU: `KernelTech > HR > Users`
- Double-clicked `Karan Bhatia` and compared the account with the ticket:
    - **General tab:** the email `karan.bhatia.kerneltech@gmail.com` matches the sender's address, and the telephone number `2003` matches the extension in the ticket
    - **Attribute Editor tab:** `employeeID` is `KT-2003`, which matches the ticket (visible because `View > Advanced Features` is enabled)
    - **Organization tab:** job title `HR Executive`, department `HR`, manager `Priya Sharma`. I noted the manager in case I need their approval.

### Verifying identity by phone call

- Called the user on the desk extension stored in AD (`2003`), not on a number given in the email
- Asked for details that are not in the ticket: the manager's name, the job title and the employee ID said out loud
- All details matched the records in AD, so the identity was verified and the first task was marked as done
- Never asked for the current or old password

> **Lab note:** The phone call is simulated in this lab. In a real environment the call is required, because details in a ticket or email can be copied by anyone. If the user can't be reached, or the answers don't match, don't reset the password. Ask the manager (`Priya Sharma`) to confirm the request, and record that in the ticket.

### Resetting the password

![Resetting the password](/Images/T2-04_Reset_Password.png)

- Right-clicked `Karan Bhatia` and chose `Reset Password...`
- Entered a temporary password and ticked `User must change password at next logon`, so the user chooses their own password at next sign-in
- The dialog showed `Account Lockout Status on this Domain Controller: Unlocked`, so there was no need to unlock the account
- Clicked **OK**

In a real environment the temporary password is given on the same verified phone call. It is never written in the ticket or sent by email.

### Closing the ticket

- Wrote the closing note
- Marked both tasks as done (2 of 2)
- Logged the time spent
- Clicked `Send and close ticket`

![Closing the Ticket](/Images/T2-05_Closing_note.png)

> The closing note describes the real-world process (identity verified by phone, temporary password given by phone). In this lab those steps were simulated.

### Verification (lab only)

> This step is only to prove the account works in the lab. It is not part of the real ticket workflow.

- Tried to sign in on `WKSTN-002` as `karan.bhatia` with the temporary password
- Windows showed "The user's password must be changed before signing in", which confirms the reset worked and the forced password change is active
- Stopped at the new-password screen (Cancel), so the temporary password stays unchanged

![Login on WKSTN-002](/Images/T2-06_verification.png)

**Result:** The password was reset after identity verification, and the account must change its password at next sign-in.