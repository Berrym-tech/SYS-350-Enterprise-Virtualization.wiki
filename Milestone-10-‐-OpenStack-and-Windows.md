# Milestone 10 - OpenStack and Windows

**Tip**

💡Any virtualization product will fail the test if it doesn't support Windows.  In this milestone we will generate a new Windows Server GUI image and then deploy it as an instance on OpenStack

## Requirements

You need to install the KVM based Virtual Machine Manager on your OpenStack server.  You could also do this on a separate system and transfer your images over but we do have a highly provisioned Ubuntu Server that you are running OpenStack on. 

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/f9af61d6-80e8-4a47-a7aa-77b0c55cf776)

**Add yourself to the libvirt group**

Make sure to logout and log back in again so that your current user has the appropriate group permissions to use KVM.  Your user should be a member of the libvirt.
(sudo virt-manager will open the KVM Virtual Machine Manager)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/af3348c9-8db1-4b47-af9c-9f8843b80ca9)

### Deliverable 1.  Provide a screenshot showing your running KVM.

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/d4940355-8a68-47b0-b713-d4b596ddc14c)

## Image Creation

Build a new Windows Base Image with the following characteristics.

* 2 CPUs
* 4096MB of RAM
* Use the Raw Format
* Your disk should be 20-25 GiB.  If you get this wrong, you will be repeating this step.
* Make sure to change SATA Disk Bus to VirtIO
* The documentation has you add a second disk, this is optional
* Include a SATA CDROM device that points to your Server 2019 GUI ISO
* Add another SATA CDROM device that points to virtio-win.iso from the reference
* note, you can copy isos to /var/lib/libvirt/images and the virtual machine manager will have access to them.
* Make sure your NICs model is set to virtio
* Boot the system (remember it has two drives) to the installer iso.  You will need the virtio cdrom to install network and storage drivers
* using sconfig
* set time to est
* update the os fully (optional, as it takes forever)
* set updates to manual
* Follow the instructions on firewall rules and powershell execution policy
* install the virtio-win drivers (64 bit)
* install the virtio guest tools
* Instal Chrome (this is to get around the unusable internet explorer)
* Install CloudBase Init (https://cloudbase.it/downloads/CloudbaseInitSetup_Stable_x64.msi)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/11035b0a-3196-4077-a2a4-e8921278c150)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/9da1adbc-96af-4147-9a09-832389658e96)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/b184dc36-cd78-4f16-94c7-ea19107f9991)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/b32e6c00-a08b-4d72-88c3-c6ab3340a15a)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/24f1f5a2-e2d8-4856-8a58-a3e24e71a8da)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/bb6ae4fc-0699-4a38-80c5-19f62166b932)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/22566568-1978-4e28-bc13-92785573a5b1)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/c2940d5d-2f8a-4815-9825-a254455df39c)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/3244c5f1-b447-4a79-9700-e02f2a04fc16)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/bfd143b9-074c-4f24-93d9-05d9129b3a8e)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/b8977339-9e97-4e31-908b-7d66fbb831cd)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/c7f639c2-7eed-456d-927c-9abb6bde78a4)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/75b35fb7-8bb5-44db-a1b8-d6ce287f11ce)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/7466f036-9e80-4115-959c-1cbcba2a0721)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/740703a5-8a0a-477f-b6f3-933209c3cd46)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/b188736c-9763-4c3d-91aa-4e5222740db4)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/bb4068cc-3610-4bee-8631-d409f33c45f3)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/2d58bb2d-6db5-4741-9c31-17a9c8418f46)

## Image Import

* Copy the server 2019 image you created from /var/lib/libvirt/images to somewhere else to use in the import process
* Import the image without a volume into OpenStack (GUI works)
* Flavor m1.medium
* Add it to your sec350 network, it should have a floating IP as well
* Add it to a security group that allows both 3389 and 22/tcp (we did this in Milestone 9)

Get the instance Admin password.  Note this is fundamentally broken at the command line.  The modified code snippet successfully decrypt's the instance's admin password. There is also an option to get the password from the GUI but that will require some modifications to your configuration files. 

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/9ae83cae-85ce-4a32-8e6c-f300408ed241)

### Deliverable 2.  Provide a screenshot with these details:

* Instance details with 
* security groups, the two ip addresses
* A remmina session to your instance 
* and the remmina connections ip address.

## Creating Image Via GUI

Instance:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/6bd25eba-cc86-4be8-87cb-bcafe8419efa)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/3c374bbe-2f4b-4d1f-b8ad-d860fe1fb973)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/23ef5703-3a08-42d8-b03c-10742a4ad5bd)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/b3c2dbfb-1d6d-48cf-ab1d-c46293c486ca)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/f018537a-401e-4ed3-9468-9ade41ddb519)

Decrypted password: Bc7W2kLRmYTqqK7g7hXV
Username: Admin


### Reflection:

The first part of the lab was smooth. We had some issues with creating the image. There was a bug during the installation process. Ryan helped us solve it and we got everything else completed successfully. The second deliverable took time but once the instance was up and running we were able to complete the assignment.


