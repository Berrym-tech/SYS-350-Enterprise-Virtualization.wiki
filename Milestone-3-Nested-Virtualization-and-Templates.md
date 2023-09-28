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

