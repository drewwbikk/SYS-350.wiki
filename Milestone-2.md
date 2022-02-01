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