# Deliverables:

Video Link: 

# Steps:
The first steps in this lab are to create 2 new vSwitches on your ESXI Host Client. You can do that by logging into your ESXI, go to Networking and switch to the Virtual Switches tab as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/96d3c5c8-b1f9-461d-9f72-b98554bc62c8)

After you are here you can click on Add standard virtual switch and name it DMZ and MGMT:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/09e05eab-2407-46f8-98df-adf62777ba77)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7b788236-a4fb-48bc-a05f-eb00cc59e8ab)

After this is done, navigate to the Port groups tab at the top of the screen next to the Virtual switches tab.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/27be897d-f950-467d-99a5-462632b30697)

Once here click on Add port group and name the port group DMZ and add it to the Virtual switch DMZ, once this port group has been done, do the same for MGMT.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/62d8bf0e-7f16-40bf-8efa-9e6d596c2b8c)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/14f0bf0d-c230-4a6a-87e4-2387aa5650a3)

Next, you need to add 2 Network adapters to your PFsense Firewall. You can do this in either ESXI or Vcenter. I will show you how to do this through vcenter. First, you need to navigate to the PFsense VM:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/dcc0603a-887d-418e-b7ff-8d81b265c862)

From here open up the settings of the VM and click Add New Device in the top right and scroll to Network Adapter.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/758f1d99-092d-43ea-8916-df8c287dd0e2)

From here click on DMZ and apply the new Adapter. After you finish doing this, do it again for the MGMT network. The finishing product should look similar to the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a376bccd-f3c7-478c-813f-1c1a55fe6b28)

After this is done, go into your PFsense Firewall VM and enter 1 to assign Interfaces to the first OPT1 (DMZ). After you have Assigned that an interface do the same with OPT2 (MGMT). Once this is done you need to set up IP addresses for both of those networks. The following photo is of the finished product:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/722e5f52-3670-4f91-a7d1-dc0cde4d1ed6)

I set these interfaced by selecting 2 in the 'Enter and option:' field and then followed the prompt and set up those IP's shown above as the networks.
# Reflection:

