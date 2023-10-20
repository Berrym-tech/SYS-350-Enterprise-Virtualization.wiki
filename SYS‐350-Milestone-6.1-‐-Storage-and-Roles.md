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


Deliverable 5:

Deliverable 6:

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

After this is done you need to create 3 new folders in vcenter for Alice, Bob, Charlie

# Reflection:
