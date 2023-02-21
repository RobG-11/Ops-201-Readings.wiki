## **Ops 201 Class 11 - Data Restoration, Startup Repair, and Secure Disposal**

### **[SSD Data Recovery Best Practices]** (https://www.n-able.com/blog/ssd-data-recovery-best-practices)
### **[How to Erase a Hard Drive Using DBAN]** (https://www.lifewire.com/how-to-erase-a-hard-drive-using-dban-2619148)

### **Why topic matters**

- We will likely encounter many situations in our future professions that require us to use tools to recover or erase hard drives.

### **Reading Notes**

## SSD Data Recovery Best Practices

- **SSD failing?** - SSD failures are difficult to detect, no audible signals, most common indicators below
    - **Bad blocks** - flawed memory, obstructs data storage & retrieval functions
        - **Symptoms** - difficulty saving, reading & moving files, apps lag or crash, repair file system prompts, performance decrease
    - **File system repair** - physical defect software shows no damage, possible issue with connector port
        - Back up files, repair system (MacOS - Disk Utility, Linux - fsck utility)
    - **Crashing** - if computer crashes on boot up then works fine after several reboots SSD may be failing
        - Run software to assess drive performance, clear data on partition & reinstall OS
    - **Read-only mode** - SSD only functions in read-only mode, most likely corrupted
- **Fix failed SSD** - depends on source of issue, some recovery options listed below
    - **Formatting drive and redownloading operating system**
    - **Power cycling SSD** - if corrupted by power failure
        - Unplug SATA data cable, leave powered for 30 min, power off 30 sec, power on 30 min, power of 30 sec, data cable in power on
    - **Idling in boot menu** - similar to power cycling, each time powered on 30 min computer left on BIOS screen
    - **Updating SSD firmware** - bad firmware affects drives ability to access or modify data
        - Run firmware update or reinstall firmware
    - **Updating driver** - windows Device Manager -> Disk Drives -> Right click SSD to update driver
- **TRIM** - Advanced Technology Attachment (ATA) command, provides OS which data blocks to clear
    - Increases performance and service life of SSD but complicates data recovery if corrupted
    - Erases data completely, data gone before block overwritten by new file
    - SSDs with TRIM enabled may lose data forever if they fail
- **Failed SSD data recovery** - data recovery programs scan SSDs for deleted files & enable restoration of partition & files
- **SSD protection best practices** - take precautions
    - **SSD Health Monitoring Software** - track OS performance metrics
    - **SMART** - Self-Monitoring Analysis & Reporting Technology (many SSDs include)
    - **Backup Strategy** - Backup regularly, keep backups somewhere secure

## How to Erase a Hard Drive Using DBAN

- **Download DBAN** -> Save ISO -> Burn to USB -> Restart and boot into USB -> Choose DBAN option
    - Keyboard only input, function keys used
- **DBAN Menu Options**
    - **F2 & F4** - info only, used for RAID system setup
    - **F3** - erase every hard drive plugged in (autonuke)
    - **ENTER** - open interactive mode, choose drives, how many overwrites, specific options
- **Immediately start DBAN with Quick Command** - F3 from DBAN menu opens **Quick Commands** screen, **AFFECTS ALL DRIVES!**
    - Different methods and patterns can be used to erase files
- **DBAN Commands and Data Sanitization Method**
    - **dod** - DoD 5220.22-M
    - **dodshort (autonuke)** -  Same as dod except only 3 passes are run instead of 7 (recommended)
    - **ops2** - RCMP TSSIT OPS-II
    - **gutmann** - Gutmann (up to 35 times)
    - **prng** - Random Data
    - **quick** - Write Zero only once
- **DBAN choose drives to wipe**
    - **P** - opens pseudo Random Number Generator (Mersenne Twister & ISAAC)
    - **M** - wipe method
    - **V** - how often DBAN should verify drive wiped after erased
    - **R** - rounds, how many times drive should be wiped

### **Things I want to know more about** - 

- What other hard drive erasing utilities are common and what does the DoD currently use?
- What are the most common SSD Health monitoring applications?