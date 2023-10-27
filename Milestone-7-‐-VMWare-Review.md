# Deliverables:

Video Link: https://drive.google.com/file/d/1ZYA5Xv-5d-1rilrt3RKbD3L3ib6bhn8-/view?usp=drive_link

### Commands for Video

Web01 & Web02 commands

* ip a
* ping google.com -c1
* ping 10.0.17.2 -c1
* 192.168.9.1 -c1

Backup01 & Monitor01 commands

* ip a
* ping google.com -c1
* curl 192.168.9.2
* curl 192.168.9.3

User Alice View and User Charlie View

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

I set these interfaced by selecting 2 in the 'Enter and option:' field and then followed the prompt and set up those IP's shown above as the networks. After this is complete, navigate to 10.0.17.2 and login using your credentials:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a1360c23-836f-43be-86d2-82fe5011fccd)

From here change OPT1's name to DMZ and OPT2's name to MGMT. You can do this by scrolling down and 
clicking the OPT1 Interface at the bottom. Once inside it should look similar to this:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/433a3e20-7e84-47f3-8b0f-978b3df0dc83)

Here is where you need to change the description from OPT1 to DMZ and scroll down and hit save at the bottom. Repeat those steps for OPT2 -- MGMT. At the end your Interfaces should look like this:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3ebf43e5-d764-4e69-a262-430e43871927)

## Creating a New VM using Templates

### Web01 & Web02 VM Creation
Now that your interfaces have been configured, go to Vcenter and log in. From here, navigate to your templates and deploy a new rocky VM called Web01-Maxwell

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8598f81c-bf20-4e77-aee5-27b30545c628)

After you have gotten to the selecting the location and name for the VM, name it Web01-Maxwell

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8c461853-87c5-4755-b4b2-34bd1645404d)

After this is done, add it to your ESXI host (super2.maxwell.local)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a4245f18-55a5-4228-9986-8e8d42fbb532)

Add this new VM to Datastore2-Super2

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/66b63543-4521-4851-b88d-f0afe0918474)

Check off the box that says "Power on virtual machine after creation"

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/86d1cc75-6706-4012-adf7-53d52ba01034)

And complete your new VM

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3b0c979d-1c7c-46dc-97e0-e3b9ed3aa46e)

Repeat all the steps for Web01-Maxwell and do it for Web02-Maxwell

### Web01 & Web02 Configuration

After both of the VM's have been successfully created, you need to switch their network adapters to the DMZ network. You can do this by editing the settings of the VM:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0040a063-f188-4cce-ba58-a00db4a895f4)

After selecting browse choose the DMZ network:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e88aa797-3abb-49f7-9a1c-f1b90f19aa67)

After this is done hit OK in the bottom right and apply those settings.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c7c44555-de09-4277-87c2-0a3297ed18c9)

After both VM's are on the correct network, Login to your new Web servers with the Username and Password you had set prior to making the templates:

* Username: Root
* Password: B@seb@ll2o2o!

Once logged in run the command:

* nmtui

From here click on Edit a connection:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/42246f94-80b3-4f25-a9ce-9eef9064c764)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/9257502c-aeb0-4cf6-8970-b161aeb24a86)

Then you will need to switch the IPv4 Configuration from Automatic to Manual:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/1ca73730-9d41-4a98-ae10-1fdf90fb8846)

Then add the changes shown below to the Manual Connection

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/60f5c266-f14d-4f88-b690-369c23700e87)

Do the same for Web02-Maxwell and the output for that should look similar to the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/aa433b99-3826-443b-8645-41dc7add05f4)

Now that this is done move on to making Ubuntu VM's

### Backup01 & Monitor01

For this step, Navigate to your Ubuntu Template and click New VM from this Template:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/265c36e2-42c0-41f6-a9c3-ceeef4f240e2)

Once this is done follow the documentation below for the configurations:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4dc9efe5-b053-47d0-af76-a6f47be0d34d)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d1800c61-f9e9-4d49-8ff8-061cc3212020)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/50c71aea-f234-4263-8dfa-30454234551c)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/810d67fc-4cae-41db-8cbd-9a4985f2dc82)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/dc68e5bd-660b-4a35-95e6-39174def8d6f)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/55fed874-cef6-40e9-87d7-2dcd14de9987)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8ca10976-3590-4d5b-a26e-0c40f66403be)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/6826d65c-53e1-49a6-bae3-6341ac6036f3)

While Backup01-Maxwell is finishing cloning, follow the configurations below for Monitor01-Maxwell.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d44f4e84-c361-4d28-b8c4-85a4a5ddd73b)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d900ffc1-21f7-42d9-83e8-6390067e6cd9)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/df60186a-194e-401a-9869-1d04454ef624)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/6320a9f1-4293-47d3-9853-1ddfa2101c6e)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/54cdca49-fdc7-41bc-858c-c3b0a0fddc76)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a978a7e2-9b73-4ba9-b7ea-827c06bf0dad)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c1e30b24-d5cc-445d-abf5-55da379551b2)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/684cffa0-2572-42c2-b0f2-aac38f6e2829)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b58993dc-10e3-46ed-b1c6-e66107e8343a)

Once these 2 VM's have been created, move on to the configurations portion.

### Backup01 & Monitor01 Configurations

To configure Backup01-Maxwell and Monitor01-Maxwell with IP's we had to use Netplan. To do this I used the commands

* sudo -i
* cd /etc/netplan
* nano 00-installer-config.yaml

Once inside the file, I made the changes below for Backup01-Maxwell

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5275aac3-964f-4978-aa0f-f3546539be65)

Below are the changes made to Monitor01-Maxwell

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/9b6a1184-c6c5-4f54-98c1-a96a6d200c5c)

Once all IP's have been set, you need to configure some pfsense firewall rules

### PFSense Firewall Rules

First step is to login to your pfsense firewall

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/71add419-2f93-4f72-832c-5394b5fa9e18)

After you have logged in, navigate the top bar to Firewall and down to rules:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e8da673e-9f2e-4568-aac6-4eca9f28c42e)

Once here choose your MGMT tab:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c727263f-60cf-46e0-a2cd-145caf097e8b)

Then you want to click this Add button in the bottom right of your screen:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c2f44909-b154-4b10-9a23-74eac4327868)

Then make the following changes to the Rule:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/1d65bfb5-8490-4d27-89af-67daafb1a078)

Once the changes have been made save them and navigate to the DMZ tab next to the MGMT tab:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/94f133f8-5f57-4047-9d7f-1d4aedfd944b)

Once here add another rule using the same add button in the bottom right as before:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/470a00b1-7fa0-4560-8be6-0f8a0eae57cb)

Make the following changes to this rule:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a0401da7-497a-462a-bf8e-cca475b00048)

Once these changes have been made save them and then hit apply changes at the top of your screen:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5d5a7455-bc43-40d5-95e3-1e608699f0e5)

Now we need to add a new rule to the DMZ, click the same up arrow add button again and make the following changes:|

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/dc6f4e12-3a07-4975-86b6-ead9c981a644)

Once this is done, do it again but instead of Lan change it to MGMT:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/bc1d7642-d26c-4d7d-b0cf-cd3b456cdbf3)

Hit apply again once these rules have been saved.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5795ff7f-e9b2-4329-8cc0-11fdad8cd7ee)

Once this has been saved, your networks should now be able to ping google but MGMT and LAN should not be able to be pinged when you are on DMZ.

### Web01 & Web02 Nginx

To start off login to your Web01 and Web02 and then run the following commands

* sudo -i
* dnf update -y
* dnf install nginx -y

For Web01-Maxwell run

* echo "Web01-Maxwell" | sudo tee /usr/share/nginx/html/index.html

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/080265ae-285f-4a6c-a1f7-f6dca3974c68)

For Web02-Maxwell run

* echo "Web02-Maxwell" | sudo tee /usr/share/nginx/html/index.html

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7f0d8f15-db3e-4e86-8ad8-a6bbf73f9dad)

Now we need to allow the service through our firewall. Run the following commands on both Web01 and Web02:

* firewall-cmd --permanent --add-service=http --add-service=https
* firewall-cmd --reload

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/c449e389-198b-4e81-8a84-09b9f72d38fe)

Once this is done run the command below on both Web01 and Web02:

* Systemctl start nginx 

Once this is done go back to the MGMT01 VM and navigate to your Web01 and Web02 IP's

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7b085c4f-b85b-4f54-8bbb-7971d8d26b1e)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7b830651-5b0f-4756-97c8-d80f88413d5a)

The last thing we need to configure after this is AD groups

### AD Groups

To start off you need to login to your AD vm. Once logged in search Active Directory Users and Computers in the bottom left search bar and go to it.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a1d35368-b21c-4098-8f78-2e9917dc70cc)

Once in the users group, right click on the white space and add a new group:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/51e5adfb-d754-4478-9aa8-06d8f4651c97)

Create the groups shown below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3c3a3673-c118-45b8-b57d-7d625b5d93b9)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f6b5e286-7112-469a-abcc-5025e9a66562)

Then we need to add 2 users to each of these groups. I added Alice and Bob to webdev and Bob and Charlie to sysadmin. You can add a user to a group by selecting the user, going to member of and click add.. from here search up the group you want to add them to, and when you are done click apply.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a64c19b9-daf2-48ba-a671-6be138b0e865)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0f2585f7-85ac-47fd-af13-0a8d03409e64)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/063ddc46-dc1e-4379-ad07-ddf12e8aa5a4)

Now that you have added these users to the groups, configure the roles in vcenter so that webdev group can only access web01 and web02 and sysadmin group can only access web01, web02, backup01, and monitor01. The configurations can be shown below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/2c61ffe4-3d2f-42f6-9faf-62a1733aba70)

Configure the sysadmin group for the Servers Folder and Configure the webdev group for Web01 and Web02.
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5db0ece4-aebd-4355-9604-06bd1a5bb9da)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/2871d43e-6568-4a9d-8f36-f52adb6dfd13)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a32395e3-8d53-4961-b3e6-f0de756a1081)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/1d135dd7-d6b6-4cb2-bd03-a913cc1d2d72)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a96659b6-aba7-4f62-a643-c018fc71a63b)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/a9457ffa-2a87-4aa6-a75a-d804c34eab55)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/caba2569-1a87-4437-9e88-ff705f7bf24c)

Now the lab is complete.
# Reflection:

This was not a very hard lab to complete but it was very time consuming and had a lot of configurations that needed to be made.
