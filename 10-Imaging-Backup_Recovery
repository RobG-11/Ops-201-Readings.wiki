## **Ops 201 Class 10 - Reading - Imaging, Backup, and Recovery**

### **[How to: Get started with Veeam Backup Free Edition]** (https://www.veeam.com/blog/how-to-get-started-with-veeam-backup-free-edition.html)

### **Why topic matters**

- Imaging, backup, and recovery are essential steps we will be required to take to maintain data throughout our careers in IT.

### **Reading Notes**

- **Veeam Backup Free Edition** - free tool used to backup virtual machines, new version (v7) recently released, 12 powerful features
    - VeeamZIP Backup, Veeam Explorer for Exchange, Veeam Explorer for Storage Snapshots, Veeam Explorer for SharePoint
    - Quick Migration for VMware, File Copy Job, VM Copy Job, FastSCP Editor, Native tape support
    - File level recovery from backup, Whole VM recovery from backup, VM file recovery from backup (VMX, VHD, VMDK, etc.)
- **VeeamZIP** - easy to use, only requires VM you want to backup and where, very efficient & fast
    - Backup will be **deduplicated** and compressed, saves approximately half the storage space of a VM
    - Used to update & archive VMs or copy VMs to a remote host
    - **Data Recovery Scenarios**
        - **Restoring VM files** - restores VMs directly from backups without extracting VM from backup
        - **Restoring an entire VM** - restore entire VM to same new location
        - **Restoring VM disks (VMware)** - if corrupted, restore affected VM disk and connect to original or recovered VM
        - **Restoring guest OS files** - restore guest OS files for Windows FAT & NTFS, and ReFS (Windows Server 2012)
        - **Restoring individual Microsoft Exchange and SharePoint items** - restore Exchange and SharePoint items from one agentless backup
    - **Quick Migration (VMware)** - used for live migration of VMs between hosts or datastores, performs well in slow or high latency connections
        - Does not require clusters, shared storage, or advanced functionality
    - **Additional v7 Features**
        - **Native tape support** - tapes are still used, portable & cheap in comparision with long-Term storage
            - Store data on standalone tape drives & libraries (physical or virtual)
            - Can be used as replacement for NTBackup, restore files from NTBackup archives
        - **Advanced support for VMware vCloud Director (vCD)** - enhanced backup and recovery support, metadata & attributes backed up
            - vCD infrastructure can be navigated in the management tree of the console
        - **Veeam Explorer for Microsoft SharePoint** - search & recover items, send stored items as attachments, doesn't require installation of agents
            - Recovers items without pulling entire VM image into storage, saves significant storage space
        - **Veeam Explorer for Microsoft Exchange** -  restore items from backups of Microsoft Exchange VMs
            - Also recovers items without pulling entire VM image into storage
        - **Parallel processing of virtual disks within VMs** - supports multiple VMs simultaneously
            - Improves performance, reduces snapshot time & merge time after backup completes, reduces storage device workload
        - **Ignoring empty blocks** - excludes empty blocks from being backed up
        - **Hardware-accelerated compression** - analyzes CPU resources on back up server enabling “smarter” compression algorithm using SSE extensions
            - Reduces workload on server proxies to 10% of previous default compression level

### **Things I want to know more about**

- Who are the direct competitor's of Veeam, open source & commercial?
- Who specifically (industry?) is still using native tape support and why?