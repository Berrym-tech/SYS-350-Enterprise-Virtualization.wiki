# Deliverables
Deliverable 1:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0333e782-b54f-4262-a736-9a7251f60332)

Deliverable 2:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/285ff404-6de7-4e6f-bfe0-a9237329e1a0)

Deliverable 3:




## Pyvmomi Installation
First you need to navigate to your management VM's terminal (MGMT01) as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/692981ca-650d-4fee-b6c1-3f45c90d1741)

Once here you need to run the commands 

* sudo -i
* apt update

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4cacb76d-957a-4ed4-986e-b6a5aa845fc8)

* apt install python3-pip

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a2ff4cfe-c832-4595-a323-8883ff1e38d6)

* exit

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f142b920-646f-4a43-a08a-1655a7c43daf)

* pip3 install wheel

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/75685ee6-8c68-4ecc-85fc-dae1bd8fb3e7)

* pip3 install pyvmomi

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/adf158a0-4906-4cbd-a602-2713eec6cf6e)

* pip3 install pyvim

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/cb448030-b55b-4196-bd37-676115f45779)

* sudo snap install code --classic

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b2616d6e-ee97-4fb8-8d2d-8aa3a4d6e78c)

* sudo apt install git

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/31025efd-807c-4f7a-8244-89154bc5e003)

This installs the pyvmomi package & vscode which will allow us to use vscode and pyvmomi for this lab.

Next I needed to clone my Sys-350 git repository and I did this by running the command on my MGMT01 terminal
 (I used this link for help https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

* git clone https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization.git

This command clones the repository for me and adds a folder into my MGMT01 VM to which I can connect to via my Visual Studio Code as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/156ae23b-6665-487c-8a93-d309a212c448)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c398e8b0-7a57-4f12-a5a8-f10b9483e1a1)

Now that this is done I opened up a terminal in my Visual Studio Code software and ran the command python3 as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/19f236b9-1bc7-4444-8c87-a470eaa3bba9)

From here I ran a few commands to start to learn how to search for everything the commands are listed below:

* import getpass
* passw = getpass.getpass()
* from pyVim.connect import SmartConnect
* import ssl
* s=ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
* s.verify_mode=ssl.CERT_NONE
* si= SmartConnect(host="vcenter.maxwell.local", user="maxwell@maxwell.local", pwd=passw, sslContext=s)
* aboutInfo=si.content.about
* print(aboutInfo)
* print(aboutInfo.fullname)

# Python Program

Link to Program Code:

https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/blob/main/PyvmomiMILE4

# Reflection

In Video