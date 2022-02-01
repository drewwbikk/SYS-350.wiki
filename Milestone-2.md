## Add Server 19 and VCSA ISOs to datastore2

To do this most efficiently, using mgmt01, we will ssh into superX and wget the files directly from the web server into the SSD datastore. To start, edit the hosts file and add your superX IP:

![/etc/hosts with superX added](https://user-images.githubusercontent.com/70914096/151888315-6fb68b7c-cd0d-44a8-a302-b2a09cacb011.png)

Then, navigate to superX on mgmt01 and under the Host -> Manage -> Services Tab.

Enable TSM-SSH by selecting it and clicking "Start."

![enable ssh on esxi](https://user-images.githubusercontent.com/70914096/151888835-372e9f6c-6b74-4c8a-9b59-54d20fa4d947.png)

Then, SSH into superX.

![ssh from mgmt01 into superX](https://user-images.githubusercontent.com/70914096/151888900-951ca227-e469-4cc1-b638-719ef201a040.png)

CD to `/vmfs/volumes/datastore2-superX/`. When you do that, you'll see it's actually a mapped location.

![cd](https://user-images.githubusercontent.com/70914096/151889042-dbb9861a-68e4-4755-8cc5-5601bb56c50d.png)

Use wget to pull the two ISOs you need into the datastore. 

![VCSA wget](https://user-images.githubusercontent.com/70914096/151889153-8e32d000-b5a8-4f32-a4ff-084d3be71bdd.png)

![SRV 2019 wget](https://user-images.githubusercontent.com/70914096/151889200-c4eedd74-c840-40eb-b54f-23a799c031df.png)

## AD-350

Create a new VM called ad350-yourname. Connect it to the VM network for setup. Connect the Windows Server ISO.

Once Windows Server Core 2019 is installed, change the Administrator password, and use the `sconfig` command. Select Option 6 to Download and Install Updates, and search for (A)ll updates. Then, update and repeat until there are no updates left. This will take a considerable amount of time.

![windows update](https://user-images.githubusercontent.com/70914096/151893726-fc17b042-2c9b-44a1-9c81-843a0c85d7dc.png)

Once complete, set updates to Manual.

Set the time zone to Eastern Standard (or whatever time zone you're in).

Install VMWare tools (mount the installer, then `start D:\setup.exe`). Reboot.

Then, use the following command to get a script to install ssh and sysprep:

```powershell
curl https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1 > ssh-prep.ps1
```

Run the script in powershell.

Once the system powers off, change the network to 350-Internal. Change the CD-ROM to Host Device. Then, take a snapshot called base.

Now, set up Networking to the following:

* IP:  10.0.17.4/24
* GW: 10.0.17.2
* Initial DNS: 10.0.17.2
* Hostname: ad350-yourname
* Domain Name: yourname.local

Then, [Install and Configure ADDS](https://github.com/drewwbikk/SYS265/wiki/Initial-Environment-Setup#configure-adds-on-ad01), and add a user called yourname-adm. Add it to the Domain Admins group and the Enterprise Admins group (See [Add Users to a Domain](https://github.com/drewwbikk/SYS265/wiki/Initial-Environment-Setup#add-initial-users-to-domain)).

Use the following command to ensure the DNS Server Feature is installed:

```powershell
Get-WindowsFeature | where {($_.name -like “DNS”)}
```

If it is not installed, install it with this command: 

```powershell
Install-WindowsFeature DNS -IncludeManagementTools
```

The forward lookup zone (called yourname.local) is created when the Forest was created. Create the reverse lookup zone with the following command:

```powershell
Add-DnsServerPrimaryZone -NetworkID 10.0.17.0/24 -ReplicationScope "Forest"
```

Add a DNS Forwarder using the following command:

```powershell
Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
```

Test the DNS Server using the following command:

```powershell
Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "yourname.local"
```

Then, use the following commands to create DNS records:

```powershell
Add-DnsServerResourceRecordA -Name "ad350-yourname" -ZoneName "yourname.local" -IPv4Address "10.0.17.4" -CreatePtr
Add-DnsServerResourceRecordA -Name "mgmt01" -ZoneName "yourname.local" -IPv4Address "10.0.17.100" -CreatePtr
Add-DnsServerResourceRecordA -Name "pf4" -ZoneName "yourname.local" -IPv4Address "10.0.17.2" -CreatePtr
Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "yourname.local" -IPv4Address "10.0.17.3" -CreatePtr
Add-DnsServerResourceRecordA -Name "super4" -ZoneName "yourname.local" -IPv4Address "192.168.3.14"
```

Your DNS zones should look similar to the following when complete:

![dns complete](https://user-images.githubusercontent.com/70914096/151902600-a64fac4f-80cb-4d8e-b862-7c5381f9a7ad.png)

Next, it's time to install and configure DHCP. To start, install the feature using the following commands:

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-service dhcpserver
```

Now, a scope must be created. Use the following commands:

```powershell
Add-DHCPServerv4Scope -Name "Default Scope" -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain andrew.local -DnsServer 10.0.17.4 -Router 10.0.17.2
Add-DhcpServerInDC -DnsName andrew.local -IpAddress 10.0.17.4
```

The DHCP server can be tested using the following commands. Restart the dhcpserver service as well.

![dhcp](https://user-images.githubusercontent.com/70914096/151903847-dfc12e38-2c01-4b48-8059-a7fbbc2f1a21.png)

## vCenter

### Prerequisites:

mgmt01 MUST be able to talk to the domain. Change the IP settings to make 10.0.17.4 the DNS server, and yourname.local as a search domain. 

mgmt01 MUST be able to connect to the internet. 

Ensure that vcenter.yourname.local is in the DNS record.

Set the time server for ad350-yourname to pool.ntp.org using the following commands:

```powershell
net stop w32time
w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org
w32tm /config /reliable:yes
net start w32time
```

Verify using:

```powershell
w32tm /query /source
```

Set the time pool on ESXi to pool.ntp.org as well in Host -> Manage -> System -> Time & date -> Edit NTP Settings. Start the NTP service as well.

### Installing vCenter

Mount the ISO from the CDROM using `sudo mount /dev/cdrom /mnt`

In the mnt directory, perform the following commands:

```
cd vcsa-ui-installer/lin64/
./installer
```

This will open up a GUI installer. 

![installer 0](https://user-images.githubusercontent.com/70914096/151907000-b4134900-d953-4313-8b5d-220263b6d90c.png)

Select Install. Click Next, and accept the EULA and click Next again.

ESXi host is superX.yourname.local

User name and password is the root user for superX. Next.

![installer 1](https://user-images.githubusercontent.com/70914096/151907148-19c06c35-40f4-4a7e-945b-4d2f56ba8591.png)

Click Yes to the Certificate Warning.

VM name should be called vcenter, and set a complex root password. Next.

![installer 2](https://user-images.githubusercontent.com/70914096/151907248-97823d06-1f51-4ba9-a699-b8258f422ea5.png)

Make the Deployment size "Small." Leave storage size default. Next.

![installer 3](https://user-images.githubusercontent.com/70914096/151907319-2a1f88dc-8960-4e7e-98ce-50862c671039.png)

Select datastore 2 and enable thin disk mode. Next.

![installer 4](https://user-images.githubusercontent.com/70914096/151907416-822f97dc-aab6-43c9-b021-ac5b2c17c2c0.png)

(Leave all else default other than below)
Network: 350-Internal
FQDN: vcenter.yourname.local
IP address: 10.0.17.3
Prefix length: 24
Gateway: 10.0.17.2
DNS Server: 10.0.17.4

Click Next. 

![installer 5](https://user-images.githubusercontent.com/70914096/151907562-c7854f62-0024-4aa8-b834-f80f73447312.png)

Verify Settings and click Finish. It will take some time to install. The success message will look like this:

![installer 6](https://user-images.githubusercontent.com/70914096/151908417-6e268c7e-b494-47d0-8a8c-892e28b1d76b.png)

Click Next from the Introduction to Stage 2.

Synchronize time with NTP servers instead of ESXi host, and use pool.ntp.org. Next.

![installer 7](https://user-images.githubusercontent.com/70914096/151908570-590f001b-d72a-4d44-a9f0-39652a0250f1.png)

We're going to create a single sign-on domain.

vsphere.local (default)

Use the same password you used for root earlier. Next.

![installer 8](https://user-images.githubusercontent.com/70914096/151908693-5e40eaea-f210-4298-bdb8-fa42e3fecfac.png)

Uncheck Join CEIP. Next.

Verify settings and click Finish. It will take some time to configure. The success message will look like this: 

![installer 9](https://user-images.githubusercontent.com/70914096/151909609-555e6b8e-5103-4da6-80ff-23ff1858261d.png)

It will automatically redirect you to vCenter. Launch the client and log in with the administrator@vsphere.local credentials. It will bring you to a dashboard similar to:

![landing page](https://user-images.githubusercontent.com/70914096/151909769-59aaa63f-bb43-4688-bf0f-3238befcdb3a.png)

Navigate to the management interface (vcenter.yourname.local:5480) and log in with the root.

Verify the time is working correctly.

Navigate to Update and Check Updates CD ROM + URL.

Sort by release date and select the latest version (7.0.3.00100). Stage and Install. Now is a good time to update vCenter since there is nothing running on vCenter. For vCenter updates, the release should be equal to or newer than the ESXi hosts that it manages. This update will take a VERY, VERY, VERY long time. The success screen will look like this:

![update vcenter](https://user-images.githubusercontent.com/70914096/151913276-6ea3f6ee-5bc1-4402-99bd-276ccdbbc69d.png)

Then, navigate to the normal vSphere client (It may take some time for this to initialize after the update again), and log in with the administrator@vsphere.local creds.

Right-click on vcenter.andrew.local on the sidebar and select New Datacenter. Name it sys350.

### Adding a Host

Right-click on the datacenter and select Add Host (we'll be adding superX). 

Host name is superX.yourname.local.

Use the root and password of superX. Click yes to override the certificate. 

Notice the virtual machines populate in the summary. Click Next.

Skip licensing for now.

Disable lockdown mode. Click Next.

VM Location will go in the datacenter we set up.

Click Finish. 

Now to license ESXi and vCenter: Click Manage your licenses. Enter your vCenter license and call it vcenter-sys350. Click Finish.

Assets -> select your instance. Click Assign License, and choose the license we just entered. 

Add a new license; enter vSphere license. Name it superX license. Finish.

Assets -> Select your superX host. Click Assign License, and choose the license we just entered. 

## SSO Integration

Verify time from ad350-yourname is pulled from pool.ntp.org. 

In vCenter, navigate to Administration -> Single Sign On -> Configuration.

Under Active Directory Domain, click Join AD.

Domain: yourname.local

OU: <leave blank>

Username: your named admin username

Password: your named admin password

Click Join.

![join ad](https://user-images.githubusercontent.com/70914096/151915818-31c21f88-b2b5-47cc-99b1-439d7bde4b2a.png)

Reboot vCenter (this will take some time) using the management interface (5480). Actions -> Reboot -> Yes.

Log back into the vSphere Client. This is what a successful domain join looks like:

![vcenter ad](https://user-images.githubusercontent.com/70914096/151916787-4f33cb3e-fde7-43c4-8439-6ec2a5d4e655.png)

Identity Sources -> Add Identity Source

Identity Source Type: Active Directory (Integrated Windows Authentication)

Domain Name: yourname.local

![new identity source](https://user-images.githubusercontent.com/70914096/151916891-3a61e2a4-a6f8-4ecd-85a6-0e89a018e63a.png)

Click Add. Then, select the identity source and click Set as Default. This makes it so that you don't have to type yourname.local at the end when loging in.

On the sidebar, navigate to Users and Groups -> Groups. Open Administrators, and click Add Members.

Change the domain to yourname.local, and then search for Domain Admins. This will make it so every domain admin on yourname.local is an administrator on vCenter. 

![add group](https://user-images.githubusercontent.com/70914096/151917194-2036e630-cc99-434f-8236-4eb57acd5dde.png)

Now, logout and login as your named domain admin.

![named admin login](https://user-images.githubusercontent.com/70914096/151917333-5b57da9a-44ee-4fd5-8e72-f7556a50c6a8.png)