# Deliverables:

Deliverable 1:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3279470e-2430-4695-8828-cc139fe43816)

Deliverable 2:


# Steps:

Install Rufus and then download the SERVER_19_x64_FA23 Windows server

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/504deff4-ef12-4b51-8d57-85d8b0e5b41f)

After this is done Plug in a clean USB and run Rufus. After you run Rufus, select the Windows server 2019 ISO you just downloaded

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/efeae9c7-0701-4b7f-8040-71bece8daae2)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/83ef9b80-05be-41b6-82a2-5491943e08c4)

* Link: https://softwarekeep.com/help-center/how-to-create-a-bootable-usb-using-rufus

Once this is done, plug the bootable USB into your Supermicro. Once this is done login to your Supermicro's IPMI using the credentials given to you.

* Username: cncs-sysadmin
* Password: eRtlemOndfIr

Once in the IPMI navigate to remote control KVM

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b72fe968-3b81-4dc7-917d-b29d1b380ab0)

After this is done boot to the UEFI: USB and install Windows (Don't forget to delete all the partitions)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b0510cdf-cfe6-4048-b88b-d23cb6599a2d)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/106ab396-e764-48a8-8ba9-cbaf6210c25e)

Once Windows Server 2019 is installed, Install the Role/Feature Hyper-V

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/6523b663-42d0-4742-9e6a-421e35e8028f)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8fd11c75-42ed-42a8-b785-26e3b1381a4e)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5b7f12d1-a1f7-4a9d-aebb-055b353d0c6d)

Once Hyper-V is installed on the Supermicro, Run Hyper-V and start configuring it.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/2d056cbb-1b69-48d6-bb1a-37bea56405c7)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d4c9687a-123c-45c3-9e7a-fa491597cfb0)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/fb89b911-2820-4592-861e-5a1fe5409144)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/ad9464a4-9a09-4e19-9524-2ab50128c5eb)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/9ef601ae-6a2e-4eb3-be5b-574fc53c70e6)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/1b675ea5-78b8-47f4-a64e-66c7ccb2a958)

Now that Hyper-V has been set up we need to move on to Installing WAC. To do this navigate to https://aka.ms/WACDownload and run the setup Wizard

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/677938ff-f2f3-4fe8-9bc1-2fd0ff884918)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/bab55d13-b4a5-4659-bd53-7a0945ad41bd)



