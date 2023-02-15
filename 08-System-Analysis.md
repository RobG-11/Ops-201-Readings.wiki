## **Ops 201 Class 08 - Reading - System Log Analysis, Registry, Control Panel**

### **[Windows Registry Demystified: What You Can Do With It]** https://www.howtogeek.com/370022/windows-registry-demystified-what-you-can-do-with-it/)
### **[What is Event Viewer and How to Use it in Windows 10]** (https://www.faqforge.com/windows/windows-10/what-is-event-viewer-and-how-to-use-it-in-windows-10/)

### **Why topics matters as it relates to module**

- This topic covers editing the registry which we will no doubt be doing in one of our future labs and can be essential in ensuring the OS or applications function correctly.

### **Reading Notes**

- **Windows Registry** - Windows database used to store configuration settings for applications and the OS
    - Editable using modications often called "registry hacks"
    - Collection of databases that include global registry settings applicable to all users, and user-specific settings
- **Registry Settings Storage** - Windows 7 & 10 global registry settings are stored in C:\Windows\System32\Config\
    - Individual user accounts have their own **NTUSER.dat** containing user-keys stored in C:\Windows\Users\Name
    - Settings are auto-loaded into memory on startup and agains when applications are launched
    - If you change the settings of an application in many instances the registry will be changed as well
    - When you sign out are shutdown registry settings (registry state) are saved to the hard drive
- **Registry Contents** - contains "keys" and "values" for those keys (numbers, text, data)
    - **Hives** - groups of keys
- **Edit Registry?** - accomplished using the Windows Registry Editor (regedit to pull up GUI)
    - "Registry Hacks" can be found online that can help with editing syntax
    - Some registry settings are available in **Group Policy** on Windows Pro
    - BE CAREFUL when editing the registry, can have dire consequences if done incorrectly, BACK IT UP!
- **regedit** - Windows interface to edit registry settings, type 'regedit' to launch
    - Navigate to the key you wish to edit, double click value, edit and click ok
    - To create new key right click in right pane and select type of value and name it
    - **.reg files** - can be downloaded and ran to auto-update registry

### **Things I want to know more about**

- How do malicious actors take advantage of regedit?
- What hives in Windows registry are most critical to the OS or are likely to support an organizations critical data?