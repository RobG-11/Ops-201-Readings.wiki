## **Ops 201 Class 05 - Reading - Windows Command Line Tools**

### **[What is an SMB Port?]** (https://www.upguard.com/blog/smb-port)

### **Why topics matters as it relates to module**

- This topic directly relates to the Windows Command Line tools we are expected to use to complete labs in this course 

### **Reading Notes**

- **Server Message Block (SMB) Protocol** - client-server communication protocol
    - - **Response-request Protocol** - client-server model, client makes request to server and server responds
        - Used for sharing access to files, printers, serial ports, and data on network
        - Can carry transaction protocols for authenticated inter-process communication
- **SMB Timeline**
    - **1983** - Designed by Barry Feigenbaum (IBM) to run on top of NetBIOS over TCP/IP (NBT)
        - Using IP port 139 and UDP ports 137 and 138
    - **1990** - MS merges SMB with LAN manager, adds Workgroup functionality
    - **1996** - MS renames SMB to **Common Internet File System (CIFS)**, adds more features
        - Initial attempts to use TCP port 445 connection
    - **2000** - MS had succcessfully transitioned SMB to operate on TCP port 445
- **SMB Dialects**
    - **SMB 1.0 (1984)** - IBM, had performance issues, block-level rather than streaming protocol
        - Designed for small LANs
    - **Samba (1992)** - open-source, SMB protocol and MS Active Directory for Unix systems and Linux distributions
    - **CIFS (1996)** - Windows 95, supports larger files, transport directly over TCP/IP, symbolic links & hard links
    - **NQ (1998)** - portable SMB client and server implementations developed by Visuality Systems
    - **Netsmb (2004)** - family of in-kernel SMB client and server implementations in BSD operating systems
    - **SMB 2.0 (2006)** - improved efficiency, reduces commands and sub-commands from hundreds down to only 19
    - **Tuxera SMB (2009)** - proprietary SMB implementation that runs in either kernel or user-space
    - **Likewise (2009)** - Linux/Unix, provides multiprotocol, identity-aware platform for network access to files
    - **SMB 2.1 (2010)** - client oplock leasing model enhanced caching and improved performance, MTU support
    - **SMB 3.0 (2012)** - significant improvements to availability, performance, backup, security, and management
    - **MoSMB (2012)** - proprietary SMB implementation, supports only SMB 2.x and SMB 3.x
    - **SMB 3.02 (2014)** - performance updates and the ability to disable CIFS/SMB 1.0 support
    - **SMB 3.1.1 (2015)** - supports advanced encryption, preauth integrity prevents MiTM attacks, cluster dialect fencing
- **Port 139** - used by SMB dialects that communicate over NetBIOS
    - Printers and serials ports communicate via Port 139
- **Port 445** - used by newer versions of SMB (after Windows 2000) on top of TCP stack
    - Allows SMB to communicate over the Internet
- **Danger of Open Ports**
    - **netstat** - command used to determine port status
    - Open ports are typically only dangerous if the service listening on them is vulnerable
    - **Wormable Port** - most dangerous type of open ports, open by default in some OS
- **Securing Ports 139 & 445**
    - **Avoid Exposing** - not safe to publicly expose
    - **Patch Everything** - keep systems up-to-date
    - **No single Point of Failure** - data should be back up to secure location
    - **Firewall or Endpoint Protection** - blacklist known attacker IPs and their most used ports during attacks
    - **VPN** - encrypt and protect network traffic
    - **VLAN** - isolate internal network traffic
    - **MAC Filtering** - can prevent unknown systems from accessing your network

### **Things I want to know more about**

- What are the most common exploits used against the SMB protocol?
- What type of encryption does SMB 3.1.1 support and how does it compare to previous dialects?