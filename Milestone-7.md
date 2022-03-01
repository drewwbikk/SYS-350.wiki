## Install and Initialize OpenStack 

Use the following command to install and initialize OpenStack on Ubuntu:

```
sudo snap install microstack --devmode --beta
sudo microstack init --auto --control
```

## Verification

### Query

The standard openstack client comes pre-installed and is invoked like so:

```
microstack.openstack <command>
```

To list the default image:

```
microstack.openstack image list
```

```
+--------------------------------------+--------+--------+
| ID                                   | Name   | Status |
+--------------------------------------+--------+--------+
| 7fefc80f-d745-4764-9389-00cc4a12585d | cirros | active |
+--------------------------------------+--------+--------+
```

To get the default list of flavors:

```
microstack.openstack flavor list
```

```
+----+-----------+-------+------+-----------+-------+-----------+
| ID | Name      |   RAM | Disk | Ephemeral | VCPUs | Is Public |
+----+-----------+-------+------+-----------+-------+-----------+
| 1  | m1.tiny   |   512 |    1 |         0 |     1 | True      |
| 2  | m1.small  |  2048 |   20 |         0 |     1 | True      |
| 3  | m1.medium |  4096 |   20 |         0 |     2 | True      |
| 4  | m1.large  |  8192 |   20 |         0 |     4 | True      |
| 5  | m1.xlarge | 16384 |   20 |         0 |     8 | True      |
+----+-----------+-------+------+-----------+-------+-----------+
```

### Create an instance

MicroStack comes with a convenient instance creation command called `microstack launch`. It uses the following defaults for its instances:

* keypair ‘microstack’
* flavor ‘m1.tiny’
* floating IP address on subnet ‘10.20.20.0/24’

To create an instance named ‘test’ based on the ‘cirros’ image:

```
microstack launch cirros -n test
```

The microstack launch command also supports arguments `--key`, `--flavor`, `--image`, and `--net-id`, in which case you will need to create objects using the standard client if non-default values are desired.

### Connect to the instance

Output from the `microstack launch` command includes the information needed to SSH into the instance, as well as how to visit the dashboard.

```
Access it with `ssh -i /home/andrew/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.136`
You can also visit the OpenStack dashboard at https://10.20.20.1:443
```

To log into the cloud dashboard, obtain the `admin` password with the following command:

```
sudo snap get microstack config.credentials.keystone-password
```

The dashboard will look like this:

![dashboard](https://user-images.githubusercontent.com/70914096/156228844-1cee3bab-1b5a-4014-9125-2fa22cc0b0c4.png)

## Reflection

