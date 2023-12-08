# Deliverables

Deliverable 1:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/fcfc773a-b68b-4fbd-bf08-e08378530344)

Deliverable 2:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0babc843-5aeb-48ec-9c42-3a7d1ae6a1c0)

Deliverable 3:

* Stop-VM -VMName "Sonofubuntu" -Passthru | Get-VM

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/1eaec471-b69e-4a13-96ee-8ee80507479c)

Deliverable 4:

* Start-VM -VMName "Sonofubuntu" -Passthu | Get-VM

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0b8cf3b8-39c7-40ba-82fe-33c06de27468)

Deliverable 5:

* Checkpoint-VM -VMName "Sonofubuntu"

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/aeed983f-dd84-4984-bffe-d0edff1951a2)

Deliverable 6:

* Connect-VMNetworkAdapter -VMName "Sonofubuntu" -Name "Network Adapter" -SwitchName LAN-Internal

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/abb8c48f-ee11-4230-b8fa-46898c2540fb)

Deliverable 7:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a47851be-dd96-475c-9290-1475d935e7dd)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/2297ef1a-e75a-408a-b675-ab6acac41953)

# Steps

The first step is to download the Ubuntu (Server Live) VM from http://192.168.7.241/isos/. Once this has been downloaded open up your Hyper-V Manager.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/336da70f-4c6f-46e2-a5fb-8015f5e167a3)

From here you need to create a new VM and name it Ubuntu-Base.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0ac6f905-de8c-488c-8e9b-f948927a0819)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/96da65b7-6f54-41a3-885a-ebc24fbf6a9e)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/34a0102e-d3a7-4dbc-aea5-22f3c89c3b71)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/910cb857-e24c-45b8-971d-fdd536fe9371)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/ca51cb13-ea92-44fa-be3f-bb9de830a546)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/91774baa-c445-4d59-9a20-3cb86e0ee2ea)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e6d4b9b2-15e4-4dbf-80e1-0318b9a3483b)

Once the VM has been created, power it on and log into the VM.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f574e1c3-f0f0-436c-a93d-864aa0bcd407)

After this is done make a Bash_Setup.sh file/ copy it from this link https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh and then git it the correct permissions by running the command below:

* chmod +x /Path/To/File

After this is done make a quick .txt file to show that it runs

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8082f57c-f391-416d-b54e-b53feffc6a97)

Once this has all been run, power it off and take a Checkpoint of the VM.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/431cf180-c0ea-4323-b2e2-bcae969ba7f0)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/97d9c894-fbd0-4915-8c59-4ff2bee93ae8)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8b2b5d5c-3e89-44ce-a047-0dbadbb91a7e)

Navigate to where the VM file has been stored

* C:\Users\Public\Documents\Hyper-V\Virtual hard disks

Once you have found the file, give it read only permissions

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b8386903-34fa-4840-bc30-8ab923e25ec5)

Once this has been done, navigate to the actions tab at the top and create a new Hard disk

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/094ad855-cb07-4821-8349-824e243e1f8a)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/82c9f15d-7577-4143-bb70-0b7fd3306955)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4efa47d8-bc64-4cb3-8311-006bbb3737bf)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5476cfbf-2bb2-4994-aa7b-0cb73d3049c7)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/89d57098-d5f1-4eba-89b3-55f930f990c1)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/57914e3f-e5a4-429c-b3e1-ad57c1348cc6)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0f8b9d1e-6889-4385-8e43-46aec8e5b7af)

Now that you have made a new Drive, Create a new VM named Sonofubuntu

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/ed27ed83-26c9-4b6a-ba49-c62d9c54133b)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7c18bb42-5eac-4ef5-95ac-04e2cdc7c129)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/996c8854-0de4-496f-a3f3-e529cbb1b711)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/cff26234-656d-4a0d-b817-f2c785ada8b9)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/54bad905-65fc-4428-81a9-543eccc8a743)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/006afd44-897f-41d8-a954-e8b4bfd2417d)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a31e61b7-addc-4a89-bf49-e03390686285)

Now figure out powershell commands to Start, Stop, take a checkpoint and switch Sonofubuntu to a new network.

### Powershell Commands

* Stop-VM -VMName "Sonofubuntu" -Passthru | Get-VM

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/1eaec471-b69e-4a13-96ee-8ee80507479c)

* Start-VM -VMName "Sonofubuntu" -Passthu | Get-VM

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0b8cf3b8-39c7-40ba-82fe-33c06de27468)

* Checkpoint-VM -VMName "Sonofubuntu"

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/aeed983f-dd84-4984-bffe-d0edff1951a2)

* Connect-VMNetworkAdapter -VMName "Sonofubuntu" -Name "Network Adapter" -SwitchName LAN-Internal

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/abb8c48f-ee11-4230-b8fa-46898c2540fb)

Now that this is done, Automate the creation of a new VM that is not using an Ubuntu OS. The first step is to download a Rocky ISO from the http://192.168.7.241/isos/

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/839d663e-9cb6-479b-9132-226c49b77daf)

Once downloaded, run the command shown below to make a new VM.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a47851be-dd96-475c-9290-1475d935e7dd)

