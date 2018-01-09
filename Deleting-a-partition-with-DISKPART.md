## Warning!
This guide will show you how to delete a partition using the Windows diskpart program. USE EXTREME CAUTION as selecting the wrong partition or drive may cause you to accidentally break or delete your Windows installation.

Use this guide to delete partitions that are causing problems with resizing installation partitions on a `C:` drive.

### 1. Open CMD.exe as Administrator
Enter `cmd.exe` in the Start Menu. Right click the icon and select `Run as Administrator...`

### 2. Run diskpart and select a working disk
Run diskpart.exe by typing `diskpart` in the command window. You should see your prompt change to reflect below.
```
DISKPART>
```
You need to tell diskpart what disk to interact with. First we see what disks are installed in the system.
```
DISKPART> LIST DISK
```
To be continued... soon...
