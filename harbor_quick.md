[//]: # ( vim: set wrap : )

# Quick Start

You can easily create a container registry for your cloud with the Harbor Appliance. Once you have downloaded from the marketplace, simply instantiate the associated template. The relevant configuration attributes are in the ``CONTEXT`` section:

```
CONTEXT = [
...  
  HARBOR_ADMIN_PASSWORD = "$HARBOR_ADMIN_PASSWORD",
  HARBOR_DB_PASSWORD = "$HARBOR_DB_PASSWORD",
  HARBOR_HOSTNAME = "$HARBOR_HOSTNAME",
  HARBOR_PERSISTENT_DEV = "$HARBOR_PERSISTENT_DEV",
  HARBOR_SSL_CERT = "$HARBOR_SSL_CERT",
  HARBOR_SSL_KEY = "$HARBOR_SSL_KEY",
...
]
```

We also recommend creating a persistent disk to store the continer images. Fore example, use the following CLI command to create a ``harbor_storage`` image:

```
oneimage create -d 1 --name Harbor_storage --prefix vd --fs xfs --size 40960 --type OS --format qcow2 --persistent
```
> [!NOTE]
> Adjust the datastore ID, disk size, and disk FS type. The command uses datastore 1, disk size of 40960MB and XFS filesystem type. Also the image can be ``--persistent`` to keep a copy of the  registry data after the VM is destroyed.

Instantiate the VM Template and select the Harbor parametes:
- Set a Harbor admin password. If not set, the password will default to Harbor12345
- Set a Harbor DB password. If not set, a random one will be generated
- Set a hostname/IP where you want the service to be exposed. If not set, it will default to the VM main IP
- Set the persistent device label. In the example above the label should be "vda". 
- Set you SSL cert and key

Once the template has been instantiated, you will be able to access the Harbor portal by reaching the specified ``HARBOR_HOSTNAME`` through a web browser. There, you will be able to login with the admin user and the password provided in the ``HARBOR_ADMIN_PASSWORD`` context variable. 

In the Harbor portal you will be able to create new users, registry endpoints, manage replication, distributions, etc...

> [!IMPORTANT]
> If the SSL certificate being used by Harbor is self-signed, you will have to add the repository to the list of insecure registries. You can do it by modifying the /etc/docker/daemon.json configuration file with the following content (replace \<IP\> with the IP or hostname of your Harbor registry):
```
{
    "insecure-registries" : [ "<IP>" ]
}
```