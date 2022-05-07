## Parent disk

Create an ubuntu-21.10-base virtual machine and prepare it for cloning.  
* VM Generation: 1
* Network: HyperV-WAN
* At least 2GiB ram

Reboot the VM (eject the ISO) and download and run [this script](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) with sudo.

Then, power off the VM and create a checkpoint.

![image](https://user-images.githubusercontent.com/70914096/167198547-5a3369f3-2e15-40de-8c73-d533aafa79c4.png)

Experiment with the VM by powering it on, creating a file on the desktop, and then restoring the checkpoint. When the VM powers back on, the file should be gone. 

Find the VHDX file for the ubuntu in your VMs folder, and give it Read-only permissions.

![image](https://user-images.githubusercontent.com/70914096/167199634-a2688b02-e14b-439b-b8b1-0da237d59e0a.png)

## Child disk

In the Hyper-V Manager, select New -> Hard Disk...

Select VHDX format. Select Differencing type. 

![image](https://user-images.githubusercontent.com/70914096/167200883-e719060a-304b-4e7b-83e4-03cebf1e2a5d.png)

![image](https://user-images.githubusercontent.com/70914096/167200959-93977aee-10d9-4ad0-b8d3-2699ec462a26.png)

Finish. 

Then, create a new vm called sonofubuntu that uses the difference disk.

![image](https://user-images.githubusercontent.com/70914096/167201203-ed4cd845-90a3-4d69-8b0c-35c1e2d7257e.png)

Here, you can see sonofubuntu running as well as the attribute differences of the VHDX file.

![image](https://user-images.githubusercontent.com/70914096/167201530-6b476d9a-2d52-4611-a073-07dd98f64084.png)

## Automation

Automation of Hyper-V can be achieved via PowerShell. Use the following command to show all of the commands in the Hyper-V module:

```powershell
Get-Command -Module hyper-v | Out-GridView
```

Here are some commands for basic VM operations:

#### Stop a VM

```powershell
Stop-VM -Name <virtual machine name>
```

Ex:

```powershell
Stop-VM -Name "sonofubuntu"
```

#### Take a Checkpoint

```powershell
Get-VM -Name <VM Name> | Checkpoint-VM -SnapshotName <name for snapshot>
```

Ex:

```powershell
Get-VM -Name "sonofubuntu" | Checkpoint-VM -SnapshotName "snapshot1"
```

#### Start a VM

```powershell
Start-VM -Name <virtual machine name>
```

Ex:

```powershell
Start-VM -Name "sonofubuntu"
```

#### Switch a VM Network adapter

```powershell
Get-VMNetworkAdapter -VMName <virtual machine name> | Connect-VMNetworkAdapter -SwitchName <switch name>
```

Ex:

```powershell
Get-VMNetworkAdapter -VMName "sonofubuntu" | Connect-VMNetworkAdapter -SwitchName "LAN-Internal"
```

### Automated linked-clone creation

First, let's create a new Base VM using a CentOS 7 ISO. 

![image](https://user-images.githubusercontent.com/70914096/167206253-5c73f68a-fe4d-4165-87d3-40ebdb1b3038.png)

From here, we'll use PowerShell to create the checkpoint and create the linked-clone. 

```powershell
Get-VM -Name "centos7-base" | Checkpoint-VM -SnapshotName "base"
Set-ItemProperty -Path F:\VMs\centos7-base.vhdx -Name IsReadOnly -Value $true
NewItem -Path "F:\VMs\" -Name "sonofcentos" -ItemType "directory" # Optional to create directory first. Next command will automatically create dir if it doesn't exist.
New-VHD -ParentPath F:\VMs\centos7-base.vhdx -Path F:\VMs\sonofcentos\sonofcentos.vhdx -Differencing
New-VM -Name "sonofcentos" -MemoryStartupBytes 2GB -VHDPath F:\VMs\sonofcentos\sonofcentos.vhdx -Generation 1 -SwitchName HyperV-WAN
```

You should see in the virtual hard disk properties that the disk is a differencing type with the parent drive being the centos parent.

![image](https://user-images.githubusercontent.com/70914096/167237514-6fed85d7-1ae0-488a-acfe-9b60735321a0.png)

## Reflection

Personally, I thought that automation in PowerShell was much easier and more straightforward than it was with vSphere and using pyvmomi. I already enjoy PowerShell as a scripting language, and having that knowledge already helped make figuring out how to build commands much easier. Documentation for PowerShell and Hyper-V is also much more detailed, and commands are all centralized in one module.