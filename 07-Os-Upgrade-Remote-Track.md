## **Ops 201 Class 07 - Reading - OS Upgrade and Remote Access**

### **[Should you learn PowerShell?]** (https://www.techthoughts.info/ps1-should-you-learn-powershell/)
### **[Who needs malware?]** (https://www.theregister.com/2019/02/26/malware_ibm_powershell/)

### **Why topics matters as it relates to module**

- This topic covers the PowerShell scripting language which we will be utilizing in today's lab.

### **Reading Notes**

## Should you learn PowerShell?

- **PowerShell** - MS command-line shell interface, used to manage computers from the command-line
    - Scripting language built on .NET framework, enables automation of tasks and can be used to manage configurations
    - **cmdlets** - used to perform PowerShell tasks
- **PowerShell vs other languages** - interpreted language (doing things not creating), managing technology
    - Can be responsible for monitoring and configuring a server farm or cloud services
- **Who uses PowerShell**
    - **Developers** - Full Stack, Front End, Web, Software, Application
    - **Administrators** - Network, Systems
    - **Engineers** - Systems, Site Reliability, Systems Development
    - **Architects** - Cloud, Systems
- **PowerShell vs Bash**
    - **Bash** - Linux shell that combines scripting language with Linux tools to automate devices
        - Unix shell, works with strings, passes output as plain input text, easier to move info to next program
    - **PowerShell** - MS shell and scripting language used for automation and configuration
        - Works with objects, complete scripting environment, shares complex data
    - **Pipeline** - concept both PS and Bash rely on, PS pipes objects, Bash pushes strings of text
- **Strings vs Objects**
    - Bash deals with simple strings that are easy to distribute
    - PS deals with objects which can be easily passed between cmdlets, moves more complex data, although object not always accessible
- **Why you should learn PowerShell**
    - **Automation** - can complete tasks more efficiently (faster)
    - **Accuracy** – reduce mistakes
    - **Versatility** – once mastered can be used on variety of platforms
    - **Community** – extensive community provides support and career networking
    - **Relevant** – sought after skill in job market, becoming more and more prevalent

## Who need malware?

- **IBM X-Force** - responsible for analyzing attacks on IBM software & infrastructure
    - Found 43% of attacks involved attacker using PS scripts without significantly touching the file system, leaving little trace
    - Admins can no longer rely on signature based detection mechanisms
- **PowerShell Attacker Methodology**
    - Attacker executes attack in memory using PS, does not attempt to make compromised machine download a payload
    - Attackers inject malicious code directly into memory through PS scripts, evading malware detection mechanisms
    - Attackers often take advantage of public facing storage buckets to extract info

### **Things I want to know more about**

- What is the best available source to learn PowerShell?
- How siginificantly does the syntax of PS differ from that of Bash?