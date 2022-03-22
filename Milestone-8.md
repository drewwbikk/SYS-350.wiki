## How to Restart GUI Process

```
sudo systemctl restart snap.microstack.horizon-uwsgi 
sudo systemctl restart snap.microstack.*
```

## 2. Components

### Using the CLI

The following command will list all launched instances:

```
microstack.openstack server list --all-projects
```

Example output:

```
+--------------------------------------+------+--------+----------------------------------+--------+---------+
| ID                                   | Name | Status | Networks                         | Image  | Flavor  |
+--------------------------------------+------+--------+----------------------------------+--------+---------+
| 39aa1721-d277-410c-b20d-a75988db0f8d | test | ACTIVE | test=192.168.222.4, 10.20.20.104 | cirros | m1.tiny |
+--------------------------------------+------+--------+----------------------------------+--------+---------+
```

Create an alias for `microstack.openstack` command for `openstack`, to simplify commands:

```
sudo snap alias microstack.openstack openstack
```

Now, you should be able to use `openstack` in place of `microstack.openstack`

```
openstack server list --all-projects
```

The command should provide the same output as if you were using `microstack.openstack` (see above). 

### Interacting with the SQL database

Obtain the `root` password:

```
sudo snap get microstack config.credentials.mysql-root-password
```

Then, connect to the MySQL interface using the obtained credentials:

```
sudo microstack.mysql -u root -p
```

Then, you can use regular MySQL commands.

```
mysql> show databases;
```

To disconnect from MySQL, type `exit`.

### Interact with message queue service

MicroStack integrates with the RabbitMQ client. Use regular `rabbitmqctl` commands with the `microstack.` prefix.

```
sudo microstack.rabbitmqctl list_queues
```

The MicroStack snap also provides other useful commands. Type `microstack.` and press `TAB` to display the full list.

### Log into the OpenStack dashboard

Obtain the admin password:

```
sudo snap get microstack config.credentials.keystone-password
```

Visit https://10.20.20.1, and log in using the obtained credentials.

From the admin drop-down menu, select OpenStack RC File to download the RC file that will be used to set up the OpenStack client.

![image](https://user-images.githubusercontent.com/70914096/157276254-489fdf6e-ab21-4881-9294-b123dbd3c940.png)

### Setup the OpenStack client

Remove the openstack alias:

```
sudo snap unalias openstack
```

Then, install the OpenStack client:

```
sudo snap install openstackclients
```

When the installation is completed, the following message will be displayed:

```
openstackclients (xena/stable) xena from Canonical✓ installed
```

Set the source variable to the rc file downloaded:

```
source ~/Downloads/admin-openrc.sh
```

Use the admin password found when logging into the dashboard.

You can now use the OpenStack client to interact with your OpenStack cloud. For example, to list all launched instances, run:

```
openstack --insecure server list
```

> :bulb: By default, MicroStack uses a self-signed certificate. To avoid errors when running `openstack` commands, append the `--insecure` flag that disables certificate validation.

## 3. Services

### List OpenStack services

To list all registered OpenStack services, execute the following command:

```
openstack --insecure catalog list
```

Sample output:

```
+-----------+-----------+----------------------------------------------------------------------------+
| Name      | Type      | Endpoints                                                                  |
+-----------+-----------+----------------------------------------------------------------------------+
| placement | placement | microstack                                                                 |
|           |           |   internal: https://192.168.1.241:8778                                     |
|           |           | microstack                                                                 |
|           |           |   public: https://192.168.1.241:8778                                       |
|           |           | microstack                                                                 |
|           |           |   admin: https://192.168.1.241:8778                                        |
|           |           |                                                                            |
| glance    | image     | microstack                                                                 |
|           |           |   admin: https://192.168.1.241:9292                                        |
|           |           | microstack                                                                 |
|           |           |   public: https://192.168.1.241:9292                                       |
|           |           | microstack                                                                 |
|           |           |   internal: https://192.168.1.241:9292                                     |
|           |           |                                                                            |
| cinderv2  | volumev2  | microstack                                                                 |
|           |           |   public: https://192.168.1.241:8776/v2/baa2716d319545cbaf7a64754ffd0b5d   |
|           |           | microstack                                                                 |
|           |           |   admin: https://192.168.1.241:8776/v2/baa2716d319545cbaf7a64754ffd0b5d    |
|           |           | microstack                                                                 |
|           |           |   internal: https://192.168.1.241:8776/v2/baa2716d319545cbaf7a64754ffd0b5d |
|           |           |                                                                            |
| keystone  | identity  | microstack                                                                 |
|           |           |   public: https://192.168.1.241:5000/v3/                                   |
|           |           | microstack                                                                 |
|           |           |   internal: https://192.168.1.241:5000/v3/                                 |
|           |           | microstack                                                                 |
|           |           |   admin: https://192.168.1.241:5000/v3/                                    |
|           |           |                                                                            |
| neutron   | network   | microstack                                                                 |
|           |           |   public: https://192.168.1.241:9696                                       |
|           |           | microstack                                                                 |
|           |           |   internal: https://192.168.1.241:9696                                     |
|           |           | microstack                                                                 |
|           |           |   admin: https://192.168.1.241:9696                                        |
|           |           |                                                                            |
| cinderv3  | volumev3  | microstack                                                                 |
|           |           |   public: https://192.168.1.241:8776/v3/baa2716d319545cbaf7a64754ffd0b5d   |
|           |           | microstack                                                                 |
|           |           |   internal: https://192.168.1.241:8776/v3/baa2716d319545cbaf7a64754ffd0b5d |
|           |           | microstack                                                                 |
|           |           |   admin: https://192.168.1.241:8776/v3/baa2716d319545cbaf7a64754ffd0b5d    |
|           |           |                                                                            |
| nova      | compute   | microstack                                                                 |
|           |           |   internal: https://192.168.1.241:8774/v2.1                                |
|           |           | microstack                                                                 |
|           |           |   admin: https://192.168.1.241:8774/v2.1                                   |
|           |           | microstack                                                                 |
|           |           |   public: https://192.168.1.241:8774/v2.1                                  |
|           |           |                                                                            |
+-----------+-----------+----------------------------------------------------------------------------+
```

* `internal` provides access for other OpenStack services
* `admin` provides access for the `admin` project
* `public` provides access for other projects

### Explore the Keystone service

List all users created by Keystone with the following command:

```
openstack --insecure user list
```

Sample output:

```
+----------------------------------+-----------+
| ID                               | Name      |
+----------------------------------+-----------+
| 06759a86b2d8428bb6f7ae958224c8b3 | admin     |
| 833dfc7a63ca4a13a0edfdd61b728731 | placement |
| 4108fa4e3b2444c0942870e5e6f60d2e | nova      |
| 45e3dd9497834682aa2b7114133a7884 | neutron   |
| a5b993f5301f4152a2b36012239226c4 | glance    |
| 3a20530c18ae41b481187a16c9efff19 | cinder    |
+----------------------------------+-----------+
```

### Explore the Glance service

List all images uploaded to Glance with the following command:

```
openstack --insecure image list
```

Sample output:

```
+--------------------------------------+--------+--------+
| ID                                   | Name   | Status |
+--------------------------------------+--------+--------+
| 18fd0aef-86e0-4d97-82e0-94bcc13fccf5 | cirros | active |
+--------------------------------------+--------+--------+
```

### Explore the Neutron service

List all virtual networks created by Neutron with the following command:

```
openstack --insecure network list
```

Sample output:

```
+--------------------------------------+----------+--------------------------------------+
| ID                                   | Name     | Subnets                              |
+--------------------------------------+----------+--------------------------------------+
| 56918678-fc71-425d-ab66-1286ae8403c5 | external | 68defc23-74f9-4cc6-aee1-4f0372b83b65 |
| 6717219c-233b-41cd-baf9-6df94a2fd264 | test     | 52fb9f73-60e9-4aea-9c38-a5b1a225c11f |
+--------------------------------------+----------+--------------------------------------+
```

### Explore the Nova service

List all hypervisors managed by Nova with the following command:

```
openstack --insecure hypervisor list
```

Sample output:

```
+----+---------------------+-----------------+---------------+-------+
| ID | Hypervisor Hostname | Hypervisor Type | Host IP       | State |
+----+---------------------+-----------------+---------------+-------+
|  1 | asus4               | QEMU            | 192.168.1.241 | up    |
+----+---------------------+-----------------+---------------+-------+
```

### Explore the Cinder service

List all volumes created by Cinder with the following command:

```
openstack --insecure volume list
```

Sample output:

```

```

(Cinder hasn't created any volumes yet.) 

## 4. Dashboard

### Change admin user password

First, log into the Dashboard at `https://10.20.20.1` with the `admin` user and password. The Dashboard should look like the following:

![image](https://user-images.githubusercontent.com/70914096/157279510-51ef2fe5-9317-468b-8748-c1994bd996e8.png)

Navigate to the settings from the user dropdown in the top right corner; then click Change Password.

![image](https://user-images.githubusercontent.com/70914096/157280598-5013835d-4a55-40ef-9f77-fb53b8160f2f.png)

Once you've changed your password, log into the Dashboard with your new password. You'll also have to log into the OpenStack client with the new password (`source ~/Downloads/admin-openrc.sh`).

### Navigate through the Project menu

The Project menu on the left is grouped into four sections:

* **API Access** provides information about API endpoints of OpenStack services.

* **Compute** provides access to project compute resources, such as instances.

* **Volumes** provides access to project storage resources, such as persistent block storage volumes.

* **Network** provides access to project network resources, such as virtual networks.

For example, to list all running instances inside of the `admin` project, navigate to Project -> Compute -> Instances:

![image](https://user-images.githubusercontent.com/70914096/157281365-c266ed26-4b19-4182-9912-b805ff884704.png)

### Navigate through the Admin menu

The Admin menu on the left is grouped into five sections:

* **Overview** displays usage metrics across all projects.

* **Compute** provides access to global compute resources, such as hypervisors.

* **Volume** provides access to global storage resources, such as volume types.

* **Network** provides access to global network resources, such as RBAC policies.

* **System** provides access to global settings, such as quotas.

For example, to list all hypervisors, navigate to Admin -> Compute -> Hypervisors:

![image](https://user-images.githubusercontent.com/70914096/157281688-079aedf1-65f4-4c6b-97bd-34c85f9455d0.png)

### Navigate through the Identity menu

The Identity menu on the left is grouped into five sections:

* **Projects** provides access to project accounts.

* **Users** provides access to user accounts.

* **Groups** provides access to user groups.

* **Roles** provides access to user roles.

* **Application Credentials** provides access to application credentials.

For example, to list all user accounts, navigate to Identity -> Users:

![image](https://user-images.githubusercontent.com/70914096/157281858-b7edacf9-1690-482c-b924-8b3af9664ecc.png)

## 5. Templates

### Manage images

Images are templates for creating instances. They contain the guest OS and are customized by `cloud-init` during the provisioning process. 

Download [Ubuntu 20.04](https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64-disk-kvm.img?_ga=2.210182741.176890916.1646751825-485692617.1646751825) and [Ubuntu 18.04](https://cloud-images.ubuntu.com/bionic/current/bionic-server-cloudimg-amd64.img?_ga=2.247877447.176890916.1646751825-485692617.1646751825) to your workstation.

Use the OpenStack Client to upload the images to Glance:

```
openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --public 20.04
```

Output:

```
+------------------+-------------------------------------------------------------------------------------------------------------------------------------------+
| Field            | Value                                                                                                                                     |
+------------------+-------------------------------------------------------------------------------------------------------------------------------------------+
| container_format | bare                                                                                                                                      |
| created_at       | 2022-03-08T16:35:08Z                                                                                                                      |
| disk_format      | qcow2                                                                                                                                     |
| file             | /v2/images/f2c89859-b5f7-45c0-910e-7dae05b18ea6/file                                                                                      |
| id               | f2c89859-b5f7-45c0-910e-7dae05b18ea6                                                                                                      |
| min_disk         | 8                                                                                                                                         |
| min_ram          | 512                                                                                                                                       |
| name             | 20.04                                                                                                                                     |
| owner            | baa2716d319545cbaf7a64754ffd0b5d                                                                                                          |
| properties       | os_hidden='False', owner_specified.openstack.md5='', owner_specified.openstack.object='images/20.04', owner_specified.openstack.sha256='' |
| protected        | False                                                                                                                                     |
| schema           | /v2/schemas/image                                                                                                                         |
| status           | queued                                                                                                                                    |
| tags             |                                                                                                                                           |
| updated_at       | 2022-03-08T16:35:08Z                                                                                                                      |
| visibility       | public                                                                                                                                    |
+------------------+-------------------------------------------------------------------------------------------------------------------------------------------+
```

```
openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/bionic-server-cloudimg-amd64.img --private 18.04
```

Output:

```
+------------------+-------------------------------------------------------------------------------------------------------------------------------------------+
| Field            | Value                                                                                                                                     |
+------------------+-------------------------------------------------------------------------------------------------------------------------------------------+
| container_format | bare                                                                                                                                      |
| created_at       | 2022-03-08T16:36:24Z                                                                                                                      |
| disk_format      | qcow2                                                                                                                                     |
| file             | /v2/images/f3795f8f-eeee-4fb7-9ade-7e3dc0397ce5/file                                                                                      |
| id               | f3795f8f-eeee-4fb7-9ade-7e3dc0397ce5                                                                                                      |
| min_disk         | 8                                                                                                                                         |
| min_ram          | 512                                                                                                                                       |
| name             | 18.04                                                                                                                                     |
| owner            | baa2716d319545cbaf7a64754ffd0b5d                                                                                                          |
| properties       | os_hidden='False', owner_specified.openstack.md5='', owner_specified.openstack.object='images/18.04', owner_specified.openstack.sha256='' |
| protected        | False                                                                                                                                     |
| schema           | /v2/schemas/image                                                                                                                         |
| status           | queued                                                                                                                                    |
| tags             |                                                                                                                                           |
| updated_at       | 2022-03-08T16:36:24Z                                                                                                                      |
| visibility       | private                                                                                                                                   |
+------------------+-------------------------------------------------------------------------------------------------------------------------------------------+
```

To list all images, use the following command:

```
openstack --insecure image list
```

Sample output:

```
+--------------------------------------+--------+--------+
| ID                                   | Name   | Status |
+--------------------------------------+--------+--------+
| f3795f8f-eeee-4fb7-9ade-7e3dc0397ce5 | 18.04  | active |
| f2c89859-b5f7-45c0-910e-7dae05b18ea6 | 20.04  | active |
| 18fd0aef-86e0-4d97-82e0-94bcc13fccf5 | cirros | active |
+--------------------------------------+--------+--------+
```

Manage instances through the dashboard through Admin -> Compute -> Images.

![image](https://user-images.githubusercontent.com/70914096/157283397-57d102d8-b319-4a34-88cb-5ccd43d7912a.png)

### Manage flavors

Flavors are other templates for creating instances in OpenStack. They define the size of virtual resources attached to the instance by default during the provisioning process.

To create a flavor, use the following command:

```
openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor
```

Sample output:

```
+----------------------------+--------------------------------------+
| Field                      | Value                                |
+----------------------------+--------------------------------------+
| OS-FLV-DISABLED:disabled   | False                                |
| OS-FLV-EXT-DATA:ephemeral  | 0                                    |
| description                | None                                 |
| disk                       | 10                                   |
| id                         | 6c5bc501-3ff5-4368-ab1f-eed486c022ba |
| name                       | myflavor                             |
| os-flavor-access:is_public | True                                 |
| properties                 |                                      |
| ram                        | 1024                                 |
| rxtx_factor                | 1.0                                  |
| swap                       |                                      |
| vcpus                      | 1                                    |
+----------------------------+--------------------------------------+
```

To list all flavors, use the following command:

```
openstack --insecure flavor list
```

Sample output:

```
+--------------------------------------+-----------+-------+------+-----------+-------+-----------+
| ID                                   | Name      |   RAM | Disk | Ephemeral | VCPUs | Is Public |
+--------------------------------------+-----------+-------+------+-----------+-------+-----------+
| 1                                    | m1.tiny   |   512 |    1 |         0 |     1 | True      |
| 2                                    | m1.small  |  2048 |   20 |         0 |     1 | True      |
| 3                                    | m1.medium |  4096 |   20 |         0 |     2 | True      |
| 4                                    | m1.large  |  8192 |   20 |         0 |     4 | True      |
| 5                                    | m1.xlarge | 16384 |   20 |         0 |     8 | True      |
| 6c5bc501-3ff5-4368-ab1f-eed486c022ba | myflavor  |  1024 |   10 |         0 |     1 | True      |
+--------------------------------------+-----------+-------+------+-----------+-------+-----------+
```

Navigate to Admin -> Compute -> Flavors to manage flavors on the dashboard.

![image](https://user-images.githubusercontent.com/70914096/157283937-5aba3ee1-4902-4277-afa6-4ea01068b144.png)

## 6. Identities

### Manage domains

To create a new domain, use the following command:

```
openstack --insecure domain create --description "My domain" mydomain
```

To list all domains, use the following command:

```
openstack --insecure domain list
```

Sample output:

```
+----------------------------------+----------+---------+--------------------+
| ID                               | Name     | Enabled | Description        |
+----------------------------------+----------+---------+--------------------+
| 943314d05bfc4810834271fb1e50f483 | mydomain | True    | My domain          |
| default                          | Default  | True    | The default domain |
+----------------------------------+----------+---------+--------------------+
```

To create the admin user and manage its identities, use the following commands:

```
openstack --insecure user create --domain mydomain --password admin admin
openstack --insecure role add --domain mydomain --user-domain mydomain --user admin admin
```

Multi-domain support is disabled by default. Enable it with the following commands:

```
sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF
OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True
EOF
sudo snap restart microstack.horizon-uwsgi
```

Log into the dashboard with `admin` and `mydomain` (password is `admin`). You will receive some errors since no projects have been created yet. Ignore those. 

### Manage roles

To create the member role, use the following command:

```
openstack --insecure role create _member_
```

To list all roles, use the following command:

```
openstack --insecure role list
```

Sample output:

```
+----------------------------------+----------+
| ID                               | Name     |
+----------------------------------+----------+
| 0e815c1f12fd48e790b91b18126d55de | admin    |
| 379ab3c26400407f88022dd8c9e915c9 | reader   |
| 4d445af188d74175ace7b4fab04adaa5 | member   |
| b57987309fe947cd8ae554823058c5f3 | _member_ |
+----------------------------------+----------+
```

To manage roles through the dashboard, navigate to Identity -> Roles. 

![image](https://user-images.githubusercontent.com/70914096/157286178-6100c807-3a9c-42a6-bdde-b41c06a37836.png)

### Manage projects

To create a project, use the following command:

```
openstack --insecure project create --domain mydomain myproject
```

To list all projects, use the following command:

```
openstack --insecure project list --domain mydomain
```

Sample output:

```
+----------------------------------+-----------+
| ID                               | Name      |
+----------------------------------+-----------+
| 96f2ab52bdbd4fe380499873faa4c513 | myproject |
+----------------------------------+-----------+
```

Manage projects through the dashboard by navigating to Identity -> Projects.

![image](https://user-images.githubusercontent.com/70914096/157286668-2dc3d91d-8b12-492e-94ed-9d7a08dd2abb.png)

### Manage users and groups

To create a user, use the following command:

```
openstack --insecure user create --domain mydomain --password mypassword myuser
```

To list all users, use the following command:

```
openstack --insecure user list --domain mydomain
```

Sample output:

```
+----------------------------------+--------+
| ID                               | Name   |
+----------------------------------+--------+
| 2669ce1ba188486cb098d89a3bd47f2d | admin  |
| 45cc2363bb2c49a68067f1b417018b4b | myuser |
+----------------------------------+--------+
```

To create a group, use the following command:

```
openstack --insecure group create --domain mydomain mygroup
```

To list all groups, use the following command:

```
openstack --insecure group list --domain mydomain
```

Sample output:

```
+----------------------------------+---------+
| ID                               | Name    |
+----------------------------------+---------+
| 4391514c8bb14e1e9dcaaab74af66a13 | mygroup |
+----------------------------------+---------+
```

To manage users and groups through the dashboard, navigate to Identity -> Users and Identity -> Groups.

![image](https://user-images.githubusercontent.com/70914096/157287220-503ae244-43c9-4859-af32-1e607da576aa.png)

![image](https://user-images.githubusercontent.com/70914096/157287257-8445549a-9744-40e0-b17c-b4385d2299d3.png)

### Manage membership and assignments

To add a user to a group, use the following command:

```
openstack --insecure group add user --group-domain mydomain --user-domain mydomain mygroup myuser
```

To assign a role to a group, use the following command:

```
openstack --insecure role add --project myproject --project-domain mydomain --group mygroup member
```

To manage memberships through the dashboard, navigate to Identity -> Groups, and click Manage Members.

![image](https://user-images.githubusercontent.com/70914096/157287694-68bf60ff-b371-46cc-9ae8-2b00e6756e82.png)

To manage assignments through the dashboard, navigate to Identity -> Projects. Then, under Actions, click Manage Members.

![image](https://user-images.githubusercontent.com/70914096/157287830-cedc05ca-e28a-431a-a3ac-cd9b760a5361.png)

### Finish setting up admin user

To assign roles, use the following commands:

```
openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member
openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin
```

Log out and in to the dashboard. You are now able to see the Project tab in the menu. Download the OpenStack RC file.

Change the name of the file:

```
mv ~/Downloads/myproject-openrc.sh ~/Downloads/admin-openrc.sh
```

To set up the OpenStack client, open a new terminal window, and execute the following command:

```
source ~/Downloads/admin-openrc.sh
```

You can now use the OpenStack client to interact with the cloud as `admin` from `mydomain`.

For example, list all launched instances:

```
openstack --insecure server list
```

There should be no output, since there are no launched instances.

## 7. Multi-tenancy

### Enable multi-tenancy

Enabling multi-tenancy usually involves creating multiple domains and assigning one domain for every organization. Inside of those domains, multiple projects can be created to further limit cloud resources. Every domain can also have its own admin and regular user accounts, and roles can be assigned according to the organization.

### Switch to the user account

Log into the dashboard using `mydomain`, `myuser`, and `mypassword`. Download the Opnstack RC file.

Open a new terminal window and setup the OpenStack client:

```
source ~/Downloads/myproject-openrc.sh
```

You can now use the OpenStack client to interact with the cloud as `myuser`.

### Manage global resources

Some resources are global, meaning they are shared across all projects and domains. 

For example, to list all images, execute the following command:

```
openstack --insecure image list
```

Sample output:

```
+--------------------------------------+--------+--------+
| ID                                   | Name   | Status |
+--------------------------------------+--------+--------+
| f2c89859-b5f7-45c0-910e-7dae05b18ea6 | 20.04  | active |
| 18fd0aef-86e0-4d97-82e0-94bcc13fccf5 | cirros | active |
+--------------------------------------+--------+--------+
```

### Manage tenant resources

`myuser` can now start creating tenant resources inside `myproject`. 

To create a key pair, use the following command:

```
openstack --insecure keypair create --private-key ~/Downloads/mykeypair.pem --type ssh mykeypair
```

To list all key pairs, execute the following command:

```
openstack --insecure keypair list
```

Sample output:

```
+-----------+-------------------------------------------------+------+
| Name      | Fingerprint                                     | Type |
+-----------+-------------------------------------------------+------+
| mykeypair | 41:c9:a0:ed:84:07:2a:2b:b9:08:69:5f:d4:f4:99:e7 | ssh  |
+-----------+-------------------------------------------------+------+
```

To manage key pairs in the dashboard, navigate to Project -> Compute -> Key Pairs.

![image](https://user-images.githubusercontent.com/70914096/157290929-290d5dbd-6eb6-4570-8f2e-6a52510e7fee.png)

## 8. Network

### Display network topology

* **Networks** are overlay networks created on top of the physical network based on the underlying SDN platform.

* **Subnets** provide IP addressing services inside of virtual networks, including the gateway, static routes, DHCP and DNS.

* **Routers** connect subnets, enabling inter-tenant communication and access to networks external to OpenStack, including Internet.

* **Floating IPs** enable access to instances from networks external to OpenStack through the NAT mechanism.

* **Security Groups** are an implementation of network access control lists (ACLs), which can be used to limit access from/to instances.

To display network topology, navigate to Project -> Network -> Network Topology:

![image](https://user-images.githubusercontent.com/70914096/159502187-5b82ff96-854d-4e71-b168-12d3022ac446.png)

### Manage networks and subnets

To create a network, execute the following command:

```
openstack --insecure network create mynetwork
```

To list all networks, execute the following command:

```
openstack --insecure network list
```

Sample output:

```
+--------------------------------------+-----------+--------------------------------------+
| ID                                   | Name      | Subnets                              |
+--------------------------------------+-----------+--------------------------------------+
| 28d89cbf-36de-44ae-bdfa-fd1505b5bef0 | mynetwork |                                      |
| 56918678-fc71-425d-ab66-1286ae8403c5 | external  | 68defc23-74f9-4cc6-aee1-4f0372b83b65 |
+--------------------------------------+-----------+--------------------------------------+
```

To create a subnet, execute the following command:

```
openstack --insecure subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet
```

To list all subnets, execute the following command:

```
openstack --insecure subnet list
```

Sample output:

```
+--------------------------------------+----------+--------------------------------------+----------------+
| ID                                   | Name     | Network                              | Subnet         |
+--------------------------------------+----------+--------------------------------------+----------------+
| 0fdbc916-b291-408b-abe4-f262ca431bf3 | mysubnet | 28d89cbf-36de-44ae-bdfa-fd1505b5bef0 | 192.168.0.0/24 |
+--------------------------------------+----------+--------------------------------------+----------------+
```

To do these through the Dashboard, navigate to Project -> Network -> Networks, and use the Create Network button, and then create the network and subnet. 

### Manage routers

To create the router, execute the following command:

```
openstack --insecure router create myrouter
```

To list all routers, execute the following command:

```
openstack --insecure router list
```

Sample output:

```
+--------------------------------------+----------+--------+-------+----------------------------------+
| ID                                   | Name     | Status | State | Project                          |
+--------------------------------------+----------+--------+-------+----------------------------------+
| 70bc1047-3198-4558-8e79-cf314dbfcb36 | myrouter | ACTIVE | UP    | 96f2ab52bdbd4fe380499873faa4c513 |
+--------------------------------------+----------+--------+-------+----------------------------------+
```

To set the _external_ network as a gateway for the router, execute the following command:

```
openstack --insecure router set --external-gateway external myrouter
```

To attach the router to the _mysubnet_ subnet, execute the following command:

```
openstack --insecure router add subnet myrouter mysubnet
```

To manage routers through the dashboard, navigate to Project -> Network -> Routers. 

### Manage floating IPs


To allocate a floating IP, execute the following command:

```
openstack --insecure floating ip create external
```

To list all floating IPs, execute the following command:

```
openstack --insecure floating ip list
```

Sample output:

```
+--------------------------------------+---------------------+------------------+------+--------------------------------------+----------------------------------+
| ID                                   | Floating IP Address | Fixed IP Address | Port | Floating Network                     | Project                          |
+--------------------------------------+---------------------+------------------+------+--------------------------------------+----------------------------------+
| 014b1159-dd10-4673-9f76-3c07e3a07aaf | 10.20.20.65         | None             | None | 56918678-fc71-425d-ab66-1286ae8403c5 | 96f2ab52bdbd4fe380499873faa4c513 |
+--------------------------------------+---------------------+------------------+------+--------------------------------------+----------------------------------+
```

To manage floating IPs through the dashboard, navigate to Project -> Network -> Floating IPs.

### Manage security groups

To create a security group, execute the following command:

```
openstack --insecure security group create mysecuritygroup
```

To list all security groups, execute the following command:

```
openstack --insecure security group list
```

Sample output:

```
+--------------------------------------+-----------------+------------------------+----------------------------------+------+
| ID                                   | Name            | Description            | Project                          | Tags |
+--------------------------------------+-----------------+------------------------+----------------------------------+------+
| 2e4f55ec-d914-4a32-96d4-5838ae01c704 | default         | Default security group | 96f2ab52bdbd4fe380499873faa4c513 | []   |
| ba7a7190-502e-4d68-9c9c-c20c1194d7ff | mysecuritygroup | mysecuritygroup        | 96f2ab52bdbd4fe380499873faa4c513 | []   |
+--------------------------------------+-----------------+------------------------+----------------------------------+------+
```

To add the rule to the security group, execute the following command:

```
openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup
```

To list all rules in the security group, execute the following command:

```
openstack --insecure security group rule list mysecuritygroup
```

Sample output:

```
+--------------------------------------+-------------+-----------+-----------+------------+-----------+-----------------------+----------------------+
| ID                                   | IP Protocol | Ethertype | IP Range  | Port Range | Direction | Remote Security Group | Remote Address Group |
+--------------------------------------+-------------+-----------+-----------+------------+-----------+-----------------------+----------------------+
| 37972e96-0bdd-4eff-98b7-6ed758d42e2f | None        | IPv4      | 0.0.0.0/0 |            | egress    | None                  | None                 |
| 912afa8d-cc59-41aa-9834-a00f3e134b35 | None        | IPv6      | ::/0      |            | egress    | None                  | None                 |
| bfd58e6b-cb81-4e1a-926a-d4dbf50954d9 | tcp         | IPv4      | 0.0.0.0/0 | 22:22      | ingress   | None                  | None                 |
+--------------------------------------+-------------+-----------+-----------+------------+-----------+-----------------------+----------------------+
```

To manage security groups through the dashboard, navigate to Project -> Network -> Security Groups.

## 9. Instances

### Launch instances

To launch instances, execute the following command:

```
openstack --insecure server create --flavor myflavor --image 20.04 --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance
```

To list all instances, execute the following command:

```
openstack --insecure server list
```

Sample output:

```
+--------------------------------------+--------------+--------+----------+-------+----------+
| ID                                   | Name         | Status | Networks | Image | Flavor   |
+--------------------------------------+--------------+--------+----------+-------+----------+
| 917729bd-d706-445b-aef3-4e5650e47232 | myinstance-2 | BUILD  |          | 20.04 | myflavor |
| b45ec41c-bc00-4b45-904b-2c120bc1c8b5 | myinstance-1 | BUILD  |          | 20.04 | myflavor |
+--------------------------------------+--------------+--------+----------+-------+----------+
```

To launch instances through the dashboard, navigate to Project -> Compute -> Instances.

### Associate floating IP

To associate a floating IP, execute the following commands:

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
openstack --insecure server add floating ip myinstance-1 $IP
```

To associate floating IPs through the dashboard, navigate to Project -> Compute -> Instances. Then, under the Actions column beside an instance, select Associate Floating IP.

### Attach security group

#### Steps to SSH:

Narrow perms of pem file:

```
chmod 0400 /home/andrew/Downloads/mykeypair.pem
```

To attempt SSH, execute the following commands:

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP
```

It will fail because the default security group does not allow SSH.

To attach a security group, execute the following command:

```
openstack --insecure server add security group myinstance-1 mysecuritygroup
```

To attach it through the dashboard, navigate to Project -> Compute -> Instances. Then, under Actions, select Edit Security Groups.

### Access instances

SSH using the following commands:

```
IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')
ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP
```

This SSH should be successful.

### Delete instances

To delete an instance, execute the following command:

```
openstack --insecure server delete myinstance-2
```

To delete instances through the dashboard, navigate to Project -> Compute -> Instances. Then, under Actions, select Delete Instance. 

## 12. Teardown

### Stop and Start MicroStack

To stop MicroStack, execute the following command:

```
sudo snap stop microstack
```

To start MicroStack, execute the following command:

```
sudo snap start microstack
```

### Disable and enable MicroStack

To disable MicroStack, execute the following command: 

```
sudo snap disable MicroStack
```

To enable MicroStack, execute the following command:

```
sudo snap enable MicroStack
```

### Uninstall MicroStack

To uninstall MicroStack, execute the following commands:

```
sudo snap stop microstack
sudo snap remove --purge microstack
sudo snap remove --purge openstackclients
rm -rf ~/snap/microstack/
rm -rf ~/snap/openstackclients/
sudo reboot
```