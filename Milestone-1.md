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
