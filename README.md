## Azure Virtual Machine Deployment 🚀

## Overview
This project demonstrates how to create, configure, and access a Linux Virtual Machine (VM) on Microsoft Azure using cloud best practices.



---

## Technologies Used
- Microsoft Azure
- Ubuntu 22.04 LTS
- SSH
- GitHub
- Bash

---

## Architecture
![VM Architecture](architecture/vm-diagram.png)

---

## Step-by-Step Process

### 1. Create a Resource Group
- Name: `rg-vm-lab`
- Region: East US

### 2. Create a Virtual Machine
- VM Name: `vm-linux-lab`
- Image: Ubuntu 22.04 LTS
- Size: Standard_B1s
- Authentication: SSH Key
- Inbound Port: SSH (22)

### 3. Connect to the VM
```bash
ssh azureuser@<PUBLIC_IP>
 VIRTUAL-MACHAINE
