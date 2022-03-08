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

pass

## 5. Templates
pass

## 6. Identities

pass

## 7. Multi-tenancy

pass

## 8. Network

pass

## 9. Instances

pass