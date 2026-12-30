# Project 03 - Shared Folder & Permissions

## Summary
Created a shared folder on Windows 11 and configured permissions so users can view files but cannot delete them.

## Steps Taken:
1. Created folder C:\Finance-Shared
2. Created sample files inside the folder 
3. Right-clicked folder > Properties > Sharing > Advanced Sharing
4. Shared folder as Finance-Shared
5. Set Share Permissions: Everyone = Read
6. Verified network path: \\TSHIAMO\Finance-Shared
7. Tested access from Network - files open in read-only

## Permissions Configured:
- Share Permissions: Everyone = Read
- Result: Users can open / view files, but cannot modify or delete

## Skills Demonstrated:
- Windows 11 File Sharing
- Share vs NTFS Permissions
- Network path access 
- Least-privilege access control

## Evidence:

### 1. Finance-Shared Folder Created
![Finance Shared Folder](finance-shared-folder.png)

### 2. Share Permissions - Owner
![Share Permissions](share-permissions.png)

### 3. Folder Is Shared
![Folder Is Shared](folder-shared.png)

### 4. Tested Access via Run - \\TSHIAMO\Finance-Shared
![Run Open Shared Folder](run-open-shared-folder.png)
