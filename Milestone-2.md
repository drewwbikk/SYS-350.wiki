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

SCREENSHOT


[Configure ADDS](https://github.com/drewwbikk/SYS265/wiki/Initial-Environment-Setup#configure-adds-on-ad01)

[Add Users to a Domain](https://github.com/drewwbikk/SYS265/wiki/Initial-Environment-Setup#add-initial-users-to-domain)

[Configure DNS in ADDS](https://github.com/drewwbikk/SYS265/wiki/Initial-Environment-Setup#configure-dns)