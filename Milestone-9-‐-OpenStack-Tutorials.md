# SYS-350 Milestone 9 - OpenStack Tutorials

### Tutorial 3: Services

"OpenStack uses a modular architecture. It consists of multiple services that run in isolation and perform basic functions, such as mage catalogue maintenance, instance provisioning, etc." - [Ubuntu](https://ubuntu.com/tutorials/learn-about-openstack-services-and-their-functions#2-list-openstack-services)

**OpenStack Services**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/0b97a280-7204-4ab9-8ef8-0dfb4199ca0b)

Each service exposes three endpoints:

* Internal - provides access for other OpenStack services.
* Admin - provides access for the admin project.
* Public - provides access for other projects.

**Keystone Service**

Keystone is the OpenStack identity service that manages domains, projects, and user accounts. Furthermore, Keystone provides authentication and authorization functions.

User List:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/01913cb8-6647-49f6-81cb-cee9780c1e96)

**Glance Service**

Glance is the OpenStack image service that manages the catalogue of cloud images. Additionally, they are used as templates for instance provisioning purposes.

Image List:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/aef71eac-18d6-40d5-bcb1-31dee92e52d8)

**Neutron Service**

Neutron is the OpenStack network service which manages virtual networks, subnets, and routers. It also manages security groups and other resources. 

Network List:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/96a6f07a-e9cf-43ec-9fd6-b23cc7c8a6ff)

**Nova Service**

Nova is the OpenStack compute service and programmable layer that is responsible for instance scheduling, provisioning and termination.

Hypervisor List:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/c38e592f-0ccb-411a-b4ec-d6300f3b1bf7)

### Tutorial 4: Dashboard

**Locate Themes**

Default Theme:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/8a774e7b-45d2-4849-b117-d061fa2f669b)

**Add New Admin User**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/3c2afc2e-8370-4a1e-a59c-2989f06a6d3f)

Go to settings:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/ca35491e-5ecf-45a9-9946-c4011b03b648)

Use the dropdown on the left side for Identity and go to Users:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/766b3315-c880-46c9-af5c-31ed5e63eb88)

Next click Create User and follow the documentation below:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/d7722046-2fd5-419b-8b4e-1afeff6310ad)

**Navigate Through Project Menu**

Navigate back to the Compute Overview:
Make sure you have the admin project Selected:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/5703f977-8b30-44b1-91d2-465658c4f5c4)

View the Images

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/491a0209-a22b-441d-943c-8a0161ddab9f)

**Naviagte Through Admin Menu**

The Admin menu on the left is grouped into five sections:

* Overview displays usage metrics across all projects.

* Compute provides access to global compute resources, such as hypervisors.

* Network provides access to global network resources, such as RBAC policies.

* System provides access to various system information.

* Optimization currently not used

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/850f2325-6546-48da-b329-e3e67f0da28e)

**Navigate Through Identity Menu**

The Identity menu on the left is grouped into six sections:

* Domains provides acces to domains.

* Projects provides access to project accounts.

* Users provides access to user accounts.

* Groups provides access to user groups.

* Roles provides access to user roles.

* Application Credentials provides access to application credentials.

Roles Example:

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/763e4ba9-dab2-4944-bb22-1cb48d594415)

### Tutorial 5: Templates

**Managing Images**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/dc07155a-36a2-4888-a966-0eafcc391f93)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/ac428a67-64b9-4440-bab8-1ae5c29cef9c)


**Flavors**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/58718fe4-aa2b-427b-85bb-c46a6e75a5ec)

### Tutorial 6: Identities

**Domain**

In order to put description in you cannot use spaces between the words

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/207a2dc5-bf85-4db5-b7ae-48666af7f161)

Cannot log into the newly made account and Domain because the domain is not available during login. Told to skip over this portion until they find a fi

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/afe3ba63-46c1-4f65-a4af-391d9a12374e)

**Roles**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/2c8f6189-415d-4377-9435-14a71e2b699b)

**Manage Projects**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/2f82596a-b1cc-45c4-b1cf-462166d6c8b1)

**Manage Users and Groups**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/c512251f-6589-4d9a-a3f4-6399cbc48688)

**Membership and Assignments**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/6c36d089-6881-473c-a614-e58ab42f3022)

**Finishing up setting admin**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/59b4aa7e-e8a0-4ea5-986b-d595c8591d22)

### Tutorial 7: Multi-tenancy

**Manage global resources**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/af7f1203-c98d-4507-bd06-9fd8721cb9ae)

**Keypair**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/c577ed28-17ac-4d8b-8f7a-bcd8b29d878a)

### Tutorial 8: Network

**Current Network Topology**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/2dd91fdd-da4c-4d06-92f8-04d4b4ef9382)

**Manage Subnets and Networks**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/54ea6ee1-9aef-407f-b91e-304a33dd6103)

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/189850dd-a98d-4d62-aa4c-326aa682f293)

**Manage Routers**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/5633d4cc-c0a8-447e-ba3a-d16bf3cfb4ce)

Manage Floating IP

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/445fb572-4e99-4be9-9272-0d6248325570)

**Manage Security Groups**

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/6a3216da-9be8-4cdb-9384-b7b84e35b852)

### Tutorial 9: Instance

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/137805729/fe94cdab-fef8-4fd1-84d9-74fc81afca67)

Rest of Details in Video Submission 

# Reflection:

We both had to do some troubleshooting via network routers but other than that, the tutorials went smoothly. We have all of our information stored in our Google Drive.

* Domain: goofygoober
* Username: Goober
* Password: Password
