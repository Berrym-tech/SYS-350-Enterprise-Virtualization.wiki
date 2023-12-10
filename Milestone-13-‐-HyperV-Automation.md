# Deliverables

Deliverable 1:

* Get-VM | Select-Object Name, @{Name="IPAddress"; Expression={(Get-VMNetworkAdapter -VMName $_.Name).IPAddresses}}, State

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/10e1c5cf-5b41-4112-a162-a6123f3c8331)

Deliverable 2:

* Get-VM -Name "Rocky-New" | Select-Object Name, State, MemoryAssigned, ProcessorCount, IntegrationServicesVersion, Uptime, Generation, NetworkAdapters

![image](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e0e38ec3-8e1f-4c61-a8b8-3ad57b5f70ac)

Deliverable 3-8

Link to Code:

* https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/blob/088d47f6fc4e336749ed6ff7c9f198338fc1a30d/Hyper-V.ps1

# Link to Demonstration

https://drive.google.com/file/d/1GQBSQhknf62OTE3sSN-_52T3pm4pk5zW/view?usp=drive_link
