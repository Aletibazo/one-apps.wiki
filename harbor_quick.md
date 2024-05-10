[//]: # ( vim: set wrap : )

# Quick Start

You can easily create a container registry for your cloud with the Harbor Appliance. Once you have downloaded from the marketplace, simply instantiate the associated template. The following code includes an example of the relevant context attributes:

```
CONTEXT = [
...  
  ONEAPP_HARBOR_ADMIN_PASSWORD = "$HARBOR_ADMIN_PASSWORD",
  ONEAPP_HARBOR_DB_PASSWORD = "$HARBOR_DB_PASSWORD",
  ONEAPP_HARBOR_HOSTNAME = "$HARBOR_HOSTNAME",
  ONEAPP_HARBOR_PERSISTENT_DEV = "$HARBOR_PERSISTENT_DEV",
  ONEAPP_HARBOR_SSL_CERT = "$HARBOR_SSL_CERT",
  ONEAPP_HARBOR_SSL_KEY = "$HARBOR_SSL_KEY",
...
]
```

## Using the appliance

Once the template has been instantiated, you will be able to access the Harbor portal by reaching the specified ``ONEAPP_HARBOR_HOSTNAME`` through a web browser. There, you will be able to login with the admin user and the password provided in the ``ONEAPP_HARBOR_ADMIN_PASSWORD`` context variable. 

In the Harbor portal you will be able to create new users, registry endpoints, manage replication, distributions, etc...

> [!IMPORTANT]
> If the SSL certificate being used by Harbor is self-signed, you will have to add the repository to the list of insecure registries. You can do it by modifying the /etc/docker/daemon.json configuration file with the following content (replace \<IP\> with the IP or hostname of your Harbor registry):
```
{
    "insecure-registries" : [ "<IP>" ]
}
```

## Optional - Registry Disk
We also recommend creating a persistent disk to store the container images so you can keep the registry data once the Harbor VM is terminated. For example, use the following CLI command to create a ``harbor_storage`` image:

```
oneimage create -d default --name Harbor_storage --prefix vd --fs xfs --size 40960 --type OS --format qcow2 --persistent
```
> [!NOTE]
> Adjust the datastore ID, disk size, and disk FS type. The command uses the default datastore, a disk size of 40960MB and XFS filesystem type. Also the image can be ``--persistent`` to keep a copy of the  registry data after the VM is destroyed.

