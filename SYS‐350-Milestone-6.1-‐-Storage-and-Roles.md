# Deliverables:
Deliverable 1:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d5dd755c-0ca0-482a-adbd-6d59e73f4b03)

Deliverable 2:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/48e59d9c-cc04-475f-92ce-e0e7b366c1b6)

Deliverable 3:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d2b7e2a2-1221-4044-868e-cdc66d6c859d)

Deliverable 3.5:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/00106b60-3d27-41de-aed2-57cbeb45597b)

Deliverable 4:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/963e7f7c-4112-4d5b-9c02-2e7ea356f691)

Deliverable 5:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f50f1838-b26b-486f-b22f-b5e88f2ee6ce)

Deliverable 6:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/9f2d1c51-9929-48d0-9443-24def0e503a6)

# Steps:
The first step you have to do in order to add a new datastore is login to the ESXI vSphere login and navigate to your management VM as shown as below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/238ba1f8-da5a-4f30-b5aa-025d9bf3f7e8)

From here you can login to your VM and navigate to Vcenter and login:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0198e792-c4fe-4620-bad0-75defaa1c2e8)

Once you have successfully logged into vcenter, you need to navigate to the storage Icon:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4c8f611b-fbbf-4ae3-b74d-13db2c0e6545)

Once you have made it here, right click on the Sys350 cluster and click on storage then New Datastore:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d839f3d7-2e19-4daa-a34a-e3e7e1fbe7b0)

From here follow the prompts given to you to make a new Datastore:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/db7eac4e-3b59-4f4f-a1a1-9087f4bbf9d2)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/4380f1e3-0f21-434d-b40a-0b9911d7f3e5)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/5e86b384-94fb-4483-b9a6-aa732e781a50)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/b44507c5-f1fd-4079-aef3-7b0291a1850a)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/95e5a680-8d1b-44d6-843f-024d4de89aad)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0b5adad1-8057-4e35-a9da-fb6b86495a6c)

Now that you have successfully made a new Datastore, you need to go to the command line or on you desktop and create a new SuperX.txt file

Here is the command line terminal for making the file:

* cd Desktop
* touch Super2.txt

Once the file has been made, navigate back to your file share and click on the upload files portion

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/7701a6a2-e1bf-4d32-8157-61d4f88a2121)

From here find your saved SuperX.txt file and upload it to the FileShare. Once this is done Add a second NFS Datastore using the same way as before but name it SuperX-NFS-VMs and change the following things

* Type = NFS
* NFS version = NFS 4.1
* Name = Super2-NFS-VMs
* Folder = /mnt/student_vms
* Server = 192.168.7.241
* Kerberos Authentication = Don't use Kerberos Authentication 
* Hosts Accessibility = Super2.maxwell.local

It should look similar to the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/52b2ca69-8786-4ada-aee3-e873b4468d51)

After you have made this second datastore, we needed to deploy a new Rocky VM off of our template and use the new datastore we just created (Super2-NFS-VMs). It should look similar to the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/00106b60-3d27-41de-aed2-57cbeb45597b)

After this is done you need to create 3 new folders in vcenter for Alice, Bob, Charlie:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/f400ad52-7aaf-4d27-bc62-7bf0f751e812)

After this is done, do into your AD and add 3 AD users (Alice, Bob, Charlie):

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/fccc4fb3-5294-443a-b115-5cd138f1a541)

Now that you have 3 AD users created, create 2 AD user groups and name them Sys350-Power-User (Alice) and Sys350-Restricted-User (Bob, Charlie)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/184c670c-4098-45c0-bcf3-b168266cd5be)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/924b8aa4-cccc-4935-bbc0-cdc547834384)

Once these users have been added to the user groups, login to vcenter using the account (Bob) that you created. You should see something similar to the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3da4f661-5204-48cd-ac1b-0cad3b420af1)

Next you need to login to your main Vcenter account and make these changes to the Alice folder:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8af29264-6566-4c03-b108-f4df02c01659)

Once these changes have been complete you need to move any VM into the Alice folder then login to Vcenter using Alice's credentials:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/98190562-040e-48fc-a62a-7fad2df42c2b)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/d0b7f908-0167-4b12-986b-0f479d2c06d3)

Create a Shared-VMs folder under the rbac folder with the other user folders. Once this has been created, Move a vm into that folder and change the permissions to that folder to look like the photo below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/749fd994-e24e-4576-a19a-7aa7de6a7af3)

Now that this has been completed, Login to vcenter using Bob's credentials and take a snapshot:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/0ced5b37-88cd-4a3a-980a-49085ad49d5e)

You can't take a snapshot while with Alice and your normal Admin user you can take snapshots. Now we need to limit the permissions for the Virtual Machine console user role. First we want to clone this role before we change it. To do this you need to go into vcenter and locate the Administrator tab on the left side and navigate to roles:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/8bc4380c-08d7-4713-a000-b99ec55cf304)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/629622d4-0841-4be4-b564-70cea1fd2d3b)

When cloning Virtual Machine console user, rename it to Virtual Machine console no power user

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/175bcce0-dcfb-4e50-b120-776bc2c6c540)

After you have successfully made this cloned role, go back in and edit the new roles and uncheck power on and power off under virtual machine settings under this role:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3eed796e-22aa-439c-b4ce-d34e5b262565)

Now that this is done, save it and go into the Shared-VM's folder and amend the old Sys350-Restricted-User permission and change the Virtual Machine console user role to the new role you just created:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/681f0af9-3c6e-42be-9551-3f62bae70f0f)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/022b3abf-02e5-43ee-a9cb-1404b0b2e16b)
![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/3666692f-65d0-489e-b8d1-e24803279f67)

Lastly, Login to vcenter using Charlies credentials and show that the power on and off function is disabled

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/9f2d1c51-9929-48d0-9443-24def0e503a6)

# Reflection:
This lab gave me minimal problems and the only error that I ran into while doing this lab was creating the second datastore and I believe the problem was with the IP that I was using. Once this problem was sorted, I was able to finish the lab in no time.

