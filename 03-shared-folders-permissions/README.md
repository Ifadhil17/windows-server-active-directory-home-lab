# Shared Folders and Permissions

## Objective
Create shared folders on Windows Server and configure permissions to control access for different domain users.

## Lab Environment
- Windows Server 2022
- Windows 11 client
- Active Directory domain: `company.local`
- Shared folder: `CompanyShared`

## Tasks Completed
- Created `HR` and `IT` folders inside `C:\CompanyShared`.
- Shared the parent folder over the network.
- Configured NTFS permissions for the HR and IT folders.
- Granted `james.smith` Modify permission to the HR folder.
- Added the `IT Support` group to the IT folder with Modify permission.
- Tested access from the Windows 11 client.

## Testing Results
- `james.smith` could create files in the HR folder.
- `james.smith` could not access the IT folder.
- `sarah.johnson`, a member of IT Support, could access the IT folder and create a test file.

## Skills Demonstrated
- Creating network shares
- Configuring share permissions
- Managing NTFS permissions
- Applying group-based access
- Testing user access
- Troubleshooting folder permissions

## Outcome
Successfully created a network share and applied folder permissions so that access depended on the user's account and group membership.
