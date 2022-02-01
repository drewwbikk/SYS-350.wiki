## Getting Started

Add DNS & PTR entries on ad350 for the following.

* nested1: 10.0.17.20
* nested2: 10.0.17.30
* nested3: 10.0.17.40

<details>
  <summary>Hint</summary>
  
  ```powershell
  Add-DnsServerResourceRecordA -Name "nested1" -ZoneName "yourname.local" -IPv4Address "10.0.17.20" -CreatePtr
  Add-DnsServerResourceRecordA -Name "nested2" -ZoneName "yourname.local" -IPv4Address "10.0.17.30" -CreatePtr
  Add-DnsServerResourceRecordA -Name "nested3" -ZoneName "yourname.local" -IPv4Address "10.0.17.40" -CreatePtr
  ```
</details>

The records should look similar to below:

![dns records](https://user-images.githubusercontent.com/70914096/151996032-31815f06-b6a0-421e-a19e-62870cf3aa44.png)

Using the ESXi Console (vCenter does not currently support this), make sure that pfX, mgmt01, ad350-yourname, and vcenter autostart in that order.

To do this, navigate to Manage -> System -> Autostart. Edit Settings and enable auto start. Then, in order, select each VM and click Enable. This will enable auto start in the correct order for the VMs. 

![autostart](https://user-images.githubusercontent.com/70914096/151998073-fa09007b-e035-4de1-89a3-c05028cb0efc.png)

## ESXi Virtual Appliances

> :bulb: ESXi can be installed as a Virtual Machine, this non-intuitive method is called Nested Virtualization.  We are doing this only to demonstrate what managing multiple hypervisors would look like.  In production, please use real hardware.

To do this most efficiently, we'll be grabbing the OVA from the web server we used previously (192.168.3.110) and deploying it in vCenter. Right-click on the sys350 datacenter and click Deploy OVF Template. 

Paste the URL of the web server's OVA file and click Next. 

![deploy](https://user-images.githubusercontent.com/70914096/151998858-47e6eeee-de6c-4fee-9408-5985c95d3644.png)

Name the VM nested1 and put it in the sys350 datacenter. 

superX is the compute resource.

Select a Thin Provision in datastore2.

![storage details](https://user-images.githubusercontent.com/70914096/151999235-8ec111f8-e456-41d3-86ee-7c038ab1b74a.png)

Pick the 350-Internal Network. 

In Customize Template, use the following options:

Hostname: nested1

IP Address: 10.0.17.20

Netmask: 255.255.255.0

Gateway: 10.0.17.2

DNS: 10.0.17.4

DNS Domain: yourname.local

NTP Servers: pool.ntp.org

Use your ESXi root password (you're setting a password here, it's just easier if it's the same).

![customize template](https://user-images.githubusercontent.com/70914096/152000367-41a38418-c7a9-431c-8c7b-8e0312df2092.png)

Do this two more times, but replacing hostnames and IPs for nested2 and nested3.

To make virtual networking work, we must edit our vSwitch settings to match below:

Security -> Promiscuous mode: Accept

Security -> Forged transmits: Accept

![vswitch](https://user-images.githubusercontent.com/70914096/152001983-49c22ac0-bb36-4c59-b6ad-968ac5d00fb9.png)

## Adding nested1,2,3 to the sys350 datacenter. 

Power on the new VMs, and follow the documentation [here](https://github.com/drewwbikk/SYS-350/wiki/Milestone-2#adding-a-host) for each nested host. Instead of skipping licensing this time, select the license for our superX. Our license should (just barely) cover these new nested hosts. 

When done, it should look like this:

![nested hosts](https://user-images.githubusercontent.com/70914096/152005584-84a1c3b8-39a4-46b9-b5bf-35392c78535d.png)

## VM -> Template -> OVA

Create a new Ubuntu 20.04.3 VM (ISO is in the web server).

* Compute: superX
* Thin provision
* Networking: SYS-350 Internal
* Default Settings
* DHCP Address

Add deployer user and password.

Install open-vm-tools and install perl (if it's not already installed).

Shutdown the VM and disconnect the CD ROM (point to client device). Take a Base snapshot.

### Conversion to a template

Right-click on the powered-off VM and click Template -> Convert to Template.

Then, in the Menu, go to Shortcuts -> Monitoring -> VM Customization Specifications.

Then, use the following customization options:

![vm customizations](https://user-images.githubusercontent.com/70914096/152012390-29b1154a-b8fb-4ef1-8099-641d0a32de23.png)

Now, you can deploy an Ubuntu VM from the template, with the customization options!

The completed task should look like the following:

![ubuntu clone](https://user-images.githubusercontent.com/70914096/152013765-7215bf8f-2056-4179-9795-52b3d76f2c5a.png)

![ubuntu powered on](https://user-images.githubusercontent.com/70914096/152014803-6ccdbc6b-d6df-40c4-a25b-d2dd134c2139.png)

Create a new VM for CentOS (ISO is on web server); convert it to a template; and create VM cusomtizations. Then, deploy the template with a custom IP address. It should look like the following:

![centos clone](https://user-images.githubusercontent.com/70914096/152018105-5db1e253-d376-457a-8044-f3e0c53e2363.png)

![centos powered on](https://user-images.githubusercontent.com/70914096/152018545-d37f0efc-c3f6-4ac6-8fc2-2917c4b05e3c.png)

## Folders

You can create a folder structure in vSphere to help organize your systems and templates. Use VM and Template Folder. See below for reference:

![vsphere folders](https://user-images.githubusercontent.com/70914096/152019535-433f615b-38a9-4b72-9932-a2610b7339a7.png)