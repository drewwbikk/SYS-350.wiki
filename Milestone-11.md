## Installing Windows on super

Insert a bootable USB with Windows install into your super. 

Navigate to super-ipmi4.cyber.local, log in with your username and password, power down the machine, and power back on.

Select Windows Server 2019 Datacenter (Desktop Experience). 

Make sure to delete all partitions. Then, start the installation.

![image](https://user-images.githubusercontent.com/70914096/162983119-ea2d0a34-c8bc-47fa-8fcb-aa4e755c7adc.png)

Once Windows Server is installed, enable Remote Desktop, and change the hostname to superX.

Then, add the HyperV role through the Add Roles and Features Wizard. Select Ethernet 8 as the virtual switch. Configure the second drive for ISO and VM storage.

![image](https://user-images.githubusercontent.com/70914096/165320265-23859ec8-5515-4624-99ab-5c49bc525233.png)

Open the Hyper-V Manager and then open the Virtual Switch Manager. Select New virtual network switch, Internal, name it LAN-Internal. Add a second Internal switch named nat. 

![image](https://user-images.githubusercontent.com/70914096/165322749-df088edd-883b-4f05-8fc3-93359cded43f.png)


