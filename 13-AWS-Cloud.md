## **Ops 201 Class 13 - Cloud Virtualization with AWS**

### **[Importance of Virtualization in the Amazon EC2 Cloud]** (https://www.joe0.com/2017/06/11/importance-of-virtualization-in-the-amazon-ec2-cloud/)

### **Why topic matters**

- Everything is moving to the cloud. The cloud environment has also opened up numerous career opportunities we can pursue.

### **Reading Notes**

## Importance of Virtualization in the Amazon EC2 Cloud

- **Virtualization** - virtualized rather than actual version of something
    - VMWare introuduced (1999, Intel Hardware), expanded from computers to servers to network, storage & data devices
- **Amazon IaaS Cloud Service Model** - virtualized computer infrastructure in form of service
    - **Amazon Elastic Compute Cloud (EC2)** - IaaS service, provides virtual servers based on Xen hypervisor
    - **Hypervisor** - VM manager, sits on top of host system where all customer VMs run
    - **Amazon Machine Image (AMI)** - virtual appliance primarily used to create on-demand VMs within EC2 cloud
    - **EC2 instances (servers)** - use storage through Ephemeral (tmp) or Elastic Block Storage snapshots stored in Amazon S3

## AWS Elastic Compute Cloud (EC2) video

- **AWS Elastic Compute Cloud (EC2)** - elastic meaning can increase or decrease servers (EC2 instances) required by an app depending on need
    - EC2 is pay as you go, broad slection of hardware & software, global hosting (aws.amazon.com/ec2)
- **Building an EC2 instance**
    - **Login to AWS Console**
    - **Choose region** - drop down list, upper right corner
    - **Launch EC2 Wizard** - Services (upper left) -> EC2 -> Launch Instance
    - **Step 1: Choose an Amazon Machine Image (AMI, software)** - quickstart provides variety of servers
    - **Step 2: Choose an instance type (server, hardware)** - large list of instance types
    - **Step 3: Configure instance details** - number of instances, IAM role, Shutdown behavior, Termination protection, Monitoring, Tenancy
        - **Configure network** - Network, Subnet, Auto-assign Public IP
    - **Step 4: Add Storage** - change size of Root volume, Volume Type, Add New Volume, Delete on Termination, Encrypted
    - **Step 5: Add Tags** - Add Tag, Key name, Value, Instances, Volumes
    - **Step 6: Configure Security Group** - set of firewall rules, auto creates default rule for SSH connectivity
        - Create/select group, Security Group name, Description
        - **Add Rule:** - Rule type, Protocol, Port Range, Source
    - **Step 7: Review Instance Launch** - overview and review of previous selections
        - **Launch** - Select an existing key pair or create a new key pair (required for SSH connection)
        - **Launch Instances** - Launch Log displayed
- **Access Instance** - highlight instance, find public DNS & IP of instance
    - Launch putty, configure private key, create new session with default user is ec2-user@*insert DNS or IP*, insert 'Host Name or IP address'
        - Must use putty.gen program to find **.pem** file, select .pem file, save private key as ppk file
        - Click SSH -> Auth -> Browse for private key and select ppk file, click open, auto logs in

### **Things I want to know more about**

- Who are the market leaders in cloud computing?
    - What are the major differences between their platforms?
    - What industries do they best align with?