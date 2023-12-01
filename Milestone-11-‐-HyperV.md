# Deliverables:

Deliverable 1:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3279470e-2430-4695-8828-cc139fe43816)

Deliverable 2:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/43293c67-f847-47d3-97aa-17008bcb75d0)

Deliverable 3:

<img width="751" alt="Screen Shot 2023-12-01 at 1 31 09 PM" src="https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e2872005-84a6-4182-a766-726c437bd719">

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
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/bfaf82ee-527d-4635-965f-d7d16e6c2990)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4c281194-fad0-4a12-a2ee-7e34aa3c3038)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/71765267-4214-435f-87f6-a4183cc20aaa)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c8af8cfe-1b33-4e04-86ed-108159aa8a95)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/daab2a6d-d0b0-4215-a82b-2f40d819128d)

Click on your Gateway

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b1ee012d-ba3a-4715-a77b-b5515d38f90b)

From here, scroll down to see if everything has been installed already

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e335c1e2-03ec-4670-90ec-5fc31ff294dd)

Now you need to start making and configuring VM's

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/97c64747-0692-4940-a000-e9e6af785bad)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/87d5f602-913d-476e-a8cf-ef92e434cf51)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e169f8bf-94f5-4071-bdd1-23ee4d1c3e4d)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/082e95ea-15ad-41d6-9ff2-ec854ce51050)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b76cfcd5-ac28-4545-a8aa-5883be55b2cb)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4c84ec3a-5c5c-4b84-8987-6f0008c8bd62)

Download the pFSense ISO from 192.168.7.241/isos and then browse to the ISO file and select it

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/19f60ab5-f4d9-488c-af88-86fa5dab8478)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/ae9a38d5-9d12-48e8-b3bf-f586ae489487)

Now we need to download a Hyper-V VM from microsoft and install it on our Hyper-V Manager. The download location is https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4878bc6c-9f94-4d38-9946-8756dac24a40)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/72284382-99da-4241-b090-100d259b68ea)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/ed04e8f0-22ff-41cf-b820-de59f10e6be2)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/107da0f6-8732-4703-82a1-93e9f5606f87)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f462a4b5-5a35-4329-8e3d-a49d0c55590a)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/26d176d8-0431-42df-97f8-91bdc11ca0b9)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/bb7649ff-c281-4595-80b9-4fd9ba589f5b)

Lastly configure pFSense

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/29bb2770-04c7-46ce-993f-47efb82e0699)
<img width="751" alt="Screen Shot 2023-12-01 at 1 31 09 PM" src="https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e2872005-84a6-4182-a766-726c437bd719">
