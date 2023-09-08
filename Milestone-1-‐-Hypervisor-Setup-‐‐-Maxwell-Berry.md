

### Steps
* The First step I had to take in this lab was to get our USB with ESXI 8 on it and plug it into our Super Micro Servers.
* After I did this I went back to our workstation and plugged in the IP of the Super Micro into a web browser.
* Once I had opened the browser and was at the correct IP, I had to log in to the IPMI using a username and password.
* After successfully logging in, I used the iKVM + F11 to boot from the USB with ESXI on it.
* This is where my troubles started because there was a second ESXI boot on one of my hard drives and ESXI kept booting to the already configured version.
* The way I went about fixing this was to manually go into the server and select boot from drive 2 and from here I was able to log in.
* After ESXI was installed and I went to the correct IP and saw VSphere, I then created a PF sense Firewall VM and a Xubuntu management VM. After these were configured everything had been set up.


### Deliverables
Deliverable 1

![Capture](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/01c0367f-24a3-405a-8ac4-f6d49ca6cfba)

Deliverable 2

![Capture1](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/aa27c9ea-46b8-4061-8da4-e27b28b606c1)

Deliverable 3

![Capture2](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/28047748-2cc0-4e5d-b22e-e6364830d518)

Deliverable 4

![Capture3](https://github.com/Berrym-tech/SYS-350-Enterprise-Virtualization/assets/71224774/e84920d9-b983-4a1d-bf6a-bdee97eb2b23)

