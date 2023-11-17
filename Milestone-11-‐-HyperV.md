# Deliverables:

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




