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

pass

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