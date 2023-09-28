# Deliverables

Deliverable 1:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3fdeef3e-b371-4a3c-ba7d-650a8a04d2df)

Deliverable 2:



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


