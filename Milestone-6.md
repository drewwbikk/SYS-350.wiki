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

You should be able to see the new template within the datastore. 

![template in datastore](https://user-images.githubusercontent.com/70914096/156113578-340c441b-41a7-41a1-9cb0-3d387d00d7f6.png)

## Roles

Create a Role-Based Action Control (rbac) folder for three users (alice, bob, and charlie in the example) and a shared-vms folder as shown below. 

![rbac](https://user-images.githubusercontent.com/70914096/156114075-e78b066b-36eb-455b-9918-1cc61bd690ad.png)

Create three AD users (alice, bob, and charlie). Set the passwords and enable the accounts to make sure the passwords don't need to be changed at the first login. 

Create two AD groups:

* sys350-power-user (members are: alice)

* sys350-restricted-user (members are: bob and charlie)

![create groups](https://user-images.githubusercontent.com/70914096/156115615-3d1c1e25-16c4-4f44-aea4-9cc699b9b4db.png)

If you try logging in as one of these new users, you will be denied. 

![login failure](https://user-images.githubusercontent.com/70914096/156115846-8e4d61ba-12b7-46ed-b35d-3fd68705ac71.png)

Adjust the permissions on the alice folder so they look like this:

![alice perms](https://user-images.githubusercontent.com/70914096/156122379-913f8f88-04c3-49e8-b7b8-ba7ba1a314e4.png)

Move one of your VMs to that folder. Then, log in as alice and you'll see that you are limited to the VM placed in the alice folder. 

![alice access](https://user-images.githubusercontent.com/70914096/156122482-208daafe-490b-40ca-8729-ccdb3028455c.png)

Move another VM into the shared-vms folder and assign the following permissions to that folder: 

![perm 1](https://user-images.githubusercontent.com/70914096/156122792-07fae14d-8bcd-4784-874c-43e1f9ef784e.png)

![perm 2](https://user-images.githubusercontent.com/70914096/156122850-98358155-850d-4753-8e95-ec68cbc4bf67.png)

Now, Alice is a power user in that folder, while Bob and Charlie are normal console users. When logging in with Bob, you should see that the Take Snapshot button is grayed out.

![gray snapshot](https://user-images.githubusercontent.com/70914096/156123091-6082171a-d0a5-4dba-a1e6-e88054377600.png)

Now, on your admin account, navigate to Administration -> Roles. Clone the "Virtual Machine console user" role and name it "Virtual Machine console no power user". 

![clone role](https://user-images.githubusercontent.com/70914096/156123893-d95431d5-6362-4d10-8d41-4bceb8f4fb85.png)

Edit the role and select Virtual machine. Remove alll privileges besides "Console interaction". The role should now only have one permission selected:

![role perms](https://user-images.githubusercontent.com/70914096/156124425-5cb81b30-7e42-4ab2-ac4c-7a510044e421.png)

Save the role and change the permissions for the shared-vms folder so that the restricted security group gets this new role. 

![perm role change](https://user-images.githubusercontent.com/70914096/156124566-93807052-5320-4166-b067-1260ced1d59d.png)

Now, when logging into Charlie on vSphere, the options for power on and off should be grayed out. 

![charlie no power](https://user-images.githubusercontent.com/70914096/156124735-31644c54-c07c-4a3a-8ead-bb8b0c39aa83.png)

## Reflection

The hardest part of the lab for me was accessing the SMB share. My Ubuntu install has had issues, and accessing an SMB share was no exception this time. I was able to mount the share to a local folder in the cli, but I couldn't navigate to it through the File Manager. After lots of googling, I tried installing `gvfs-backends`, which is a core package that allows mounting to work properly. 
One part of this lab that I struggled with was the AD security group part. I needed to learn how to create a group using Powershell, which was fine. But, it wouldn't populate into vCenter. I double checked and made sure the scope was correct, and even restarted vCenter. It still wasn't showing up. I then realized that the group/user search function won't search for strings contained in groups, only starting with. I kept searching for 350-... since that was the screenshot in the lab, but the group was named sys350-... Once I typed sys350-... it populated. The other issue I had was while I was trying to figure out what was going wrong with that, I accidentally changed my default login domain for vCenter, so my credentials weren't working. 

NFSv3 is generally not secure. By default, NFSv3 does not use Kerberos authentication, and that leaves communication wide open. NFSv4 does technically require Kerberos authentication for compliance and is now default, but it still can be run without it. However, even with Kerberos authentication, the filesystem can be exposed through a forwarded request to the mountd dameon through portmap dameon by a malicious client. mountd dameon will believe it is received from a valid client and will forward the file handle to the malicious client. Using a VPN can help protect NFS. 