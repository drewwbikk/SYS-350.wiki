## VMWare Installer

Log into `super-ipmiX.cyber.local` with cncs-sysadmin & password from email. (X is assigned super number)

From `\\rackstation2.cyber.local\CYBER-SHARE\ISOS\S22` pull down the VMWareVMVisor installer. On the ipmi interface, use the Remote Control -> Console Redirection java applet to configure virtual storage.

Virtual Media -> Virtual Storage

Select the ISO and then Plug In.

![image](https://user-images.githubusercontent.com/70914096/151005171-2005ffd8-9d6a-482f-a434-f94da14bd9f1.png)

Reboot and hit F11 using the virtual keyboard to get to the boot menu. Pick the UEFI Virtual CDROM and boot to the installer.

There should be no VMFS or claimed partitions, Install ESXi on the smaller of the two drives if
there is a difference between them.

![image](https://user-images.githubusercontent.com/70914096/151005481-d59b0da1-420b-4246-b15f-17273f31c760.png)

Use defaults, set a root password, and install (F11).

![image](https://user-images.githubusercontent.com/70914096/151005574-43e4b914-7be4-43ca-b242-aa9dc3ae3039.png)

When complete, Plug Out the virtual media using Console Redirection.

![image](https://user-images.githubusercontent.com/70914096/151005641-04dfc9cb-30f8-419e-a916-08942113d476.png)

Reboot the machine. Upon startup, it should obtain a DHCP address from Foster. 

## Management Network Configuration

Use F2 to configure network settings, and set the IP address, Foster Gateway, and cyber.local nameservers.

![image](https://user-images.githubusercontent.com/70914096/151005864-6994972b-1636-41b6-8fda-5281d60dd370.png)

![image](https://user-images.githubusercontent.com/70914096/151005898-d5afc0d0-cfe3-4567-ab68-9466d1864a7d.png)

![image](https://user-images.githubusercontent.com/70914096/151005928-f811284b-b8b4-4eb1-9f5c-41f574ca2165.png)

Save and restart the network:

![image](https://user-images.githubusercontent.com/70914096/151006006-79aa35ef-999f-486c-a596-46b1c0febdd3.png)

## Configuring Datastores

There are two physical SSDs on the super. Rename the default datastore to datastore1-superX, where X is the super number.

![image](https://user-images.githubusercontent.com/70914096/151006115-a28ce99e-db3c-401e-ab1b-734ad8f0f302.png)

Add a new Datastore

New VMFS

Name it datastore2-superX and pick the device shown

Select VMFS6

It should look like this when complete:

![image](https://user-images.githubusercontent.com/70914096/151006183-cc4cf97e-0f0a-48ec-b500-2591b48e9327.png)

Create an ISOs directory in datastore2

Upload pfSense and Xubuntu ISOS from `\\rackstation2.cyber.local\CYBER-SHARE\ISOS\S22`

It should look like this when complete:

![image](https://user-images.githubusercontent.com/70914096/151006299-6b971a05-c0d6-47b8-96ed-11742fe06766.png)

## vSwitch Configuration

The default vSwitch (vSwitch0) has one physical uplink and two port groups:

* VM Network (VMs with Foster addresses will live here)
* Management Network (ESXI lives here)

![image](https://user-images.githubusercontent.com/70914096/151006420-12d45f9e-1fd0-4e9a-a4cc-8dc1551b4b31.png)

Create a new switch and call it 350-Internal. Remove the Uplink to make it an internal switch. 

![image](https://user-images.githubusercontent.com/70914096/151006520-1fd94eac-e38e-4296-bc99-bbc14bb15100.png)

Create a portgroup for 350-Internal. Since it does not have an uplink, it is an internal portgroup.

![image](https://user-images.githubusercontent.com/70914096/151006595-ab51457f-0301-46e7-8e3f-5e2cc0e1d9a5.png)

When finished, your switch should look like this:

![image](https://user-images.githubusercontent.com/70914096/151006656-ecc4760e-f6d3-40b0-b577-8bef45361ebc.png)

## pfSense VM

Create a new Virtual Machine for pfSense. 

* ESXi6.5 Compatibility
* Other
* FreeBSD (64-bit)

![image](https://user-images.githubusercontent.com/70914096/151006953-3bd89126-30d2-45e0-acf7-f8d265e236fa.png)

* Located on datastore2
* 2GB RAM
* THIN provision the disk
* 2 Network Cards
    * 1 on VM Network
    * 2 on 350-Internal
* CD Drive points to pfSense ISO file

![image](https://user-images.githubusercontent.com/70914096/151007189-f82d6486-1478-43c4-a559-c0ce2f48acb1.png)

Install pfSense. When rebooting, make sure to disconnect the CD Drive. Take a snapshot called “Base”.

## Firewall Configuration

em0 should pick up a Foster DHCP address.

Set interface IP addresses:

* WAN/em0
    * Static IP of 192.168.3.xx/24 (from Network Assignments) 44
    * Gateway of 192.168.3.250
* LAN/em1
    * Static IP of 10.0.17.2/24
    * No DHCP yet

![image](https://user-images.githubusercontent.com/70914096/151007423-0c483c47-3e9b-4e84-9d09-07f7a81b96dc.png)

## Configure mgmt01

Create a new VM with the following specifications:

* 5GB RAM
* 2 CPU
* 20GB THIN disk
* Put it on VMNetwork for installation

xUbuntu min install, and make accounts generic (champuser). When installation is complete, reboot. Disconnect the CD drive and change the network to 350-Internal. Snapshot as “Base”.

Configure the network to what is shown below.

![image](https://user-images.githubusercontent.com/70914096/151007610-4a0e8022-4bd2-48a5-b72b-062b267949b4.png)

## pfSense GUI Configuration

Browse to the default gateway, and go through the setup wizard (admin/pfsense). Change the following:

* Hostname: pfX (X is super number)
* Domain: yourname.local
* Primary DNS Server: 1.1.1.1
* Uncheck Unblock RFC1918 Private Networks
* Set admin password

Once completed, mgmt01 should be able to ping outside the network.

![image](https://user-images.githubusercontent.com/70914096/151007773-6c00dc6e-c1dc-4255-bbb9-fae1ee3a555a.png)

## Reflection

The toughest part of this Milestone was the beginning: just getting started. I came into this unfamiliar with the environment, and only being an end-user of ESXi and vCenter environments. Creating an ESXi server and deploying VMs like that was very new to me, so finding where to navigate to and just getting an initial feel for the environment was the biggest challenge. To overcome this, I spent some time poking around the different options in my super-ipmiX.cyber.local and in my superX.cyber.local. It helped me familiarize myself with the interfaces so I would be able to complete the Milestone. Also, after deploying a vSwtich, Port Group, or VM once, deploying the next one just got easier, and I was more confident. This milestone was really interesting though, since it introduced me to part of what goes on behind the scenes when setup for SYS-2X5 classes happen (which were some of my favorite classes). The best tip I have is to document login info (securely) so you don’t forget and then get stuck and have to reset a system. Take more snapshots, like with pfSense and mgmt01 so that if something happens, you don’t have to start from scratch. And, if you take a break, make sure to document IN DETAIL exactly where you were so you don’t try to repeat steps when you come back to it. 