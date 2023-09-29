# Deliverables

Deliverable 1:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3fdeef3e-b371-4a3c-ba7d-650a8a04d2df)

Deliverable 2:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/6f951685-e7af-481a-b20f-c10f891512fc)

Deliverable 3:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8bf88134-3fb2-40a0-9e49-08162f1bee63)

Deliverable 4:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e0bedfa9-f652-4e65-a2df-ae1989288070)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7963dcd5-a558-4aec-b02e-4a04de597efb)


# DNS Entries for AD350

Go to DNS Manager

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7fe3cb27-5f9b-4364-8092-afa7dbf6273d)

Next add 3 different DNS A records with PTR records that correspond for Nested1, Nested2 & Nested3

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f3a0f5fe-316a-4c7b-9039-456dab51cc24)

In the end it should look similar to the photos below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d6e06c0a-439c-44ed-8751-9f5f94554e2e)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5e734d2e-289a-4fe1-9861-2e87571ca889)

# ESXi Auto-Start

In the ESXI console or GUI you can select all the VM's, turn AutoStart on for all of them then, go under Manage --> System --> Autostart and from there put them in the autostart order of PFsense, MGMT01, AD-350 an then Vcenter. It should look similar to the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c74b5ebe-4833-4928-aa6d-af12fce4eecb)

# 3 ESXi Virtual Appliances

First you need to download the .OVA file from this address: http://192.168.7.240/ovas/Nested_ESXi7_Template.ova Once you have downloaded this file, it should show up in your downloads folder as shown below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f835fdc8-c862-4331-ac6d-f713a0673167)

After you have it downloaded you need to get to your ESXi (Mine is 192.168.7.12) After you have gotten to your ESXi you need to navigate to your Datastore2 as shown below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/841369ce-93b2-40b8-8832-eca99a62fbaf)

Once you are here you need to open the Datastore browser and get into your ISO folder as shown below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a513f408-c47d-4680-adc0-d15336c175e4)

Once here you need to click on the Upload arrow in the top left hand corner of your Datastore browser and select you OVA file as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b54bd40b-30e8-46f1-abf6-af87b51603ad)

Next, you want to login to your vcenter as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/157331da-ad91-429f-82ce-ed2d25f1d633)

From here you need to click on your ESXi host and click deploy OVF Template as shown as below: (Repeat steps for nested2 & nested3)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f320ec23-527f-4406-8fc3-c5030ec0e60a)

From here follow the Deploy OVF Template wizard:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b0d60d73-83b9-4fa1-8841-d4a97dbb994a)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4356e9b1-5033-45a7-877b-729e5a8d71b4)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f240e7d5-56be-4683-9014-899a93bc91c9)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/01bbd2ef-d6d1-44e7-91c2-0410bb1183e9)

You must check that you agree to all the licenses as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b69686d9-e724-43ba-af38-91c3f402487b)

When selecting the storage make sure it is on Datastore2 and that it has been set to thin provisioned instead of thick provisioned as shown as below

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a79a4c98-772f-44b3-b2a7-9664d3394819)

Next set the network to 350-Internal:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a9ab3d01-5d7d-47a1-ae10-e852e2081d90)

Configure your OVA Template with all of your data as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/dcb10e84-fb12-4265-8429-480a60b21d22)

Lastly, Repeat the steps above for the last 2 nested templates nested2 and nested3

## Adding nested1,2,3 to your sys350 datacenter

First off you need to get back into your vSphere GUI and navigate you your Networking tab as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b796ca72-0fda-4d8a-a7f7-2e998a06b1f2)

From here you need to got from the networking tab to 350-Internal --> Edit Settings --> Security once here you need to switch both Promiscuous mode and Forged transmits from Inherit from vSwitch to Accept. As shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b40ffde0-6989-46df-890a-886b8d149c64)

Once this is done you need to add the 3 nested vm's as Hosts on the cluster as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d387eb2d-12b4-4a48-8b9b-c394772f5fab)

Then you need to follow the prompt that is set up as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/14ca02e9-8ba0-420d-958a-6210bc52d192)

After the prompt is complete and you have repeated the steps for all 3 nested templates it should look similar to the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/6f951685-e7af-481a-b20f-c10f891512fc)

# Templates (convert VM to Template- then Clone)

Configure a DHCP server and add a pool to it with a scope of 50 IP's as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/dd40e9a2-4f97-4b74-9660-1c643228fc79)

Once this is done, create an Ubuntu VM using an Iso that is from 192.168.7.240/isos. After the ISO's have been downloaded you need to create a Rocky VM and an Ubuntu VM and then turn them into Templates. As shown as below:


After doing this you need to create a specification for ubuntu and Rocky as seen below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/efbf1ae3-2d09-4247-bc0f-2e37e765d232)
