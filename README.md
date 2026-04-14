# File-Permissions-Lab
This repository documents an Active Directory home lab I created to learn Windows file permission concepts. These include explicit, group and inherited permissions, as well as Access-Based Enumeration.

## Task One - The 'Marketing_interns' security group can only read the 'Marketing' folder

![Marketing Permissions](images/marketing.png)

#### 1. (Left) Configured share permissions on 'Marketing' folder so that the 'Marketing' security group can Read and Change the marketing folder
- Opened ‘properties > sharing > advanced sharing > permissions’

#### 2. (Right) Configured NFTS permissions for 'Marketing_interns' security group to read only. This is more restrictive and will overwrite the share permissions for the 'Marketing_interns'
- Opened ‘Properties > security > Edit’

## Task Two - Configured the folder ‘Software’ so that the IT security groups have full control, but only IT-Admins can access the ‘Licenses’ subfolder.

![Software Permissions](images/Software-pemissions.png)

#### 1. Gave full control to IT and IT-admins security groups in share permissions for the 'Software' folder

![Remove inheritance](images/Remove-inheritance.png)

#### 2. Disabled inheritance in the Licenses sub-folder, and then removed other NFTS groups.

![License](images/License-sub-folder.png)

#### 3. Added It-Admins to the Licenses sub-folder NFTS permissions and gave full control


