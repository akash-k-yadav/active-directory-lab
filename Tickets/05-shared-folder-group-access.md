# Ticket #5

## Summary

Created a shared folder `Sales_Quotes` on DC-01 for the Sales department. Sanjay Bhatia (Sales Manager) can create and edit files, and the rest of the Sales team can only read them. Access is given through groups, and the share and NTFS permissions were checked in Effective Access. (Spiceworks ticket #14: "New shared folder for Sales quotations")

### Ticket in Spiceworks

![Ticket in Spiceworks](/Images/T5-01_Ticket_image.png)

Sanjay Bhatia (Sales Manager) asked for a shared folder for customer quotation documents. He should be able to create and edit files in it, the rest of the Sales team should only be able to read them, and nobody outside Sales should be able to see the folder.

Details given in the ticket:
- Name: Sanjay Bhatia
- Department: Sales
- Priority: Medium

Steps taken in the ticket:
- Assigned the ticket to myself and set the category to `Other`
- Created four tasks:
    - `Create GG_SALES_Managers and add Sanjay Bhatia`
    - `Create DL_SALES_QUOTES_READ and DL_SALES_QUOTES_MODIFY and add the global groups`
    - `Create and share the Sales_Quotes folder on DC-01`
    - `Set share and NTFS permissions and check them in Effective Access`

### Planning the access

- Permissions are given to groups, not to individual users
- `GG_SALES` already contains all the Sales users, so it is used for the read access
- Sanjay is the only user who needs more than read access, so he gets his own global group
- The plan:
    - `GG_SALES` is a member of `DL_SALES_QUOTES_READ`, which gets `Read`
    - `GG_SALES_Managers` (Sanjay) is a member of `DL_SALES_QUOTES_MODIFY`, which gets `Modify`
- Sanjay is also a member of `GG_SALES`, so he gets both. Allow permissions from different groups add up, so his access ends up as `Modify`

### Creating the global group for Sales managers

![Creating the global group](/Images/T5-02_Creating_Global_Grp_Sales_Manager.png)

- Selected the OU `Groups > Department Groups`
- Right-clicked and chose `New > Group`
    - Group name: `GG_SALES_Managers`
    - Group scope: `Global`
    - Group type: `Security`
    - Clicked **OK**

### Adding Sanjay Bhatia to the group

![Adding Sanjay to the group](/Images/T5-03_Adding_USER_TO_GG.png)

- Opened the properties of `GG_SALES_Managers`
    - On the `General` tab, wrote the description `Contains Sales Managers`
    - On the `Members` tab, clicked `Add`, typed `Sanjay Bhatia`, clicked `Check Names`, then **OK**

### Creating the domain local group for read access

![Creating DL_SALES_QUOTES_READ](/Images/T5-04_Creating_DL_READ.png)

- Selected the OU `Groups > Resource Groups`
- Right-clicked and chose `New > Group`
    - Group name: `DL_SALES_QUOTES_READ`
    - Group scope: `Domain local`
    - Group type: `Security`

![Adding GG_SALES to the read group](/Images/T5-05_Adding_GG_SALES_TO_DL.png)

- Opened the properties of `DL_SALES_QUOTES_READ`
    - On the `General` tab, wrote the description `Read access to the Sales_Quotes folder`
    - On the `Members` tab, clicked `Add`, typed `GG_SALES`, clicked `Check Names`, then **OK**

### Creating the domain local group for modify access

![Creating DL_SALES_QUOTES_MODIFY](/Images/T5-06_Creating_DL_MODIFY.png)

- Selected the same OU, `Groups > Resource Groups`
- Right-clicked and chose `New > Group`
    - Group name: `DL_SALES_QUOTES_MODIFY`
    - Group scope: `Domain local`
    - Group type: `Security`

![Adding GG_SALES_Managers to the modify group](/Images/T5-07_Adding_SALES_Manager_TO_DL.png)

- Opened the properties of `DL_SALES_QUOTES_MODIFY`
    - On the `General` tab, wrote the description `Modify access to the Sales_Quotes folder`
    - On the `Members` tab, clicked `Add`, typed `GG_SALES_Managers`, clicked `Check Names`, then **OK**

### Sharing the folder

![Sharing the folder and adding the groups](/Images/T5-08_Making_Folder_Shareable_And_Adding_group.png)

- Created the folder `Sales_Quotes` on `DC-01` (`C:\Sales_Quotes`)
- Right-clicked the folder and opened `Properties > Sharing > Advanced Sharing`
- Ticked `Share this folder` (share name: `Sales_Quotes`) and clicked `Permissions`
- Removed the default `Everyone` entry, so only the two groups can use the share
- Clicked `Add`, typed `DL_SALES_QUOTES_MODIFY` and `DL_SALES_QUOTES_READ`, clicked `Check Names`, then **OK**

### Setting the share permissions

![Share permissions](/Images/T5-09_Adding_Share_Permission.png)

- `DL_SALES_QUOTES_MODIFY`: Allow `Change` and `Read`
- `DL_SALES_QUOTES_READ`: Allow `Read` only
- Clicked **Apply**, then **OK**
- Share permissions only set the maximum access over the network. The NTFS permissions are set next, and the stricter of the two applies

### Setting the NTFS permissions

![Opening the Security tab](/Images/T5-10_Adding_NTFS_Permission_1.png)

- Opened `Properties > Security > Edit > Add`
- Typed `DL_SALES_QUOTES_MODIFY` and `DL_SALES_QUOTES_READ`, clicked `Check Names`, then **OK**

![Setting the NTFS permissions](/Images/T5-11_Adding_NTFS_Permission_2.png)

- `DL_SALES_QUOTES_READ`: Allow `List folder contents` and `Read`
- `DL_SALES_QUOTES_MODIFY`: Allow `Modify`
- Clicked **Apply**, then **OK**
- The folder is in `C:\`, so it inherited the `Users` group from the drive. Disabled inheritance with `Security > Advanced > Disable inheritance` (chose `Convert inherited permissions into explicit permissions on this object`) and removed `Users`
- Opened `Security > Advanced` to check the entries:
    - `DL_SALES_QUOTES_READ`: `List folder contents` (this folder and subfolders) and `Read` (this folder, subfolders and files)
    - `DL_SALES_QUOTES_MODIFY`: `Modify` (this folder, subfolders and files)

### Verification

- Opened `Properties > Security > Advanced > Effective Access`, selected a user and clicked **View effective access**

![Effective Access for Sanjay Bhatia](/Images/T5-12_Effective_Access_Sanjay_bhatia.png)

- `Sanjay Bhatia` (Sales Manager):
    - Allowed: create files and folders, write attributes, delete, read
    - Blocked: Full control, delete subfolders and files, change permissions, take ownership
    - This matches `Modify`

![Effective Access for Meera Joshi](/Images/T5-13_Effective_Access_Meera_joshi.png)

- `Meera Joshi` (Sales team member):
    - Allowed: list folder, read data, read attributes, read permissions
    - Blocked: create files and folders, write, delete, change permissions, take ownership
    - This matches `Read`
- The `Access limited by` column shows whether the share, the NTFS permissions, or both stop a permission

### Closing the ticket

![Closing the ticket](/Images/T5-14_Closing_the_ticket.png)

- Marked all four tasks as done (4 of 4)
- Logged the time spent (1h)
- Wrote the closing note: the folder is ready at `\\DC-01\Sales_Quotes`, what Sanjay and the rest of Sales can do, and an invitation to reply if there is any problem
- Clicked `Send and close ticket`

**Result:** `Sales_Quotes` is shared as `\\DC-01\Sales_Quotes`. Sanjay Bhatia can create and edit files through `DL_SALES_QUOTES_MODIFY`, and the other Sales team members can only read them through `DL_SALES_QUOTES_READ`.

**What I learned:** Allow permissions from different groups add up, and the share and NTFS permissions are both checked, so the stricter one decides the final access. The `Access limited by` column in Effective Access shows which one is blocking.