# Instructions
## Add Server 19 and VCSA ISOs to DataStore 2
For this portion of the lab, we needed to Enable SSH so we could SSH into our ESXI server from our MGMT01 workstation. The photo below shows the exact commands used to wget the files we needed to get from the cybershare.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/24c1eac1-9e71-4563-8be2-85d47b451677)
## AD-350
Our next setup was for setting up our AD workstation. We first had to make sure everything was sys-prepped and fully updated.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/35ef5b74-dfb6-43d0-81c3-df91a860fea7)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/35b579c7-8b3e-40c1-b802-e5cafc3d0ab7)

After updating everything, we had to set up our networks with IP, Gateway, and an initial DNS. I did this by locating the Network Icon in the bottom right and going to edit the connection properties

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/18b52773-fb1c-452f-bd73-a8475cc204f2)

After this was complete I installed the ADDS tools from the management dropdown when you are in server manager.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/65239cba-cda0-4c54-873f-1fec6056c7b1)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4c24c467-9c76-4874-9564-5693b4416958)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a1a0b615-36ae-4ddf-8349-a0721aab6e42)

After this was done and I promoted the server to a domain controller, I went and set up a Forest for my DNS. I did this by creating a reverse lookup zone and then creating A records with attached PTR records as shown below.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5bdd4795-9642-4bad-b795-b225cd0fe633)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e8e25a1e-a1d5-446c-8032-11ecf8f1198f)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/1a8b3530-94f2-48ac-aa79-2a39e2a52f20)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b381686a-ea81-43da-a9ea-c6f8bf90ac79)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/78f2678d-32a2-41a2-8f79-f9ed7c3e0881)

After this was done I went into the command line for my AD Workstation and ran the following commands to see my DNS records.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b268047c-b5d3-4f7e-93a2-0eec126c7482)
## Vcenter Installation & Licensing
As for the Vcenter Licensing, you just had to locate where to input the Licenses and then plug them in. Once this was done you could go to the ESXI as well as the Vcenter services and click to add a license. Once there you could simply assign a license to the software.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f8bb9882-64dc-4491-b78c-6bf1921bc86c)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/79b628aa-06f4-4b2b-a9bb-60cb9ae9b9e2)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c8e0fcb8-9918-4456-8228-825b9bb87f3d)

## SSO Integration
Lastly we had to make it so that our Vcenter could connect to our new domain. To do this we had to go to Administration->Single Sign On->Configuration

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/efce8f92-5bda-4764-9c20-3d193a90d5e9)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/abcf8eb8-d141-4e59-8260-fa2ea96cd03c)

Once you configured and restarted the service, you could then add Domain Admins to the Vcenter Administrators Group.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8ae3f0d5-60ee-4668-a0a3-3d266896fb20)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d44ef599-43db-42c8-b81e-9a39810081ec)
# Comments/Concerns

As for some issues that arose from this lab, I struggled the most with updating Vcenter because for some reason my computer kept throwing errors every time I decided to try and update it. This was very frustrating so I had to compose myself, look at anything that could cause the system to throw an error, and fix it. For me, this was fixing the Date and time, syncing it then trying to prep it and not Prep then install it. Once I did this I was allowed to update Vcenter. Otherwise, this was a very straight forward lab.