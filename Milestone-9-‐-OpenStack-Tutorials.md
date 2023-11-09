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

### Tutorial 7: Multi-tenancy

### Tutorial 8: Network

### Tutorial 9: Instance

# Reflection:


