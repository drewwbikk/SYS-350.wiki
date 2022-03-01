## Mount the SMB Share. 

Run the following command to enable the use of SMB in the File Manager: 

```
sudo apt install gvfs-backends
```

Then, in File Manager, navigate to `smb://192.168.3.10`. Login with your superX username and password that was used for super-ipmiX.

Once logged in, navigate to your superX folder. Create a test folder with a test file in it. 

![test folder and file created](https://user-images.githubusercontent.com/70914096/156109439-b2588d29-21b9-4f52-95db-df76649c5523.png)

## NFS Share

To add an NFS share, right click on your superX host in vSphere, and then select Storage -> Add Datastore. 

Select NFS as the Type. For the version, use Version 3. For the Name and configuration, follow the image below, with your superX. 

![nfs config](https://user-images.githubusercontent.com/70914096/156110866-6cbfeabc-4df8-45e6-b35d-c6ae4099ef40.png)

Then, you should be able to see the properties of your NFS share. 

![nfs properties](https://user-images.githubusercontent.com/70914096/156110947-ed35bc93-42b6-47d4-85c3-e8b0c62e2365.png)

Now, right-click on your superX host and select Deploy OVF Template. Deploy the following template: `http://192.168.3.110/ova/xubuntu.21.10.2022.base.ova`

Make sure to select Thin Provision, and your new NFS datastore for storage options.

![select storage options](https://user-images.githubusercontent.com/70914096/156112349-40f02e13-63cb-4087-824c-cbd6ad33a901.png)

Select 350-Internal as the destination network. Then, click Finish. 

