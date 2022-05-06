## Installing Windows on super

Insert a bootable USB with Windows install into your super. 

Navigate to super-ipmi4.cyber.local, log in with your username and password, power down the machine, and power back on.

Select Windows Server 2019 Datacenter (Desktop Experience). 

Make sure to delete all partitions. Then, start the installation.

![image](https://user-images.githubusercontent.com/70914096/162983119-ea2d0a34-c8bc-47fa-8fcb-aa4e755c7adc.png)

Once Windows Server is installed, enable Remote Desktop, and change the hostname to superX.

Then, add the HyperV role through the Add Roles and Features Wizard. Select Ethernet 8 as the virtual switch. Configure the second drive for ISO and VM storage.

![image](https://user-images.githubusercontent.com/70914096/165320265-23859ec8-5515-4624-99ab-5c49bc525233.png)

Download the Windows Admin Center [here](https://aka.ms/WACDownload) and install it.

![image](https://user-images.githubusercontent.com/70914096/167159125-b6d2e5db-3a04-4ee3-aef1-a74830f3318b.png)

It will finish and give you the URL to connect to.

![image](https://user-images.githubusercontent.com/70914096/167159377-a8519494-058a-4a5e-80d3-1b2d9533c298.png)

Navigate to your https://superX.cyber.local:443. Log in with the local Administrator account and password.

## Networking

Open the Hyper-V Manager and then open the Virtual Switch Manager. Select New virtual network switch, Internal, name it LAN-Internal.

![image](https://user-images.githubusercontent.com/70914096/167172063-941ec567-6c3a-41b9-bfc3-ef7084c78ff4.png)

Note: Make sure HyperV-WAN switch is connected to the correct Ethernet network connection, and that Allow management operating system to share this network adapter is checked.

## Firewall configuration

Next, add a new virtual pfsense machine with the following settings:

![image](https://user-images.githubusercontent.com/70914096/167165700-5d681ccd-ed6c-44f1-9ac7-9eea49d88064.png)

Make sure it has one network adapter connected to the WAN switch, and one network adapter connected to LAN-Internal.

Power it on and install pfsense. Once installation is finished, disconnect the DVD drive.

Assign hm0 to the WAN and hm1 to the LAN. hm0 should automatically pick up a foster DHCP address.

Set interface IP addresses:

* WAN/em0
    * Static IP of 192.168.3.xx/24 (from Network Assignments) 44
    * Gateway of 192.168.3.250
* LAN/em1
    * Static IP of 10.0.5.2/24
    * Configure DHCP server: range can be 20-40.

![image](https://user-images.githubusercontent.com/70914096/167173945-8d2f318c-5ba7-4ed7-995d-2060f6a48c6f.png)

## Deploy a virtual machine

[Download a Windows 11 Hyper-V Virtual Machine](https://developer.microsoft.com/en-us/windows/downloads/virtual-machines/)

![image](https://user-images.githubusercontent.com/70914096/167174295-1a17f4bc-8afc-47f6-87ff-2181b6646b59.png)

Copy the zip into your VMs folder and extract.

Then, in the Hyper-V Manager, select Import Virtual Machine, and select the Virtual Machines folder inside the extracted zip folder to import.

![image](https://user-images.githubusercontent.com/70914096/167181355-2595cc62-2e8a-48c4-96fe-1cd8513577f4.png)

![image](https://user-images.githubusercontent.com/70914096/167181381-9b35b079-f43b-435e-b5ec-15ba078d901b.png)

Select the Virtual Machine, and register in-place.

Then, edit the settings so that the network adapter is connected to LAN-Internal. Power on the VM.

When the VM powers on and logs in, browse to the default gateway (https://10.0.5.2), and go through the setup wizard (admin/pfsense). Change the following:

* Hostname: fw-superX (X is super number)
* Domain: yourname.local
* Primary DNS Server: 1.1.1.1
* Uncheck Unblock RFC1918 Private Networks
* Set admin password

Once completed, VMs should be able to ping outside the network. Verify network configuration and connectivity:

![image](https://user-images.githubusercontent.com/70914096/167182842-f14caff4-08dd-4964-9bd5-4873dc6a860c.png)

## Reflection

The hardest part of this milestone was configuring the virtual switches and getting the networking to work. I created the vSwitch to be used for the external network, and then an internal network. Once I did that, however, the server lost connection to the internet. After deleting and redoing the virtual switches, I found that the network adapter the external vSwitch was pointing to was not the correct network adapter. Once I switched that, network connectivity resumed. Then, figuring out what to put in the firewall VM was tricky, too. I then figured out to just go back to Milestone 1 and look at how it was configured for ESXi, and than I just translated those steps to work with the Hyper-V setup. Network connectivity worked on the firewall, and then once the Windows VM was deployed and I finished configuration of pfsense in the GUI, network connectivity worked for the Windows VM as well.